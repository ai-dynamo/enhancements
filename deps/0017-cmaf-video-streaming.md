# CMAF Streaming for Dynamo Video Generation

**Status**: Draft

**Authors**: Sergey Plotnikov

**Category**: Architecture

**Replaces**: N/A

**Replaced By**: N/A

**Sponsor**: [Name of code owner or maintainer to shepard process]

**Required Reviewers**: [Names of technical leads that are required for acceptance]

**Review Date**: [Date for review]

**Implementation PR / Tracking Issue**: [ai-dynamo/dynamo#15171](https://github.com/ai-dynamo/dynamo/pull/15171)

# Prior Art

This DEP builds on an **unmerged** proof of concept by @jpohl-nv, on two branches
of `ai-dynamo/dynamo`:

| Branch | PR | Contribution |
|---|---|---|
| `jpohl/streaming-poc` | #8606 | The original end-to-end CMAF streaming prototype |
| `jpohl/streaming-cmaf-minimal` | #8616 | The same path reduced to a minimal CMAF implementation |

**Neither PR was merged.** Nothing from them is on `main`, so this work is a
first landing rather than a refactor of shipped code, and the POC cannot be
treated as a compatibility constraint.

The POC is nonetheless the source of this design's load-bearing choices, and they
are adopted deliberately rather than rediscovered: one long-lived ffmpeg per
request producing fragmented MP4 on a pipe, a separate route as the only trigger
for CMAF output, and binary length-prefixed frames instead of base64 over SSE.
Where this DEP departs from the POC it says so explicitly — the POC assembled the
presentation timeline on the client with `SourceBuffer.timestampOffset`, and this
design moves it into the muxer (see [Timeline](#timeline) and
[Alt 2](#alt-2--assemble-the-timeline-on-the-client)). Every later reference to
"the POC" in this document means these two branches.

Separately, the MJPEG route `POST /v1/videos/stream` (#6487, also from @jpohl-nv,
shipped in v1.0.0) is the existing streaming precedent in the frontend. The CMAF
route is its sibling, not its replacement.

# Summary

Video generation today is request/response: the client waits for the entire clip
to be generated, encoded, and persisted before it receives anything. This DEP
adds a **streaming entry point** that emits a CMAF fragmented-MP4 stream —
an init segment followed by media segments — so a browser can start playing after
the first segment instead of after the whole clip.

**What streams is the encode and the delivery, not the generation.** The route
takes the whole clip from the engine; this DEP starts encoding it as soon as it
is available and hands each half-second segment to the client as it completes,
instead of encoding the whole clip, persisting it, and returning it in one piece.

vLLM-Omni can also return a clip in chunks while it is still generating, for
some pipelines. The route does not consume that output yet and refuses it;
[Engine chunk output](#engine-chunk-output) says why, and what consuming it
takes.

The stream is software VP9 (`libvpx-vp9`), the codec the batch route already
produces, so this DEP adds no codec and no new dependency: it runs the ffmpeg
the runtime images already ship. It stands alone. Hardware AV1 encoding is a
separate proposal (DEP 0016, revised to sit on top of this one) and nothing here
depends on it.

# Motivation

For the test vehicle — Wan2.1-T2V at its defaults, 97 frames at 16 fps,
832×480, about six seconds of video — the client currently sees nothing until
generation, encoding, and the storage write have all completed.

Two things follow from streaming the encode:

* **Today**, the wait after generation shrinks from "encode and store the whole
  clip, then transfer it" to "encode the first half-second". That is a modest
  gain, because generation still dominates the wait.
* **Later**, once the route consumes frames while generation is still running,
  only the *source* of the frames changes; the chunking, encoding, and delivery
  path in this DEP is unchanged, and the first segment becomes playable long
  before the last frame exists. vLLM-Omni already emits such frames for some
  pipelines; see [Engine chunk output](#engine-chunk-output).

The second point is the main reason to build this now, and the main constraint
on how it is built.

## Goals

* Deliver a playable CMAF stream while encoding is still in progress.
* Produce a stream whose timeline is authored by the muxer, not reconstructed by
  the client.
* Keep `/v1/videos` and `/v1/videos/stream` exactly as they are, whatever a
  client puts in the request.
* Fail legibly: a stream that fails ends with an explicit error, never with a
  truncated video that looks complete.
* Keep the design unchanged when frames later arrive incrementally.

### Non Goals

* Any change to the vLLM-Omni project. It is called as the batch route calls it,
  and by default returns the whole clip. Dynamo's own Omni integration — the
  handler, stage router, and output formatter under `dynamo/vllm/omni/` — does
  change.
* Hardware encoding. Software VP9 only; see DEP 0016.
* Audio. Single video track only. Generated audio is logged as not carried.
* Consuming engine output that arrives while generation is still running
  (vLLM-Omni's `streaming_output`). Chunking happens after the complete clip is
  received, and a partial output fails the request; see
  [Engine chunk output](#engine-chunk-output).
* SGLang and TensorRT-LLM workers. Their video handlers do not implement the
  stream yet; the route reports that explicitly (see Error handling).
* Changes to the batch encoder, `encode_to_video_bytes()`.
* A DASH or HLS manifest, multiple renditions, or ABR.

# Proposal

Dynamo-side only. A **separate streaming entry point** —
`POST /v1/videos/stream/cmaf` — is what selects CMAF output; the existing routes
keep their current behaviour. Requesting that endpoint is the trigger; there is no
request field or env var that switches any other route's output shape (see
[Route selection](#route-selection)).

```mermaid
graph LR
    R[streaming request] --> G[Omni generate<br/>whole clip]
    G --> C[select payload and fps<br/>shared with the batch route]
    C --> S[slice into<br/>8-frame chunks]
    S -->|8 frames per write| F[persistent ffmpeg<br/>rawvideo in, fragmented mp4 out]
    F -->|init segment| X[frame writer]
    F -->|media segment| X
    X --> D[client<br/>MSE SourceBuffer]
```

## Relation to the batch route

| | Batch (`/v1/videos`) | CMAF (`/v1/videos/stream/cmaf`) |
|---|---|---|
| Codec | VP9, `libvpx-vp9` | the same |
| Which output is the video, and its frame rate | `_resolve_video_outputs()` in the formatter | the same function |
| Encoder front end | imageio, `encode_to_video_bytes()` | ffmpeg CLI, driven directly |
| Process model | one shot, returns when the file is complete | one long-lived process per request |
| Output | a complete mp4, read back after the encode | `pipe:1`, read while encoding |
| Muxing | plain mp4 | fragmented: `+frag_keyframe+empty_moov+default_base_moof` |
| Keyframes | encoder default | `-g 8 -keyint_min 8`, aligned to segment boundaries |
| Encoder arguments | unchanged by this DEP | low-latency arguments, see Encoder session |
| Response protocol | untagged payload | one optional CMAF tag field; see Transport |

The batch encoder is not touched. The streaming encoder and the MP4 parsing live
in their own module, `dynamo/common/utils/cmaf_encoder.py`, with the wire
vocabulary (tags, chunking, metadata) in `dynamo/common/utils/cmaf_video.py`.

Sharing `_resolve_video_outputs()` is deliberate: the two routes must agree on
which engine output is the video and at what rate it plays, including a clip the
engine returns only in `multimodal_output['video']` and a frame rate it reports
in its metadata.

The stream is selected by formatter type, exactly as the batch route selects its
formatter, so a diffusion stage is streamed whether the engine labels its output
`image` or `video`.

## Route selection

The CMAF route marks the request it forwards with an internal flag,
`extra_args["cmaf_stream"] = true`, and the worker streams only when it sees it.

`extra_args` is the worker-boundary field of the video request, not a public
one: the frontend never deserializes it from a request body, and every unknown
field a client sends is nested one level down, under
`extra_args["media_passthrough"]`. So nothing a client sends — an `nvext`
annotation, a top-level `cmaf_stream`, its own `extra_args` — can turn the
stream on for `/v1/videos` or `/v1/videos/stream`. Each route gets CMAF output
only by setting the flag itself, so there is no list of routes that must
remember to strip something.

An earlier revision used an `nvext.annotations` entry as the trigger. That field
is public, which made it a second, undocumented way to request CMAF output on
the ordinary routes, where the JSON aggregator would have returned the init
segment and fragments as separate video entries.

## Chunking

Eight frames per segment — 500 ms at 16 fps — overridable with
`DYN_CMAF_GOP_FRAMES`, which takes **any positive integer**.

Eight rather than four because each segment carries a keyframe: a 250 ms segment
doubles keyframe density to buy a start-up latency no viewer distinguishes from
500 ms.

A multiple of four is the size that fits Wan2.1, and the default is one. The fit
is about how frames will arrive once generation streams, and it is worth stating
precisely, because it is not boundary coincidence. Wan2.1's VAE is causal with a
temporal stride of 4: `num_frames` is
`4n + 1`, the first latent frame decodes to a single pixel frame, and every later
one decodes to four. Frames therefore arrive as 1, 4, 4, 4, …, and cumulative
arrival boundaries fall at `4m + 1` — never on a multiple of 4. Segment
boundaries at multiples of 8 never coincide with one, so the phase is off by a
frame permanently. What holds instead:

* **The rate matches.** A segment consumes exactly two arrival groups in steady
  state. The first consumes three: 1 + 4 + 4 = 9 frames, of which it uses 8.
* **The phase does not, and that is harmless.** One frame is always carried into
  the next segment — constant, never growing.
* **Latency is unaffected.** A segment ends at frame `8k`, and `8k + 1` is an
  arrival boundary, so each segment is ready the moment its final arrival group
  lands.

A segment size that is not a multiple of four loses only the first property: the
carry begins to vary — 3, 1, 3, 1 … for a 6-frame segment — instead of staying at
one frame. So a multiple of four buys a constant buffer, not aligned boundaries,
and buys it only for a model whose decoder emits frames in fours. That cadence
is Wan2.1's, not the route's: another model has its own, and the encoder accepts
any number of frames per write. An earlier revision rejected every other value;
the rule was dropped because it made one model's cadence a property of the
route. Nothing in the encoder command changes either way; keyframes at multiples
of the segment size are what `-g` already produces. A value that is not a
positive integer is rejected when `DYN_CMAF_GOP_FRAMES` is read, which happens
before generation starts (see [Encoder session](#encoder-session)).

Making the first segment 9 frames would align the phase, but it needs forced
keyframes at `8k + 1` rather than a constant GOP, and saves one frame of buffer
while latency is already minimal.

The permanent one-frame offset surfaces at the end of the clip: 97 frames gives
twelve 8-frame segments and a **1-frame final segment**. Requests are not obliged
to use the model default — `num_frames` may come from `seconds × fps` — so the
chunker must handle any remainder, and that degenerate tail is the interesting
test case rather than the happy path.

## Encoder session

One ffmpeg process per request, frames written 8 at a time, fragments read off
stdout as they complete:

```
ffmpeg -f rawvideo -pix_fmt rgb24 -s WxH -r FPS -i - \
       -c:v libvpx-vp9 -g 8 -keyint_min 8 \
       -deadline realtime -cpu-used 8 -lag-in-frames 0 -auto-alt-ref 0 \
       -row-mt 1 -pix_fmt yuv420p \
       -movflags +frag_keyframe+empty_moov+default_base_moof \
       -flush_packets 1 -f mp4 pipe:1
```

`-g 8` places a keyframe at each boundary and `-frag_keyframe` cuts the fragment
there, so segment length is ours rather than an ffmpeg heuristic.

The low-latency arguments apply to this path only; the batch encoder keeps its
current arguments exactly:

| Arguments | Why |
|---|---|
| `-deadline realtime -cpu-used 8` | at 832×480 the libvpx default encodes six seconds of video in appreciably more than six seconds, which makes streaming pointless as a latency feature |
| `-lag-in-frames 0 -auto-alt-ref 0` | libvpx looks ahead 25 frames by default, so finished fragments are withheld regardless of encode speed |
| `-row-mt 1` | row-level threading, to recover some of the quality budget `-cpu-used 8` spends |
| `-pix_fmt yuv420p` | from rgb24 input libvpx picks 4:4:4, which is VP9 profile 1, and browser MSE support for `vp09.01` is not dependable |

| Variable | Meaning | Default |
|---|---|---|
| `DYN_FFMPEG_PATH` | The ffmpeg binary. Needed because this path drives the CLI directly instead of going through imageio. When it is unset, `IMAGEIO_FFMPEG_EXE` is used, and the default only when that is unset too. | `/usr/local/bin/ffmpeg` |
| `DYN_CMAF_GOP_FRAMES` | Frames per segment; any positive integer (see Chunking). Also sets `-g` / `-keyint_min`. | `8` |

`IMAGEIO_FFMPEG_EXE` is the variable that already tells the batch route which
ffmpeg to run, so an operator who relocates ffmpeg with it moves both routes. A
blank value counts as unset. A variable that is set but names a missing binary
is an error, not a reason to try the next one: the setting is wrong, and falling
through would hide that.

Both settings are resolved for every CMAF request before the engine is asked to
generate. A worker whose ffmpeg binary is not an executable file, or whose
segment length is not a positive integer, fails the request at once instead of
after generating a clip it cannot stream. The check does not run ffmpeg, so a
binary that lacks the encoder still fails when the session starts.

> `/usr/local/bin/ffmpeg` is the LGPL build the runtime images ship and the only
> ffmpeg location the codec-compliance policy permits. Its allowlist already
> contains everything this command needs: the `rawvideo` demuxer and decoder,
> the `libvpx-vp9` encoder, the `mp4` muxer, and the `pipe` and `fd` protocols.
> Images lacking it cannot serve the CMAF route.

## Timeline

The timeline is authored **server-side, by ffmpeg**. Because one muxer sees every
frame, `tfdt.baseMediaDecodeTime` and `mfhd.sequence_number` are continuous and
there is exactly one `moov`, with no post-processing of the bitstream by us.

This is a deliberate reversal of the POC, which assembled the timeline on the
client with `SourceBuffer.timestampOffset`. That worked for video alone and broke
audibly once audio was added: segment durations for the two tracks do not divide
evenly, so per-segment offsets accumulated a mismatch that was perceptible at
boundaries. Correct A/V interleaving on one timeline is a muxer's job, and
reconstructing it outside the muxer — on the client or by patching boxes on the
server — is the failure this design removes. Audio is out of scope here, but the
timeline decision is what keeps it reachable.

Our only bitstream work is *reading*: parse top-level box headers on stdout to
find segment boundaries, and split the leading `ftyp`+`moov` into the init
segment. No box is modified.

## Transport

`POST /v1/videos/stream/cmaf` in the Rust frontend, with the binary framing the
POC already uses: each frame is `[kind: u8][length: u32 big-endian][payload]`.

| Kind | Frame | Payload | When |
|---|---|---|---|
| `0x01` | `metadata` | JSON: `mime_type`, `video_codec`, `width`, `height`, `fps`, `target_duration`, `segment_count` | once, first frame on the stream |
| `0x02` | `init` | `ftyp` + `moov` | once, before any media |
| `0x03` | `segment` | one `moof` + `mdat` | per chunk |
| `0x04` | `error` | UTF-8 message | on failure, immediately before `done` |
| `0x05` | `done` | — | last frame on every stream that reached the body |

Binary rather than base64-over-SSE: segments are already compressed, and base64
would add a third to every byte on a latency-motivated path.

The worker does not write frames. It returns ordinary video responses carrying one
new optional field — a CMAF tag, `cmaf:metadata`, `cmaf:init`, or
`cmaf:segment:{n}` — and the route maps each tag to its kind byte and emits the
framing. Only that internal worker → frontend hop is base64, because it is JSON;
the client-facing bytes are binary, which is the whole point of the framing. Adding
an optional field keeps the response type readable by frontends that predate CMAF.

The `metadata` frame exists because the MSE codec string is not a constant: the
VP9 level in it depends on the resolution and frame rate, and it would name a
different codec altogether once another encoder is added. It is read from the init
segment's own sample entry (`vpcC`), falling back to `vp09.00.10.08` if that parse
fails so the client always has something to pass to
`MediaSource.isTypeSupported()`, which it must call before appending.
`segment_count` is known today only because the whole clip is generated before
chunking; it is nullable, and becomes null once generation streams, so a client must
key end-of-stream off the `done` frame either way.

## Client

`examples/custom_backend/cmaf_binary_video_streaming/` carries the reference
client:

| File | Role |
|---|---|
| `client.html` | Browser MSE player: reads the frames, checks `isTypeSupported()` against the metadata mime type, appends init then segments to one `SourceBuffer` |
| `cmaf_client.py` | Headless client: same framing, reassembles to a file, for testing without a browser |
| `run_proxy.py` | Serves the page and forwards the API on a single origin |
| `README.md` | How to run the three of them |

The proxy is there for a real constraint rather than for convenience: the Dynamo
frontend sends no CORS headers, so a page served from `file://` or any other origin
cannot read the stream at all. Same-origin delivery is a requirement for any
browser client of this route, not a property of this example.

## Error handling

Two regimes, split by whether anything has been committed to the wire. The split is
**not** at the init segment, and the distinction matters: the status line and
headers are written when the response body is constructed, before any frame exists,
so everything after that point is a 200.

| When | Behaviour |
|---|---|
| Before the engine stream starts — malformed body, frontend not ready, unknown model, engine refuses the request | ordinary HTTP error; nothing has been committed |
| After — any worker or encoder failure, *including one that happens before the init segment* | terminal `error` frame carrying a message, then `done`; the client surfaces the failure and calls `endOfStream()` |

A worker that cannot encode at all — no usable ffmpeg binary, an invalid segment
length — belongs to the second row, but it reports at once: the check runs
before generation (see [Encoder session](#encoder-session)), so the `error` frame
arrives immediately rather than after the clip has been generated. Engine output
the route does not consume ends the stream the same way (see
[Engine chunk output](#engine-chunk-output)).

`done` follows `error` rather than replacing it so that the last frame of a stream
is unconditional and a reader always sees a well-formed tail. `error` is
authoritative: a client that has seen it stops there and does not treat the
following `done` as success.

A bare end-of-stream is never acceptable after a failure: it is
indistinguishable from success, so a fault at segment 9 of 13 would silently
deliver a truncated video that looks complete. The same reasoning covers a worker
that does not implement CMAF at all: it ignores the flag and returns ordinary
untagged responses, which would otherwise produce an empty but successful stream, so
the route counts what it emitted and substitutes an explicit `error` frame naming
the likely cause when nothing was tagged. That is the N-2 mixed-version obligation
in `lib/frontend/llm/AGENTS.md` — a new frontend against an older worker must fail
legibly rather than silently.

The message in the `error` frame is the frontend's client-safe text for the
failure, the same text an HTTP error body would carry (for an encoder crash,
"Internal server error"). The diagnostic — ffmpeg's exit code and the tail of its
stderr — goes to the worker and frontend logs, not to the client.

There is no fallback, before or during the stream. There is one encoder, and once
the init segment has gone out the client is decoding against its codec
configuration, so a chunk failure aborts the stream.

## Process lifecycle

The persistent process is the one part of this that must be written carefully:

* **Three pipes are pumped concurrently.** Writing stdin while ffmpeg blocks on a
  full stdout pipe deadlocks, so stdout and stderr are drained by background
  tasks for the life of the process.
* **One process per in-flight request**, reaped on every exit path.
* **A disconnected client stops the encode.** By the time the stream starts,
  generation has finished, so nothing else is watching the request: the encode
  session itself observes the request context and tears the process down when
  the client goes away. Without that, ffmpeg outlived a disconnected client by
  about ten seconds in testing.
* **Teardown kills the process group.** ffmpeg is started in its own group and
  teardown signals the group, because `DYN_FFMPEG_PATH` may name a wrapper
  script. Killing only the wrapper leaves the real encoder running and holding
  the pipes — and asyncio's `Process.wait()` does not return until the pipes
  close, so the request would hang as well.
* **Every wait on the process is bounded**: writing a chunk, flushing at end of
  input, reading a fragment, and waiting for exit all time out, and a timeout
  tears the session down and fails the stream.
* **Mid-stream failure** appears as a non-zero exit with stderr captured
  separately. Both are logged; the client gets the `error` frame described above.

## Engine chunk output

vLLM-Omni can return a clip in pieces. With `streaming_output: true` in a
diffusion stage's deploy config, a pipeline that generates in chunks — CausVid
Wan is one in v0.34.0 — yields one output per chunk from `AsyncOmni.generate()`
while it is still generating, each marked `finished=False`, and a last one
marked `finished=True`. A pipeline that generates the clip in one pass, Wan2.1
among them, yields a single final output whatever the option says. Dynamo passes
a deploy config through to the engine (`DYN_OMNI_STAGE_CONFIGS_PATH`), so a
deployment can turn the option on.

A chunk carries decoded frames, not encoded video. vLLM-Omni's own API server
does encode them — H.264 in fragmented MP4, sent over a WebSocket,
`/v1/realtime/video` — but in its serving layer. Dynamo's worker embeds
`AsyncOmni` and calls `generate()` below that layer, so what it receives is the
frames, in the form the encoder session already takes.

### In this DEP: refused

The worker opens one encoder session per engine output. Chunk outputs would
therefore each go out as a stream of their own — a new `metadata` and `init`
frame, segments numbered from 1 again, a timeline restarting at zero — which is
the failure of [Alt 1](#alt-1--one-ffmpeg-invocation-per-chunk), per chunk
instead of per segment. So the route refuses a video output marked
`finished=False`, and a second video output for the same request: the stream
ends with `error` then `done`, and the worker log names `streaming_output` as
the cause. With the option off, which is the default, nothing changes.

The refusal keys on the output, not on the option. `streaming_output` on a
one-pass pipeline changes nothing, so refusing on the option would fail requests
that work.

### Follow-up: one session across chunks

The rest of this design was built for this case, and the change is confined to
the worker:

* One encoder session per request, opened on the first chunk, which fixes the
  frame geometry, instead of on the complete clip.
* Each chunk's frames are written to the session as they arrive. Dynamo does not
  regroup them into segments: the encoder places a keyframe every
  `DYN_CMAF_GOP_FRAMES` frames and the muxer cuts a fragment there, so segment
  length is independent of the engine's chunk size, and no frame waits outside
  the encoder. [Chunking](#chunking) has the arithmetic for Wan2.1's cadence.
* `segment_count` in the `metadata` frame becomes null, as
  [Transport](#transport) anticipates. The route, the framing, the tags, and the
  client do not change.

Left to settle in that work: whether consecutive chunks of a pipeline repeat
frames that must be dropped, how the engine request is stopped when the encode
or the client fails while generation is still running, and what each
chunk-capable pipeline needs to run under Dynamo at all. CausVid Wan, for one,
ships in v0.34.0 on an experimental engine with two- and four-GPU topologies. It
is a follow-up to the implementation PR, not part of it.

### Sidecar workers

A sidecar worker is a Rust process beside an unmodified engine server, calling
the engine's native gRPC API. No sidecar generates video today, and vLLM-Omni
has no gRPC API, so there is nothing for this route to attach to yet. One thing
would differ from the in-process case: a sidecar sees what the engine's *server*
returns, not what `AsyncOmni.generate()` yields. For vLLM-Omni that is the
WebSocket stream above, and it cannot be forwarded as it is:

| | vLLM-Omni `/v1/realtime/video`, v0.34.0 | What a sidecar and this route need |
|---|---|---|
| Transport | WebSocket: JSON control messages and binary frames | the engine's gRPC API, which is what a sidecar calls |
| Codec | H.264, with no way to request another | VP9; AV1 with DEP 0016 |
| Fragments | one per frame, for a video-only stream | one per segment, each starting on a keyframe |
| Engines | vLLM-Omni only | every engine that generates video |

The boundary proposed for sidecar mode is the one this DEP already draws between
worker and frontend: encoded bytes under the tags `cmaf:metadata`, `cmaf:init`,
and `cmaf:segment:{n}`. Raw frames do not cross it. The route and its framing
therefore stay as they are wherever the encode ends up, and
`dynamo/common/utils/cmaf_encoder.py` depends on NumPy and ffmpeg only, not on
the Dynamo worker, so it can be called from there.

Where the encode ends up is open, and is not decided here. Every answer needs a
video-output contract between engine and sidecar that no engine has today, so it
is a discussion with the engine projects first.

## Tests

Unit tests, no encoder started and no GPU required:

| Area | What it checks |
|---|---|
| Chunk slicing | 97 frames → 12 + 1, the single-frame tail, every frame covered in order, exact multiples leave no tail, a non-positive size is rejected |
| Segment length | the default, a blank value treated as unset, an override, a size that is not a multiple of four accepted, and rejection of anything that is not a positive integer; segment seconds follow the frame rate |
| Encoder binary | `DYN_FFMPEG_PATH` wins over `IMAGEIO_FFMPEG_EXE`, which wins over the default; a blank value is unset; a set variable naming a missing binary is an error and is not skipped |
| Readiness | a worker that cannot encode refuses the request before generation, in the aggregated handler and in the stage router: the engine is not asked to generate, no stage runs, and no encoder is built; an invalid segment length is reported as the worker's fault, not the client's |
| Engine chunk output | a partial output and a second video output are refused; an output marked finished streams |
| Wire vocabulary | segment tags are 1-based; the metadata payload carries the codec string as a `mime_type` MSE accepts, the geometry, and a nullable `segment_count` |
| Route selection | only the route's own flag selects the stream; an annotation, a top-level field, and a client `extra_args` do not, in the Rust request type and in both workers |
| Command construction | raw RGB in, fragmented MP4 out, `-g` / `-keyint_min`, the low-latency and browser-playable arguments |
| Codec string | `vpcC` → `vp09.PP.LL.DD` parsed out of a synthetic init segment; another codec, a missing sample entry, and a truncated init fall back |
| Segment framing | a fragmented-MP4 byte stream splits into one `init` and N `segment` frames at exact boundaries, byte-at-a-time feeding included, unknown top-level boxes skipped, the tail flushed, an impossible box size rejected |
| Frame framing | every worker tag maps to its kind byte and an unknown tag is skipped; the length prefix is big-endian and correct for an empty, small, and large payload; a failed stream and a stream with no tagged frame both end in `error` then `done`; a backend error is reported without its diagnostic |
| Formatter and workers | metadata precedes init precedes segments; `image`- and `video`-labelled outputs both stream; payload and frame rate match what the batch route would encode; a failure produces a failed response, not a bare end; the encoder is closed when a push raises and when the request is cancelled |

Against a stand-in process, to pin the failure and lifecycle behaviour:

| Area | What it checks |
|---|---|
| Failure | non-zero exit raises with the exit code and stderr; a process that stops reading, stalls at end of input, or produces nothing is killed after the I/O timeout |
| Cancellation | closing the session mid-stream, and cancelling the task that drives it, both reap the process; a wrapper script's child process dies with it |

Against a real ffmpeg, skipped when none with `libvpx-vp9` is present:

| Area | What it checks |
|---|---|
| Round trip | the fragments decode to every input frame, and each segment decodes with only the init segment |
| Timeline | `mfhd.sequence_number` and `tfdt.baseMediaDecodeTime` are continuous across segments |
| Tail | a 17-frame clip ends in a 1-frame segment |
| Streaming | fragments are delivered while input is still being written |

Those tests carry no backend marker, so CI runs them in an image without an
ffmpeg that has `libvpx-vp9`, where they skip. A second real-ffmpeg file
therefore runs in the vLLM runtime image's test job, through the formatter's
stream: the readiness check passes, the stream decodes to VP9 with every frame,
each segment decodes with only the init segment, the timeline is continuous, the
last segment carries the remainder, and segments are delivered while frames are
still being written. It fails rather than skips when the shipped ffmpeg is
missing or lacks the encoder, so the image that serves the route is the one that
is checked.

Verified by hand against a live aggregated worker (Wan2.1-T2V-1.3B), with the
in-tree ffmpeg build the runtime images ship:

| Area | Result |
|---|---|
| Stream | 17, 33, and 97 frames give 3, 5, and 13 segments; init plus segments decode to VP9 profile 0, yuv420p, every frame |
| Segment length | with `DYN_CMAF_GOP_FRAMES=15`, 33 frames give 3 segments of 0.9375 s that decode to every frame |
| Encoder binary | with only `IMAGEIO_FFMPEG_EXE` set, the stream is unchanged |
| Readiness | a missing ffmpeg binary and an invalid segment length each end the stream with `error` then `done` within 0.1 s; the engine is not called, and the path and the variable appear in the worker log only |
| Engine output | Wan2.1 yields one output marked `finished=True`; with `streaming_output: true` in the deploy config the engine logs that a request-only pipeline keeps a single final output, and the stream is byte-identical |
| Pacing | with the encoder held to the native frame rate, a segment reaches the client every 0.5 s while the encode is still running |
| Isolation | `/v1/videos` with the old annotation and the flag as a top-level field returns one complete, unfragmented mp4 |
| Lifecycle | a client killed mid-stream leaves no ffmpeg behind, also behind a wrapper script; an encoder killed mid-stream, after four segments, ends the stream with `error` then `done`; an unknown model is an HTTP 404 before any frame |
| Stage router | with one stage worker, the router, and the frontend on one GPU, the stream is byte-identical to the aggregated worker's, and a missing ffmpeg binary is refused before the stage is called |
| Browser | the reference player plays the stream through the same-origin proxy |

Not run: a pipeline that emits chunks. The refusal of partial output rests on
the unit tests and on the engine source at v0.34.0. `main` has no launch script
for a video pipeline behind the stage router; the row above used a one-stage
variant of the GLM-Image script.

# Alternate Solutions

## Alt 1 — One ffmpeg invocation per chunk

**Reason rejected:** every invocation produces a self-contained file, so
`tfdt.baseMediaDecodeTime` restarts at 0, `mfhd.sequence_number` restarts at 1,
and each chunk carries its own `ftyp`+`moov`. Continuous server-side timestamps
would therefore require us to write an MP4 box rewriter — strip, patch, renumber
— which is more code and more risk than pumping three pipes, and reintroduces the
hand-authored timeline that this design exists to remove. It also pays a process
spawn and VA-API context init per segment and loses prediction across boundaries.

**Note:** it does not even buy fidelity to the future design. What is incremental
in per-chunk generation is the *input*; a persistent process is incremental on
both ends, and no final implementation would respawn ffmpeg thirteen times
mid-generation.

## Alt 2 — Assemble the timeline on the client

Send self-contained fragments and advance `SourceBuffer.timestampOffset`.

**Reason rejected:** this is what the POC did. It works for video-only and
produces perceptible audio distortion at segment boundaries once a second track
exists. See Timeline.

## Alt 3 — imageio for the software path

**Reason rejected:** `imwrite()` into a buffer returns only when encoding has
finished, so fragments cannot be read as they emerge. This holds even though
`output_params` can pass `-movflags` through — the blocker is the API's
completion semantics, not its flag surface. Driving the CLI directly also means a
hardware encoder can later be added as a different argument list on the same
process model, rather than as a second mechanism.

## Alt 4 — Base64 segments over the existing SSE route

**Reason rejected:** a third more bytes on a path whose entire purpose is
latency, and it overloads a route whose response shape is already specified.
A separate entry point is also the cleanest trigger for CMAF output.

## Alt 5 — Status quo

**Reason rejected:** keeps time-to-first-frame tied to the whole clip and leaves
no transport for per-chunk generation to land on.

## Alt 6 — A plain `video/mp4` response body

Send the fragmented MP4 itself as the body — the init segment, then the
fragments — under `Content-Type: video/mp4`, with no framing. The streaming
audio route does this for audio: it waits for the worker's first chunk, takes
the content type from it, and sends the bytes as they are.

This has real advantages. `curl -o clip.mp4` produces a playable file, there is
no frame format to document or parse, and an MSE client can append the bytes as
they arrive, because a `SourceBuffer` accepts a byte stream split anywhere. A
failure after the first byte aborts the body, which a client can detect.

**Reason not chosen:** the framing carries four things a bare body cannot.

* **Why a stream failed.** An aborted body says that something failed. An
  `error` frame says what, in the client-safe text an HTTP error would carry.
* **An explicit end.** `done` states that the stream is complete. Without it,
  completeness is inferred from how the transport closed.
* **Metadata ahead of the media.** The frame rate, the geometry, the segment
  duration and count, and the codec string a browser must pass to
  `MediaSource.isTypeSupported()` before it appends anything. In a bare body the
  codec string has to travel in `Content-Type`, which means holding the status
  line until the worker's first response (Alt 7); the rest has no place short of
  parsing the MP4.
* **Segment boundaries.** Each segment reaches the client as a unit, so it can
  be stored, timed, or handed to a packager without reading MP4 boxes.

It also leaves room: a second track, or progress while generation is still
running, would be a new frame kind rather than a new format.

The two are not exclusive. The worker's tagged responses already carry the
bytes, and the `init` and `segment` payloads concatenated are exactly that body,
so a bare-body variant could be added later as another route over the same
worker contract. The framed route comes first because the reference player and
the failure reporting need what the framing carries. Both precedents frame their
stream as well: the MJPEG route `/v1/videos/stream` is multipart, and
vLLM-Omni's realtime endpoint wraps its MP4 chunks in messages.

## Alt 7 — Hold the status line until the first frame

Write the status line only after the worker's first response, so that every
failure before it is an ordinary HTTP error instead of a 200 followed by an
`error` frame. The streaming audio route works this way.

What the current design gives up is real: a failure before the first frame — a
request the worker rejects, a worker that cannot encode — reaches the client
under a 200, and tooling that looks only at the status code sees a success.

**Reason not chosen:**

* The `error` frame is needed either way, for a failure at segment 9 of 13. A
  client that handles it already handles the early failures; holding the status
  line moves those to a second reporting channel and the client then needs both.
* The sibling route `/v1/videos/stream` commits its status line before the first
  frame too, and reports nothing to the client when a frame fails. This route
  follows its timing and adds the report.
* With an engine that returns the whole clip, the worker's first response
  arrives when generation has finished, so the status line would be held for the
  whole generation.

The last point changes once the route consumes engine chunks (see
[Engine chunk output](#engine-chunk-output)): the first response then arrives
early, holding it becomes cheap, and the choice is worth revisiting.

**Middle ground, as a follow-up:** the frontend already has an operator setting
for this trade-off on its text streaming routes.
`DYN_HTTP_PRE_COMMIT_ERROR_PEEK_MS` makes a streaming route wait up to that many
milliseconds for an early backend error before it commits the status line; unset
or `0`, the default, means no wait. The CMAF route can honour the same setting:
a failure inside the window becomes an HTTP error, a later one an `error` frame.
A request the worker rejects on arrival fails inside even a short window, and so
does a worker that cannot encode, now that it is checked before generation. It
is off by default,
so nothing changes for a deployment that does not ask for it. It is not part of
the implementation PR.
