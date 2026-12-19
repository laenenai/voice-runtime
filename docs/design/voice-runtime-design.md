# voice-runtime: design

- **Status:** draft 2.2, 2026-12-19. Draft 2.2 applies the findings of the
  S0 spike (`spikes/s0/REPORT.md` on branch `spike/s0`) and two owner
  decisions: a fully self-hosted deployment, and the hardware targets
  (§2.3). Before that, draft 2.1, Draft 1 (8f35801) was reviewed twice
  (an independent review and a host review), both "accept with changes";
  draft 2 (93efc77) applied them, and the host's second look at draft 2
  left four should-fix items, applied in 2.1. Appendix A maps each finding to
  its change.
  Nothing is built before the runtime lead and the first host's lead accept
  this document and the contract text in §4.
- **Repository:** `github.com/laenenai/voice-runtime` (public, MIT).
- **Deployment promise:** fully self-hosted. Every component, engine and
  model runs inside the operator's own deployment; nothing calls a hosted
  provider or LiveKit Cloud (owner decision, §14 Q2).
- **Binding companions:** `AGENTS.md` (how implementers work), `CONVENTIONS.md`
  (house style), `mise.toml` (tool pins and task names).
- **Words used here:**
  - **host**: the application that owns the conversation, the person and every
    decision. It creates the room, dispatches the worker and produces the
    answers.
  - **worker**: this repository's process. Each job handles one host session.
  - **person**: the human talking.
  - **item**: one thing the worker speaks: a reply segment, a prompt, a
    farewell or a fixed prompt. Every item has an id.
  - **utterance**: one finished turn of the person's speech, as text.
  - **pass**: a short-lived bearer credential the host issues to the worker
    for one session, bound to the worker's client certificate (§4.3).
  - **service-caller listener**: a host endpoint that accepts only
    machine-to-machine calls over mutual TLS, only `POST`, and is never
    reachable as a public route.

## 1. Purpose

voice-runtime lets a person talk to a host application's assistant in real
time. It is a LiveKit Agents worker, written in Python, that:

1. joins a LiveKit room when the host dispatches it;
2. turns the person's speech into text with the configured self-hosted
   speech-to-text engine (whisper.cpp is the reference);
3. hands that text, verbatim, to the host;
4. speaks the host's replies with the configured self-hosted text-to-speech
   engine (Kokoro is the reference);
5. handles turn-taking: it detects the end of a turn, stops speaking at once
   when the person interrupts, and reports exactly what was played.

**It translates speech and nothing else.** The host produces every answer
and makes every decision. The runtime has no language model, no tools, no
prompts in the language-model sense, and no knowledge of any host.

### 1.1 Goals

1. **Natural turn-taking** in cars, on phones and in browsers: end-of-turn
   detection, barge-in, and no reaction to the worker's own voice. Echo is
   cancelled on the client (§5.6).
2. **Low latency,** with targets set by measurement (§7.6): the provisional
   target is p50 ≤ 1.2 s and p95 ≤ 2.0 s from the end of the person's speech
   to the first reply audio, measured at the worker, with the host's first
   segment within 600 ms. Task R6's load test turns that into the committed
   objective or changes it.
3. **A small, versioned, app-neutral host contract,** `voice-host-v1`, with
   conformance tests that run on both sides (§4).
4. **Enterprise grade** from the first release:
   - workload identity (mTLS) with certificate-bound passes, and no secrets in
     the repository;
   - locked, checksummed and audited dependencies and tools;
   - no content in logs, metrics, traces or crash output, proven by a canary;
   - a time limit on every external call and defined failure behaviour, with
     no silent fallback.
5. **Every part testable on its own** with fakes, and one command to run the
   whole stack locally.

### 1.2 Non-goals (v1)

- Languages other than English. The engines support others; nothing is built
  or tested for them.
- Recording, egress or any storage of audio or text.
- Telephony (SIP), wake words, speaker diarisation, voice cloning.
- Partial (interim) transcripts sent to the host.
- A client SDK. Clients use LiveKit's own SDKs.
- Moving a live session to another worker (§7.4, §14 Q3).
- Training or tuning speech models.
- Hosted speech providers or any hosted inference. v1 supports self-hosted
  engines only (owner decision, §14 Q2).

### 1.3 Anti-goals: it fails even if it works

- **It decides something.** Any intent classification, model, tool, phrase
  match or approval in the worker. The host decides; the worker reports
  facts.
- **It rewrites what is said.** The worker never summarises, shortens,
  corrects or filters the person's words or the host's spoken text. It only
  normalises whitespace and Unicode form (§4.6).
- **It keeps or leaks content.** Audio, transcripts or reply text in a log,
  metric label, span, error message, file, temp file or crash dump.
- **It switches engines quietly.** A fallback to another engine, model or
  voice that nobody configured.
- **It leaves the deployment.** Any call to a service outside the operator's
  deployment: a hosted speech provider, LiveKit's cloud inference or
  LiveKit Cloud's recording and observability uploads. The deployment is
  fully self-hosted, and a loopback-only network test proves the worker needs
  nothing else (§5.6).
- **It knows its hosts.** A host product's name, data model or rule in
  code, configuration, tests or documentation. A neutrality check enforces it
  (§9.3).

## 2. Shape

```
 person's client ──WebRTC──▶ LiveKit server ◀──agent protocol── voice-runtime worker
      │                           ▲                               │   │      │
      │ (1) "start voice"         │ (2) dispatch:                 │   │      │ (5) HTTP
      ▼                           │     agent_name + metadata     │   │      ▼
    host ─────────────────────────┘     {contract, claim_code}    │   │   STT engine
      ▲  ▲                                                        │   │   TTS engine
      │  └─(3) RedeemClaim, RenewPass, PostUtterance, ────────────┘   │
      │       ReportPlayback, EndSession  [Connect, POST, mTLS, pass] │
      └──(4) reply stream  [SSE, mTLS, pass] ─────────────────────────┘
```

1. The client asks the host to start voice. The host checks access, creates a
   LiveKit room (at most two participants), mints the client's LiveKit token
   with an opaque participant identity, and mints a **claim code**.
2. The host dispatches the worker through LiveKit's explicit agent dispatch,
   naming the worker's `agent_name`. The dispatch metadata carries the
   contract name, the claim code and, optionally, a W3C `traceparent`.
   Nothing else: no host credential passes through LiveKit.
3. The worker joins the room, then redeems the claim with the host over
   mutual TLS, naming its own agent participant identity. The host checks
   through LiveKit's room API that this agent is in that room, and returns a
   **pass** bound to the worker's client certificate.
4. The worker reads the host's replies from a server-sent event stream that
   serves this session's person only, with the same pass and certificate.
5. The worker calls the speech engines over HTTP.

**One deployment serves exactly one host.** The host's service URL, stream
origin and CA are configuration, never dispatch input (§6). A second host
gets its own deployment with its own `agent_name`, LiveKit key and workload
identity. This removes a whole class of confused-deputy bugs (a dispatch
pointing the worker at an attacker's URL) at the cost of one deployment per
host, which is cheap.

### 2.1 Third-party components

All are used off the shelf and pinned exactly: Python packages in `uv.lock`
(with hashes), tool binaries in `mise.lock` (with per-platform checksums),
engines, servers and models in `versions.lock.toml` (with commit SHAs, image
digests per architecture and file checksums).

| Component | Used for | Pinned |
|---|---|---|
| LiveKit server | media, explicit dispatch, TURN in production | 1.14.1, **built from source** at commit `8a74bad9688b94282ffb8f511a1f6645738886d1` (tag v1.14.1) for every platform; the release has no macOS binary, so the `ubi:` backend cannot be used. Per-platform checksums in `mise.lock` (S1). |
| `livekit-agents` (Apache-2.0) | room participation, interruption, playout, drain, load reporting | **1.9.1** (2026-12-02). 1.9.6 was under the 14-day rule at S0; S0 gave identical results on both. |
| `livekit-local-inference` (Apache-2.0 AND LiveKit Model License) | the local `v1-mini` turn detector **and** the session's VAD (Silero), both embedded in one native wheel; a mandatory dependency of `livekit-agents` 1.9.x | **0.3.2** (2026-11-17); wheels for macOS arm64, linux x86_64 and linux aarch64; pinned by wheel hash in `uv.lock` |
| whisper.cpp server (MIT) | speech to text: the reference engine | the commit of tag v1.9.6, **built from source for every target** (there are no linux/arm64 + CUDA release binaries) |
| Kokoro-FastAPI (Apache-2.0) | text to speech: the reference engine | v0.10.0: the upstream GPU images, which upstream publishes for linux/amd64 and linux/arm64, pinned **per architecture by digest**; native dev install by commit SHA (§2.3) |
| Models | Whisper `large-v3-turbo` (dev, production), `base.en` (CI); Kokoro-82M (Apache-2.0) with one reference voice | SHA-256 in `versions.lock.toml`. The VAD and turn-detector weights live inside the `livekit-local-inference` wheel and are pinned by its hash. |

**Not used:** `livekit-plugins-silero` and `livekit-plugins-turn-detector`
(the deprecated text-based detector, which needs STT text and downloads
weights). Both are on the deny-list (§9.3).

Each pin is re-checked when task M1 lands, and only versions at least 14 days
old are taken (§9.4).

### 2.2 Reference engines

- **Speech to text: whisper.cpp server.** One engine for Apple Silicon
  (Metal), NVIDIA (CUDA) and CPU, one C++ binary with no Python or CUDA wheel
  stack in the supply chain, and its server already accepts the multipart
  transcription request the adapter sends. faster-whisper (CTranslate2) is
  faster on NVIDIA GPUs and is the common server choice [S7][S8], but it
  brings a CUDA and cuDNN Python stack and a community-maintained HTTP
  wrapper, and the gain matters more for batch transcription than for short
  turns. **Decision for v1:** whisper.cpp; the R6 load test measures p95 STT
  time and we revisit only if it breaks the latency objective. The adapter's
  wire protocol is the same for both, so a switch would be a deployment
  change plus a conformance run, not code.
- **whisper.cpp facts that the design depends on** (checked in
  `examples/server/server.cpp` at the pinned tag):
  - its default port is **8080**; we always pass `--port` from the
    environment and never use 8080 (§6.3);
  - its default path is `/inference`; we pass
    `--inference-path /v1/audio/transcriptions`;
  - it prints transcripts only with `-pr/--print-realtime` and progress only
    with `-pp`; both stay off, and the canary proves it;
  - it prints `Received request: <filename>` for each request, so the
    adapter always sends the fixed filename `audio.wav`;
  - `--convert` shells out to ffmpeg and writes temporary files; it stays
    off, and the adapter always sends 16 kHz mono 16-bit WAV, which needs no
    conversion;
  - it has no authentication, so it is reachable only from worker pods
    (NetworkPolicy) or on loopback (§9.7);
  - we build it from the pinned commit for every target (§2.3), with the
    CUDA architectures of both GPU targets set explicitly, so the binary
    never relies on PTX just-in-time compilation at start-up.
- **Text to speech: Kokoro-FastAPI.** OpenAI-compatible `/v1/audio/speech`
  with streamed PCM, CPU and GPU images, actively maintained [S9][S10].
  Facts the design depends on:
  - its log level defaults to **DEBUG** (`API_LOG_LEVEL`), and at INFO it logs
    the first 50 characters of every text chunk it synthesises
    (`text_processor.py`). The reference configuration sets
    `API_LOG_LEVEL=WARNING`, and the canary proves no text reaches its
    output;
  - it parses inline `[voice:…]` tags unless `ENABLE_VOICE_TAGS=false`; host
    text must never select a voice, so it is off;
  - its `return_download` option writes audio to temp files; the adapter
    never sets it, and the engine's filesystem is read-only apart from a
    tmpfs;
  - it supports API keys (`API_KEYS`); the reference deployment sets one, and
    the worker reads it from a file;
  - its phonemiser uses espeak-ng (GPL-3.0); see §9.4 for how that stays
    outside our runtime image;
  - upstream publishes CUDA images for linux/amd64 and linux/arm64. M1
    verifies the pinned digests on both reference machines (B300's and
    GB10's compute capabilities); if an architecture's upstream image does
    not run there, we build that architecture ourselves, reproducibly, from
    the pinned commit, unmodified, as a separate engine image (§9.4).

### 2.3 Hardware targets

| Target | Platform | Role |
|---|---|---|
| NVIDIA B300-class datacenter GPU servers | linux/amd64 + CUDA | **production reference** |
| NVIDIA DGX Spark (GB10, compute capability 12.1) | linux/arm64 + CUDA | **supported target**, typically customer-owned |
| Apple Silicon Mac | macOS arm64, Metal | development only; not a production target |

- **The worker is CPU-only** (VAD and turn detection run on the CPU inside the
  `livekit-local-inference` wheel); the GPUs serve the engines. The worker
  image is one signed multi-arch image for linux/amd64 and linux/arm64.
- **whisper.cpp** is built from the pinned commit for both linux targets with
  a pinned CUDA toolkit version that supports both GPUs, and
  `CMAKE_CUDA_ARCHITECTURES` naming both compute capabilities (B300's is
  confirmed on the machine in M1; GB10's is 12.1), and for macOS with Metal.
- **Kokoro** is pinned per architecture by digest, or built by us per §2.2.
- **Both linux architectures are in the CI build matrix** (native arm64
  runners, not emulation) and in every release.
- **What runs where:**

  | Where | Runs |
  |---|---|
  | GitHub-hosted CI, both architectures, no GPU | `check`; integration with LiveKit and fake engines; integration and e2e with CPU engines (`base.en`, Kokoro CPU); image builds, scans, SBOMs, signing |
  | The reference machines (B300 server, DGX Spark) | `mise run test-gpu` (the integration suite against the GPU engines) and `mise run load` (R6), per target |
  | Developer Macs | everything except the GPU suites; engines on Metal and CPU |

  The GPU suites are triggered manually on the reference machines until a
  self-hosted runner exists for each target; providing those runners is an
  open infrastructure item (§14 Q6). Releases record which GPU suite run,
  on which machine and commit, they rely on.


## 3. What the runtime guarantees

These are the properties a host relies on. Each is tested (§8) and each is
a rule in the contract text (§4).

1. **Speech only.** No model, no tools, no prompts. A dependency test proves
   it (§9.3).
2. **Verbatim.** Every utterance is posted as transcribed, with only
   whitespace and NFC normalisation. Every item is spoken as sent.
3. **Truthful playback facts.** The worker never reports an item as completed
   unless all of its audio was played out to the room, and always reports
   what was cut off or dropped and why (§4.5).
4. **Stateless.** Nothing survives the session: no files, no cache of text or
   audio, no state between sessions.
5. **Asker only.** It reads replies only from the stream the host returned
   for this session, and listens only to the microphone track of the
   participant identity the host named. Everything else in the room is
   ignored (§5.6).
6. **No content in telemetry or crash output,** proven by a canary across the
   worker and the reference LiveKit and engine configurations.
7. **No silent fallback.** A failing engine ends the session with a reason
   the host sees, after a fixed spoken notice.
8. **It always says goodbye.** On every path after a pass is held, the worker
   sends `EndSession` before it leaves the room (§5.3).

## 4. Host contract: `voice-host-v1`

### 4.1 Form

The contract lives in `docs/contracts/voice-host-v1/`:

| Path | What |
|---|---|
| `README.md` | the normative text: definitions (host, worker, pass, service-caller listener, item), every MUST in this section as numbered rules (`VH-…`) that conformance cases cite |
| `proto/laenenai/voicehost/v1/host.proto` | `VoiceHostService`: the unary calls the host serves |
| `proto/laenenai/voicehost/v1/events.proto` | `ReplyEvent`: the reply stream's event payloads |
| `proto/laenenai/voicehost/v1/dispatch.proto` | `DispatchMetadata`: the dispatch metadata, in proto-JSON |
| `proto/laenenai/voicehost/v1/testing.proto` | `VoiceHostTestService`: the test-only hooks host-side conformance needs (§4.11) |
| `proto/buf.yaml` | lint `STANDARD` + `COMMENTS`; breaking `FILE` |
| `conformance/tests.yaml` | the cases, each tagged `runtime`, `host` or `both`, each citing rules |
| `conformance/tests.json` | generated from `tests.yaml` (`mise run generate`), committed |
| `fixtures/` | canonical requests, responses and events in proto-JSON |
| `.gitattributes` | `* text eol=lf`, so the content digest is the same on every checkout |

- **Protobuf is the single source.** The unary calls use Connect. The reply
  stream is SSE whose `data:` lines are the proto-JSON encoding of
  `ReplyEvent`, so one schema covers everything and `buf breaking` guards all
  of it. No separate JSON schema.
- **SDK-free.** The repository publishes no client or server library. A host
  generates its own code from the protos with any Connect or protobuf
  toolchain. The runtime's own generated Python lives in
  `src/voice_runtime/contract/gen/` and is committed.
- **Package:** `laenenai.voicehost.v1`. No host name appears in any
  identifier, comment or fixture.

### 4.2 Versioning, pinning and compatibility

- **Pin by content, not by commit.** A git commit is not a stable name:
  squash merges and rebases rewrite it, and a commit cannot name itself. The
  contract's pin is its **content digest**:
  - list every regular file under `docs/contracts/voice-host-v1/`, by POSIX
    path relative to that directory, sorted by the UTF-8 bytes of the path;
  - write one line per file, `<lowercase hex SHA-256 of the file's bytes>
    <two spaces> <path>\n` (the `sha256sum` format);
  - the digest is `sha256:` plus the hex SHA-256 of those lines.
  `scripts/contract_digest.py` computes it; its algorithm is also stated in
  the contract README with a test vector, so a host can recompute it in any
  language.
- **`CONTRACT_DIGEST`.** `mise run generate` writes the digest into
  `src/voice_runtime/contract/__init__.py` as `CONTRACT_DIGEST`, beside
  `CONTRACT = "voice-host-v1"`; `mise run gen-check` fails when it is stale.
- **Accepted versions** are listed in `docs/contracts/ACCEPTED.toml`, outside
  the contract directory so that recording an acceptance does not change the
  digest. Each entry has the digest, the commit where it was accepted (for
  navigation only), the date and who accepted it. `buf breaking` runs against
  the latest accepted entry's commit.
- **Within v1, only additive changes:**
  - new fields, new enum values, new event kinds and new optional calls;
  - receivers ignore unknown fields; an unknown enum value is treated as the
    `UNSPECIFIED` value; an unknown `ReplyEvent` kind is skipped and counted
    (`voice_runtime.events.unknown`), never logged with its content;
  - a new call is used only after the host has said it serves it. v1 has no
    capability negotiation, so the first new call adds one, additively.
- **Anything else is `voice-host-v2`:** new directory, new proto package,
  new `CONTRACT` value. A runtime release can speak v1 and v2 side by side
  during a migration; the dispatch metadata's `contract` says which.
- **Interoperation within v1:** every accepted v1 digest interoperates with
  every other, by the additive rule. The worker sends its `CONTRACT_DIGEST`
  in the `Voice-Host-Contract-Digest` header for the host's telemetry; it is
  never a reason to refuse within v1.
- **The worker refuses** a dispatch whose `contract` it does not speak: it
  leaves the room without redeeming and counts
  `dispatch.rejected{reason=contract}`.
- **Moving a host's pin** is a change agreed by the runtime lead and that
  host's lead, recorded in the host's own decision record, with a passing
  host-side conformance run at the new digest.

### 4.3 Transport, identity and the pass

- **Unary calls:** Connect over HTTPS, protobuf binary encoding, `POST` only,
  on the host's service-caller listener.
- **Workload identity (mTLS):** the worker presents a client certificate and
  key read from file paths (`…_TLS_CERT_FILE`, `…_TLS_KEY_FILE`), re-read when
  they change (checked every 30 s), so the platform (for example SPIFFE/SPIRE
  or cert-manager) can rotate them. **The identity grants nothing by itself.**
  All workers of a fleet share one identity, so the identity alone cannot
  tell one session's worker from another's; the pass and the agent identity
  check (§4.4) do that.
- **Host identity:** the worker verifies the host's server certificate
  against `…_HOST_CA_FILE` and the configured host name, on both the
  service-caller listener and the stream origin. No system trust store for
  host calls.
- **The pass is certificate-bound** in the manner of RFC 8705 [S14]: at issue,
  the host records the SHA-256 thumbprint of the client certificate presented
  on that call (`cnf.x5t#S256`, or an equivalent record if the pass is
  opaque). On **every** unary call and on the stream, the host accepts the
  pass only when the presented client certificate has that thumbprint. A
  pass copied out of the worker is useless without the worker's private key.
  - The worker sends the pass as `Authorization: Bearer <pass>` and never
    parses it.
  - **Certificate rotation needs proof of the old key.** All workers of a
    fleet share one workload identity, so "same identity" alone would let
    any fleet certificate holding a stolen pass rebind it. Rebinding
    therefore requires proof of possession of the **previously bound**
    private key:
    - when the worker loads a new certificate, it keeps the previous private
      key in memory (as a `Secret`, never written anywhere) until every live
      session has rebound, and renews the pass of every live session at once
      over a connection that presents the new certificate;
    - that `RenewPass` carries a `RebindProof`: the new certificate's SHA-256
      thumbprint and a signature, made with the **old** private key, over the
      domain-separated bytes
      `"voice-host-v1/rebind\n" + session_id + "\n" + request_id + "\n" +
      lowercase-hex(new thumbprint)`. The signature scheme follows the old
      key's type: ECDSA P-256 with SHA-256 (DER), Ed25519, or RSA-PSS with
      SHA-256;
    - the host keeps the bound certificate's public key (not a secret) with
      the session, verifies the signature against it, checks that the proof's
      thumbprint equals the certificate presented on this call and that the
      presented certificate carries the session's workload identity, and only
      then binds the new pass to the new certificate;
    - **no valid proof, no rebind:** the host refuses the call
      (`UNAUTHENTICATED`). The worker cannot renew, and the session ends with
      `PASS_LOST` when the old pass expires;
    - all other calls, and `RenewPass` without a certificate change, require
      the exact bound certificate and carry no proof.
- **The reply stream** is served from `reply_stream_url`, returned by
  `RedeemClaim`. The worker accepts it only if it is `https` and its origin
  equals the configured `…_HOST_STREAM_ORIGIN`; otherwise it ends the session
  (`HOST_PROTOCOL_ERROR`). The stream origin MUST require the client
  certificate and check the pass binding like the unary calls do.

### 4.4 Calls (worker → host)

Every request carries the `Voice-Host-Contract: voice-host-v1` header, so a
host can refuse a contract it does not serve.

**`RedeemClaim`**

- Request: `claim_code`, `room_name`, `dispatch_id`, `agent_identity` (the
  worker's own participant identity in the room), `request_id` (UUIDv7),
  `person_away_seconds`.
- Response: `pass`, `pass_ttl_seconds`, `session_id`, `session_ttl_seconds`,
  `participant_identity` (the person's), `reply_stream_url`, and for
  information only `pass_expires_at` and `session_deadline`.
- Rules:
  - single use; the host checks the claim against the room and dispatch it
    was minted for, and refuses it if older than 60 s;
  - the room must be **live: it exists and has not ended.** The person need
    not have joined yet; the worker may redeem before the client connects;
  - the host confirms through LiveKit's room API that a participant with
    `agent_identity` is in that room and is an agent participant. A claim
    presented by a worker that is not in the room is refused, even with a
    valid code;
  - the claim is consumed atomically and redemption is rate-limited per
    caller and globally;
  - **idempotent by `request_id`:** a retry with the same `request_id`, the
    same claim, the same workload identity, **the same `agent_identity` and
    the same `dispatch_id`** as the first redemption, within the claim's
    lifetime, returns the **same `session_id` and a freshly minted pass,
    which revokes the earlier pass.** A retry that differs in any of these
    is refused like any other claim refusal. The host stores only a keyed
    hash of `request_id`
    mapped to the session, for the claim's lifetime, and never stores passes
    at rest;
  - `person_away_seconds` tells the host how long the worker will wait for
    the person to come back (§5.3), so the host's own timers agree with the
    worker's.

**`RenewPass`**

- Request: `session_id`, `request_id`, and `rebind_proof` only after a
  certificate rotation (§4.3). Response: `pass`, `pass_ttl_seconds`,
  `pass_expires_at` (information).
- Rules: needs the current pass, bound per §4.3. The host renews only while
  the session is live, the room is live, **and** the agent identity from
  `RedeemClaim` is still in the room (checked through the room API). The new
  pass's lifetime never exceeds the session's remaining time. The old pass
  stays valid until its own expiry, so in-flight calls do not fail.
  Idempotent by `request_id`.

**`PostUtterance`**

- Request: `session_id`, `utterance_id` (UUIDv7), `seq`, `text`,
  `speech_started_at`, `speech_ended_at`, `playback` (a `PlaybackSnapshot`,
  §4.5), `stt` (§4.6), `last_event_id` (the id of the last stream event the
  worker had processed when the person's speech started).
- Response: empty.
- Rules: idempotent by `utterance_id`; the text is verbatim (§4.6).

**`ReportPlayback`**

- Request: `session_id`, `report_id` (UUIDv7), `seq`, `event` (one
  `PlaybackEvent`, §4.5). Response: empty.
- Rules: sent for every playback event, as it happens. Idempotent by
  `report_id`.

**`EndSession`**

- Request: `session_id`, `reason` (`EndReason`). Response: empty.
- Rules: sent before the worker leaves the room on every path after a pass
  is held. Best effort: the host MUST also end sessions on its own (§4.8).
  Idempotent.

**`seq`:** one counter per session, starting at 1, shared by
`PostUtterance` and `ReportPlayback`, strictly increasing in the order the
worker observed the facts. Retries reuse the original `seq`. The host orders
facts by `seq`, never by arrival, because calls can overtake each other on
retry.

**Relative lifetimes are authoritative.** `pass_ttl_seconds`,
`session_ttl_seconds` and a prompt's `ttl_ms` are measured by the worker from
the moment it receives them, on its monotonic clock, so clock skew between
host and worker cannot stretch or shrink them. The absolute times sent beside
them are for logs and debugging only.

**`EndReason`** (content-free; the host may pass it on to its client, for
example to show "voice is restarting", "voice is unavailable" or "voice
ended"):

| Value | Set by | Meaning |
|---|---|---|
| `PARTICIPANT_LEFT` | worker | the person left and did not return in time |
| `IDLE` | worker | nobody spoke for the idle period |
| `DEADLINE` | worker or host | the session's lifetime ran out |
| `HOST_ENDED` | worker | the host ended it (stream `session.end`, a refusal, or the room was deleted) |
| `PASS_LOST` | worker | the pass could not be renewed |
| `STREAM_LOST` | worker | the reply stream could not be kept or resumed |
| `HOST_UNAVAILABLE` | worker | host calls failed repeatedly |
| `HOST_PROTOCOL_ERROR` | worker | the host broke the contract |
| `STT_FAILED`, `TTS_FAILED` | worker | an engine failed |
| `MEDIA_LOST` | worker | the worker lost its LiveKit connection and could not resume |
| `WORKER_DRAINING` | worker | the worker is shutting down (deploy) |
| `WORKER_ERROR` | worker | an internal error |
| `WORKER_LOST` | host | the agent participant left the room before any `EndSession` |
| `STREAM_NOT_OPENED` | host | the worker never opened the reply stream within the buffer bounds (§4.7) |

**Times** are `google.protobuf.Timestamp` in UTC, truncated to microseconds.
**Ids** the worker creates are UUIDv7. **Ids** the host creates
(`session_id`, `reply_id`, item ids) are opaque strings of at most 128 bytes
from `[A-Za-z0-9._~-]`; anything else is a protocol error. Item ids are
unique within a session.

### 4.5 Playback facts: facts, not decisions

The host may ask the person to confirm something, for example by reading back
an action and asking for a phrase. Deciding whether an answer confirms
anything is entirely the host's. The worker's job is to say precisely what
was played and when the person began to speak, and nothing else.

There are two shapes, each with one meaning:

```proto
// On PostUtterance: the state at the moment the person's speech started.
message PlaybackSnapshot {
  google.protobuf.Timestamp observed_at = 1;      // = speech_started_at
  string playing_item_id = 2;                     // item playing at that moment, or empty
  uint32 playing_played_ms = 3;                   // how much of it had played
  string last_completed_item_id = 4;              // last item played out in full, or empty
  google.protobuf.Timestamp last_completed_at = 5;
}

// On ReportPlayback: one thing that happened.
message PlaybackEvent {
  google.protobuf.Timestamp at = 1;
  oneof kind {
    ItemCompleted completed = 2;   // item_id, duration_ms
    ItemCutOff cut_off = 3;        // item_id, cause, played_ms
    ItemsDropped dropped = 4;      // item_ids, cause
  }
}

enum StopCause {
  STOP_CAUSE_UNSPECIFIED = 0;
  STOP_CAUSE_BARGE_IN = 1;          // the person spoke over it
  STOP_CAUSE_SUPERSEDED = 2;        // a newer reply.start
  STOP_CAUSE_EXPIRED = 3;           // a prompt not started within its ttl
  STOP_CAUSE_PERSON_AWAY = 4;       // the person disconnected
  STOP_CAUSE_SESSION_END = 5;       // the session is ending
  STOP_CAUSE_TURN_END = 6;          // the person's turn ended while it played,
                                    // even if the speech was shorter than the
                                    // barge-in minimum
}
```

- **The snapshot is taken when the VAD reports speech start,** not when the
  turn ends. If the person starts talking while a read-back is still
  playing, the snapshot names it in `playing_item_id`, even when the speech
  is shorter than the barge-in minimum and nothing was cut. If the speech
  then also cut it, a separate `ReportPlayback(cut_off{BARGE_IN})` with a
  lower `seq` than the utterance says so. A turn that **ends** while an item
  plays always cuts it (`TURN_END`), even when the speech was shorter than
  the barge-in minimum; LiveKit does this, and the worker reports it as
  such.
- **"Completed" means played out to the room.** The worker plays **one item
  at a time** and takes its facts only from the audio sink's
  `playback_finished(playback_position, interrupted)` event, never from
  LiveKit's `SpeechHandle` (whose `interrupted` means only "an interrupt was
  requested", and which has no position; S0 found a case where it said
  interrupted while the whole item was heard).
  - `duration_ms` is our own count of the item's samples;
  - `played_ms = min(playback_position, duration_ms)`;
  - completed = `interrupted == False`;
  - an interrupt that lands in the item's last few milliseconds is reported
    as `cut_off` with `played_ms == duration_ms`. **The contract allows
    that:** the item was stopped, even though all its audio had been pushed.
    A host that wants "heard in full" uses `completed`, not `played_ms`.
- **Timing caveats the host must allow for.** The worker's timestamps are
  taken at the worker:
  - completion is recorded when playout at the worker finishes, **before**
    the audio crosses the network and the client's jitter buffer, so the
    person hears the end later (typically 50–300 ms);
  - speech start is recorded when the worker's VAD recognises speech in audio
    that has already crossed the network, so the person began earlier
    (typically 100–400 ms).
  So a host that wants "the answer came after the read-back finished" MUST
  apply a margin: for example, treat the answer as overlapping when
  `speech_started_at - last_completed_at` is below the margin.
- **The margin is set by measurement, with safety first.** Task M8 measures,
  for each candidate margin, both error rates on the echo-heavy and
  car-network profiles:
  - **missed overlaps** (unsafe): the person really started before hearing
    the end, but the margin calls it "after";
  - **false overlaps** (annoying): the person answered after the end, but the
    margin calls it overlapping and the host must ask again.
  The recommended margin is the smallest one that makes missed overlaps about
  zero at p99 on both profiles; the contract publishes it together with the
  false-overlap rate it causes. Natural response gaps in conversation are
  about 200 ms, so a margin well above that will make some prompt answers
  look like overlaps; that cost is accepted and made visible, not hidden.
  Until M8 reports, the provisional recommendation is at least 500 ms.
- **Truthfulness is a conformance rule** (`VH-PLAY-*`): the worker never
  reports completion for an item that was cut off, dropped or never started;
  every item it accepted ends in exactly one of completed, cut off or
  dropped, and is reported exactly once. The `PlaybackLedger` is
  property-tested for it (§8.2).
- **A host's confirmation rule**, as an illustration only: accept a
  confirmation when the snapshot's `last_completed_item_id` is the read-back
  prompt, `playing_item_id` is empty, the margin holds, and the text matches
  the host's own phrase rule. The runtime never sees or implements such a
  rule.
- **Ordering rule for confirmations (host MUST):** a host that treats an
  utterance as confirming a read-back MUST also have received that prompt's
  `ItemCompleted` report with a `seq` lower than the utterance's `seq`. If
  the report is missing (for example lost after its retries), the host does
  not confirm and asks again: the failure is safe.
- **The requirement "an answer counts only after the read-back finished"
  is met by these facts**, not by the worker holding utterances back. The
  worker posts every utterance as soon as it has the text; it never delays,
  drops or merges one because of what is playing.

### 4.6 Utterance text

- **Normalisation is fixed and minimal:** Unicode NFC, leading and trailing
  whitespace removed, runs of whitespace collapsed to one space. Nothing
  else: no case change, no punctuation change, no filtering. The contract
  names it `text_normalisation = "nfc-ws-v1"`.
- **Empty after normalisation:** not posted; counted as
  `utterances{outcome=empty}`.
- **Acoustic signals, not meaning:** `stt` carries the engine's own
  `no_speech_prob` and `avg_logprob` (from `verbose_json`) and the language
  it detected. The worker does not act on them; the host may (for example,
  by refusing a confirmation in a noisy car). Whisper can produce text from
  noise, and only the host may decide what that text is worth.
- **Limits:** at most 5,000 characters; at most 60 s of audio per turn (the
  worker forces the end of a turn at 60 s).

### 4.7 Reply stream (host → worker)

`GET reply_stream_url` with `Accept: text/event-stream`, the pass, the client
certificate, and `Last-Event-ID` on every connection after the first. Each
event has `id:`, `event:` (the kind) and one `data:` line holding the
proto-JSON `ReplyEvent`.

**Ids and replay:**

- Ids are decimal `uint64`, strictly increasing within the session.
- The **first** connection, without `Last-Event-ID`, receives every event
  since the session started.
- A connection with `Last-Event-ID: n` receives **every** event with an id
  greater than `n`, in order, then live events. If the host cannot deliver
  all of them, it answers `410 Gone` and sends nothing. **Never a partial
  replay.**
- The host keeps every event until the first connection, and then at least
  60 s of events.
- **Until the first connection, the host's buffer is bounded:** at most 64
  events of at most 16 KiB each (the §4.7 limits), and no longer than the
  worker's `AWAITING_PERSON` window (60 s from redemption). If either bound
  is exceeded before the worker connects, the host ends the session with
  `STREAM_NOT_OPENED` and discards the buffer.
- Duplicates (an id at or below the last processed) are dropped by the
  worker.

**The stream lives no longer than its pass.** The host MUST close the stream
when the pass it was opened with expires or is revoked. The worker, after
every successful renewal, opens a new stream with the new pass and
`Last-Event-ID`, and closes the old one once the new one is open
(make-before-break); duplicates are dropped by id. A stream closed for an
expired or revoked pass is reconnected only with a newer pass.

**Events:**

| Kind | Payload | What the worker does |
|---|---|---|
| `reply.start` | `reply_id`, `in_response_to` (utterance id or empty) | Makes `reply_id` the **current reply**. Cuts off the playing item (`SUPERSEDED`), whether a segment or a prompt, and drops every queued item (`SUPERSEDED`). |
| `reply.segment` | `reply_id`, `item_id`, `text` | If `reply_id` is the current reply and that reply is open, queues the text for speech in order; synthesis starts at once. If `reply_id` is an earlier reply, the segment is dropped and reported (`SUPERSEDED`). If the current reply was closed by a barge-in, the segment is dropped and reported (`BARGE_IN`). A `reply_id` never started is a protocol error. |
| `reply.end` | `reply_id` | Marks the reply complete. |
| `prompt` | `item_id`, `text`, `awaits_answer`, `ttl_ms`, `expires_at` (information) | Prompts belong to no reply. A prompt is played after the item now playing and ahead of queued segments; several prompts keep their order. If it has not **started** within `ttl_ms` of receipt, it is dropped and reported (`EXPIRED`). `awaits_answer` changes nothing in the worker. |
| `session.end` | `reason`, optional `farewell` (`item_id`, `text`) | Lets the item now playing finish, drops the queue (`SESSION_END`), speaks the farewell if given, sends `EndSession(HOST_ENDED)` and leaves. |
| `ping` | none | Keeps the stream alive. The host sends one at least every 10 s; 20 s without any event means the stream is dead. |

**Barge-in closes the current reply:** the playing item is cut off
(`BARGE_IN`), every queued item is dropped (`BARGE_IN`), and later segments of
the same reply are dropped (`BARGE_IN`) until the next `reply.start`. A
prompt that arrives after a barge-in is new host intent and is played. The
host can tell what the worker had received when the person spoke from
`PostUtterance.last_event_id`.

**Host guidance (informative):** after a prompt with `awaits_answer`, a host
normally sends nothing further until an utterance arrives or the prompt's
time runs out.

- **The worker never rewrites host text.** It applies `nfc-ws-v1` and
  nothing else. If a segment is unsuitable for speech, that is the host's to
  fix.
- **Limits:** `text` at most 2,000 characters; an event at most 16 KiB; at
  most 64 items queued. A violation ends the session with
  `HOST_PROTOCOL_ERROR`: the host is broken, and speaking half of a broken
  stream is worse than stopping.

### 4.8 What the host must do

The contract states these as MUSTs; the host-side conformance cases test the
observable ones.

- **Claim:** at least 128 bits of randomness; stored only as a keyed hash;
  bound to session, room and dispatch; single use; consumed atomically;
  expires within 60 s; rate-limited per caller and globally; refusals carry
  no reason (§4.9); redeemable only by an agent participant that is in the
  room (§4.4).
- **Pass:** lifetime at most 300 s; bound to the client certificate (§4.3);
  renewed only while the session is live, the room is live, and the agent is
  in the room; never beyond the session's end; revoked at session end;
  authorises only this session's calls and stream; never stored at rest.
- **Stream:** serves only this session's person; requires the client
  certificate; closes when its pass expires or is revoked; pings at least
  every 10 s; replays per §4.7; bounds its buffer before the first
  connection (§4.7).
- **Rebind:** only with a valid `RebindProof` from the previously bound key
  (§4.3).
- **Confirmations,** if the host has them: the ordering rule of §4.5.
- **Session end on its own:** from its own deadline, a reconcile timer, and
  LiveKit webhooks.
  - **Webhooks may only shorten a session, never extend one.** Each webhook
    is verified the way LiveKit's `WebhookReceiver` does: the
    `Authorization` header is an HS256 JWT signed with the API secret whose
    issuer is the API key, and its `sha256` claim must equal the base64
    SHA-256 of the raw, unparsed body [S5][S6]. On top of that the host
    checks `iat` freshness and drops duplicate event ids.
  - **When the agent participant leaves the room before any `EndSession`**
    (the participant-left webhook for `agent_identity`, or the room API),
    the host ends the session with `WORKER_LOST`.
- **The person's reconnects:**
  - the client's LiveKit token needs to be valid only long enough to join;
    LiveKit refreshes a connected participant's token itself;
  - short network drops are resumed by the client SDK's own reconnect, which
    the worker sees as at most a brief `PERSON_AWAY`;
  - the client asks the host to rejoin only after its SDK's own reconnect
    has failed; the host then mints a fresh client token with the **same**
    participant identity, so LiveKit replaces the old connection, and the
    worker resumes if the person is back within `person_away_seconds`;
  - only the host decides who may rejoin.
- **Never** asks the worker to send content anywhere but the host.

### 4.9 Errors

Connect error codes, with one detail message `VoiceHostError { Reason
reason; }` where a reason is safe to give. The worker's retry policy (§7.2)
keys off the code.

| Situation | Code | Detail | Worker does |
|---|---|---|---|
| Claim refused for any reason (used, expired, wrong binding, room not live, agent not in room) | `PERMISSION_DENIED` | none, deliberately: the refusal must not say which check failed | leave the room; no retry |
| Pass expired, revoked, presented with the wrong certificate, or a rebind without a valid proof | `UNAUTHENTICATED` | none | stop; `PASS_LOST` |
| Session no longer live | `FAILED_PRECONDITION` | `SESSION_ENDED` | stop; `HOST_ENDED` |
| Contract not served | `FAILED_PRECONDITION` | `CONTRACT_UNSUPPORTED` | stop; `HOST_PROTOCOL_ERROR` |
| Request invalid | `INVALID_ARGUMENT` | none | no retry; a bug, counted |
| Rate limited | `RESOURCE_EXHAUSTED` | none; `Retry-After` honoured within the call's budget | retry within budget |
| Host overloaded or down | `UNAVAILABLE`, `DEADLINE_EXCEEDED`, connect errors | none | retry within budget |
| Anything else | as sent | ignored | no retry; counted |

On the stream: `401` (pass) → renew, then reconnect once; a second `401` →
`PASS_LOST`. `410` → `STREAM_LOST`. Other `4xx` → `HOST_PROTOCOL_ERROR`.
`5xx` and network errors → reconnect within the stream's budget.

### 4.10 Dispatch metadata

Proto-JSON of `DispatchMetadata`, at most 4 KiB:

```json
{"contract": "voice-host-v1", "claimCode": "<base64url, 22–64 chars>", "traceparent": "00-…"}
```

The worker validates shape and size before anything else, never logs it,
and keeps the claim code in a `Secret` (§9.2) until it is redeemed, then
drops it. LiveKit server may keep dispatch metadata in its own state; the
claim's 60 s single-use lifetime and its binding to the agent in the room are
what make that acceptable.

### 4.11 Conformance

- **`conformance/tests.yaml`** lists cases. Each has an id, the rules it
  covers, a side (`runtime`, `host`, `both`), a script of steps and the
  expected observable results.
- **Runtime side:** this repository runs every `runtime` and `both` case
  against **`FakeHost`** on every change (`mise run test`).
- **Host side:** **`FakeRuntime`** plays the worker's part against a real
  host. It registers with the host's LiveKit server as an agent worker under
  a test `agent_name`, so the host's real dispatch path, the agent-in-room
  check and the participant-left webhook are all exercised. It then redeems,
  renews, posts, reports, reads the stream, rotates its certificate, leaves
  without `EndSession`, and checks the host's answers. Hosts run it in their
  own CI from the conformance image (§9.6, §12), with a LiveKit dev server,
  at their pinned digest; the runner refuses to run cases whose digest
  differs from the `--contract-digest` it is given.
- **`VoiceHostTestService`** (test-only) lets host-side conformance mint a
  claim and dispatch, read a session's state and end a session. A host
  enables it only in its test environment; a host-side case checks that the
  production listener refuses it.

Representative cases (the full list is task C7's):

| Id | Side | Checks |
|---|---|---|
| `claim.single_use` | both | a second redemption with a new `request_id` is refused |
| `claim.idempotent_retry` | both | the same `request_id` returns the same session and a new pass; the earlier pass is refused afterwards; the same `request_id` with a different `agent_identity`, or a different `dispatch_id`, is refused |
| `claim.agent_not_in_room` | host | a valid claim from a worker not in the room is refused |
| `claim.opaque_refusal` | host | expired, reused, wrong-room and not-in-room refusals are byte-identical |
| `pass.max_lifetime` | host | `pass_ttl_seconds ≤ 300` |
| `pass.cert_bound` | host | the pass with another certificate of the same identity is refused on every call except `RenewPass` |
| `pass.rebind_on_rotation` | both | after rotation, `RenewPass` with the new certificate and a valid `RebindProof` succeeds and binds the new pass to it |
| `pass.rebind_requires_old_key` | host | a rebind with a fleet certificate of the same identity but no proof, a proof signed by another key, a proof over another thumbprint or another `request_id` is refused; the session then ends with `PASS_LOST` at the old pass's expiry |
| `pass.renew_after_end` | host | renewal after end is refused |
| `pass.renew_agent_gone` | host | renewal after the agent left the room is refused |
| `utterance.idempotent` | both | a repeated `utterance_id` is a no-op |
| `utterance.verbatim` | runtime | the posted text is the STT text under `nfc-ws-v1`, byte for byte |
| `seq.monotonic` | runtime | `seq` rises across `PostUtterance` and `ReportPlayback`; retries reuse it |
| `playback.snapshot_while_playing` | runtime | speech shorter than the barge-in minimum during a prompt → `playing_item_id = prompt`, no cut |
| `playback.barge_in` | runtime | speech over a prompt → `cut_off{BARGE_IN}` with a lower `seq` than the utterance |
| `playback.complete_then_answer` | runtime | prompt played out, then speech → `last_completed_item_id = prompt`, `playing_item_id` empty |
| `playback.exactly_once` | runtime | generated sequences: each item ends in exactly one terminal state, reported once; never a false completion |
| `playback.cut_at_end` | runtime | an interrupt in an item's last milliseconds is reported as the sink saw it: `cut_off` (possibly with `played_ms == duration_ms`) when the sink says interrupted, `completed` only when it says not interrupted |
| `playback.turn_end_cut` | runtime | a turn ending during playout, with speech below the barge-in minimum, cuts the item with `TURN_END` |
| `reply.late_segment_superseded` | runtime | a segment of an earlier reply is dropped (`SUPERSEDED`) |
| `reply.late_segment_after_barge_in` | runtime | a segment of the current reply after a barge-in is dropped (`BARGE_IN`) |
| `prompt.ordering` | runtime | a prompt plays after the current item and before queued segments |
| `prompt.expired` | runtime | a prompt not started within `ttl_ms` is dropped (`EXPIRED`) |
| `stream.first_connection_full` | both | the first connection gets every event since session start |
| `stream.replay_complete` | both | reconnect with `Last-Event-ID` gets every later event once |
| `stream.gone` | both | `410` ends the session with `STREAM_LOST` |
| `stream.closed_on_revoke` | host | the stream closes when its pass expires or is revoked |
| `stream.unopened_buffer_bounded` | host | with no stream connection, a 65th event or the end of the 60 s window ends the session with `STREAM_NOT_OPENED` |
| `stream.reconnect_after_renewal` | both | after renewal the worker reconnects with the new pass and loses no event |
| `stream.requires_cert` | host | the stream refuses a connection without the bound certificate |
| `limits.oversize_event` | runtime | a 17 KiB event ends the session with `HOST_PROTOCOL_ERROR` |
| `end.always_before_leaving` | runtime | `EndSession` precedes leaving the room on every path, with the right reason |
| `end.worker_lost` | both | an agent that leaves without `EndSession` → the host ends the session with `WORKER_LOST` |
| `end.farewell` | runtime | `session.end` with a farewell speaks it, reports it with its `item_id`, then ends |
| `test_service.not_on_production` | host | the production listener refuses `VoiceHostTestService` |

## 5. Architecture

### 5.1 Principles

- **Functional core, imperative shell.** The session's decisions about its
  own lifecycle and its speech queue live in pure code that takes events and
  returns effects. It does no I/O, reads no clock and is tested
  exhaustively.
- **Ports and adapters.** Every external thing is behind a `Protocol` in a
  `ports.py`: LiveKit media, the host, STT, TTS, the clock, telemetry. Every
  adapter has a fake, and every port has a conformance suite that both the
  fake and the real adapter pass (CONVENTIONS.md, "Testing").
- **Dependencies point inward,** enforced by import-linter:
  `domain` ← `session`, `playback` ← adapters ← `worker`. The core never
  imports `livekit`, `httpx` or `connectrpc`.
- **One owner per policy.** Retries live in our adapters only; LiveKit's own
  STT and TTS retries are switched off (§7.2), so there is exactly one retry
  policy to read and test.
- **Content and secrets are typed.** Utterance text and host text travel as
  `Content`, credentials as `Secret`. Both render as a fixed placeholder in
  every rendering Python has (§9.2), and are revealed only at the adapter
  boundary that sends them.

### 5.2 Package layout

```
src/voice_runtime/
  __init__.py            # __version__ only
  __main__.py            # python -m voice_runtime → cli.main
  cli.py                 # `voice-runtime start | check-config | version`
  domain/                # pure types; no I/O, nothing imported but stdlib
    content.py           # Content, Secret (redacting wrappers)
    ids.py               # UtteranceId (UUIDv7), host id validation
    clock.py             # Clock protocol, SystemClock, FakeClock
    enums.py             # EndReason, StopCause, SessionState, FixedPrompt
    playback.py          # PlaybackSnapshot, PlaybackEvent (domain mirrors)
    errors.py            # the exception hierarchy (§5.7)
  config/
    settings.py          # Settings (pydantic-settings), validation
    files.py             # SecretFile: file-backed secret with reload
  contract/
    __init__.py          # CONTRACT, CONTRACT_DIGEST (generated)
    gen/                 # buf output, committed, never edited
    codec.py             # proto ⇄ domain, size and id checks, DispatchMetadata
  session/
    machine.py           # SessionMachine: pure; event → (state, [Effect])
    speech_queue.py      # SpeechQueue: pure; current reply, prompts, drops
    effects.py           # Effect types: CallHost, Speak, Stop, StartTimer, Leave…
    runner.py            # SessionRunner: drives machine and queue, owns tasks
  playback/
    ledger.py            # PlaybackLedger: queued/started/completed/cut/dropped, seq
  host/
    ports.py             # HostPort, ReplyStreamPort
    connect_client.py    # Connect adapter (mTLS, pass header, retries)
    sse.py               # SSE parser (pure, property-tested)
    stream.py            # ReplyStream: reconnect, Last-Event-ID, make-before-break
    retry.py             # RetryPolicy, budgets, full-jitter backoff
  speech/
    ports.py             # SpeechToText, TextToSpeech (the engine seam, §5.8)
    openai_stt.py        # multipart POST /v1/audio/transcriptions (verbose_json)
    openai_tts.py        # POST /v1/audio/speech, streamed PCM
    audio.py             # WAV encoding, resampling, frame sizing
  prompts/
    catalog.py           # FixedPrompt → packaged audio, checksum-verified at start
    assets/              # pre-rendered WAVs + SHA256SUMS (built by `mise run prompts`)
  media/
    ports.py             # MediaPort: events in (speech start/end, turn audio,
                         #   person away/back, room lost), say(item) → PlayoutHandle
    livekit_session.py   # AgentSession wiring (§5.6)
    livekit_speech.py    # adapts speech.ports to LiveKit's STT/TTS interfaces
    room_filter.py       # subscribes only the named person's microphone (§5.6)
  worker/
    server.py            # AgentServer: agent_name, load_fnc, drain, setup per process
    process.py           # per-process hardening: excepthooks, logging (§9.3)
    job.py               # per-job entry: validate metadata, build SessionRunner
    health.py            # readiness state and route
  telemetry/
    allowlist.py         # the closed sets of names, keys and values
    logging.py           # JSON formatter with field allow-list
    metrics.py           # instruments (§10.2)
    tracing.py           # tracer provider + AllowListSpanProcessor
conformance/             # second uv workspace member, never in the runtime image
  src/voice_runtime_conformance/
    fake_host/           # FakeHost: full host side of voice-host-v1 (Connect + SSE)
    fake_runtime/        # FakeRuntime: worker side, registers as a LiveKit agent
    fake_speech/         # FakeSpeechEngines: OpenAI-compatible STT/TTS fakes
    suites/              # port conformance suites (run_<port>_suite)
    cases.py             # loads conformance/tests.json, runs cases
    cli.py               # `voice-host-conformance run --side host --target URL --contract-digest …`
docs/contracts/voice-host-v1/   # §4.1
docs/contracts/ACCEPTED.toml
spikes/s0/               # task S0's scripts and findings (kept for reference)
tests/
  unit/  contract/  integration/  e2e/  guards/
  fixtures/audio/        # synthetic WAVs + SHA256SUMS (§8.5)
deploy/
  livekit/livekit.yaml   # reference config: no recording, content-free logging
  engines/               # whisper.cpp and Kokoro reference run configs
  k8s/                   # reference manifests: securityContext, NetworkPolicy, probes
scripts/                 # contract_digest.py, free_port.py, dev.py,
                         # neutrality_check.py, coverage_floors.py
versions.lock.toml       # LiveKit server, engines, models: versions, SHAs, digests
mise.lock                # tool binaries with checksums
Containerfile            # runtime image
Containerfile.conformance
LICENSE                  # MIT
```

The `conformance` package is a separate distribution so that nothing that
accepts any claim (`FakeHost`) can end up in the production image.
import-linter forbids `voice_runtime` importing `voice_runtime_conformance`,
and an image test asserts the package is absent from the runtime image.

### 5.3 Session state machine

One `SessionMachine` per job. States:

| State | Entered when | Leaves on | Timeout |
|---|---|---|---|
| `VALIDATING` | job accepted | metadata valid → `JOINING`; invalid or unknown contract → `ENDED` (no host call) | — |
| `JOINING` | metadata valid | room connected → `REDEEMING`; join fails or LiveKit unreachable → `ENDED` (no host call) | 10 s → `ENDED`, `WORKER_ERROR` counted |
| `REDEEMING` | room connected | pass received → `AWAITING_PERSON`; refused → leave, `ENDED` | 10 s **from room connected** → leave, `ENDED`; counted `claim.redeem{outcome=timeout}` |
| `AWAITING_PERSON` | pass held; stream opening | the named identity's microphone track subscribed **and** the stream open → `LIVE` | 60 s → `ENDING(PARTICIPANT_LEFT)`; the stream's own budget (§7.2) → `ENDING(STREAM_LOST)` |
| `LIVE` | person and stream present | see below | idle 120 s → `ENDING(IDLE)` |
| `PERSON_AWAY` | the named identity disconnected | identity back (any new connection with that identity) → `LIVE`; timeout → `ENDING(PARTICIPANT_LEFT)` | `person_away_seconds` (default 60, max 120) |
| `MEDIA_RECONNECTING` | the worker's own LiveKit connection dropped | reconnected → previous state; gave up → `ENDING(MEDIA_LOST)` (no speech possible) | LiveKit SDK's reconnect, capped at 30 s |
| `ENDING(reason)` | any end condition | spoken part done, `EndSession` sent, room left → `ENDED` | spoken part 5 s, then `EndSession` 5 s |
| `ENDED` | terminal | — | — |

States without a pass (`VALIDATING`, `JOINING`, `REDEEMING`) never call
`EndSession` (there is nothing to authorise it). In them, a refused or timed
out redemption simply leaves; the host sees the agent leave and ends the
session itself (`WORKER_LOST`).

**Events that apply in every state that holds a pass** (`AWAITING_PERSON`,
`LIVE`, `PERSON_AWAY`, `MEDIA_RECONNECTING`):

- **Pass renewal** at 60 % of the pass's TTL from receipt, ±10 % jitter; also
  at once after a certificate rotation (§4.3). Success → reconnect the stream
  with the new pass (§4.7). A refusal (`UNAUTHENTICATED`) →
  `ENDING(PASS_LOST)`, except a refused rebind: the session then keeps using
  the old certificate and pass, and ends with `PASS_LOST` when that pass
  expires; `SESSION_ENDED` → `ENDING(HOST_ENDED)`; transient
  failures retry until 5 s before expiry, then `ENDING(PASS_LOST)`.
- **Deadline:** `min(session_ttl, VOICE_RUNTIME_MAX_SESSION_SECONDS)` from
  receipt → `ENDING(DEADLINE)`. The worker enforces the host's lifetime
  locally as a second line of defence.
- **Stream `session.end`** → `ENDING(HOST_ENDED)` with the farewell.
- **Room deleted by the host** (LiveKit disconnect reason "room deleted") →
  `ENDING(HOST_ENDED)`; no spoken part (there is no room), `EndSession` best
  effort.
- **Drain:** SIGTERM → after `VOICE_RUNTIME_DRAIN_SECONDS` →
  `ENDING(WORKER_DRAINING)` with the fixed `session_restarting` prompt.

**Drain before a pass is held:** a job in `VALIDATING`, `JOINING` or
`REDEEMING` when SIGTERM arrives does not redeem; it leaves at once. If a
`RedeemClaim` is already in flight, the worker waits for it (within its
budget), and if a pass came back it goes straight to
`ENDING(WORKER_DRAINING)` with the fixed prompt once the person is present,
or without it if not.

**`ENDING`:** the item now playing may continue, but at the 5 s cap it is cut
(`SESSION_END`). The queue is dropped (`SESSION_END`). The farewell (host) or
fixed prompt (worker) is spoken within the same 5 s cap and reported with its
item id. Then `EndSession(reason)`, then leave the room. The order is fixed:
`EndSession` always before leaving, so the host can tell an orderly end from
`WORKER_LOST`.

**Inside `LIVE`, two independent sub-machines** run in parallel, because the
person can speak while the worker speaks:

- **Listening:** `QUIET` → (VAD speech start; snapshot taken; `seq`
  assigned) `PERSON_SPEAKING` → (turn detector: end of turn, or the 60 s cap)
  `TRANSCRIBING` → (text) `POSTING` → `QUIET`. Empty text → `QUIET`, nothing
  posted. Turns are processed in order; a turn that ends while the previous
  one is still transcribing or posting waits behind it, so the host sees
  utterances in the order spoken and only one STT request per session is in
  flight.
- **Speaking** (driven by the pure `SpeechQueue`, §4.7): `SILENT` ⇄
  `PLAYING(item)`. Barge-in (VAD speech lasting at least
  `BARGE_IN_MIN_SPEECH_S` while `PLAYING`) → stop audio at once, cut off the
  item, close the current reply, drop the queue. A turn that ends while
  `PLAYING` → the same, with cause `TURN_END`, even below the minimum.
  `reply.start` → supersede. Each terminal outcome (from the sink's
  `playback_finished`) → ledger → `ReportPlayback`. One item plays at a time;
  the next starts only after the previous one's `playback_finished`.

**Idle** means neither the person nor the worker has spoken for 120 s. Both
directions reset it.

**Tests:** `test_machine_table` covers every state × every event with the
next state and effects, and fails when a state or event is added without a
row. `test_every_end_path_reports_and_leaves` asserts that every path to
`ENDED` that held a pass sends `EndSession` with its reason before leaving.

### 5.4 Ledger and speech queue

- **`PlaybackLedger`** records, per item: received, queued, started (time),
  completed, cut off (time, cause, played ms) or dropped (cause). It assigns
  `seq` values, produces snapshots and events, and enforces exactly one
  terminal state per item. It is pure and is the only source of playback
  facts; the media adapter reports the sink's `playback_started` and
  `playback_finished` events to it (one item at a time, so each event
  belongs to exactly one item), and nothing else writes facts.
- **`SpeechQueue`** implements §4.7's rules: the current reply and whether it
  is open, the prompt lane ahead of segments, `ttl_ms` expiry from receipt,
  supersede and barge-in drops. It is pure and returns `Speak`, `Stop` and
  ledger effects.

### 5.5 Fixed prompts

A small closed set of pre-rendered English prompts, packaged as WAV with
checksums, so the worker can still say something when the TTS engine is the
thing that failed:

| `FixedPrompt` | Used when | Wording (tuned when built) |
|---|---|---|
| `voice_unavailable` | an engine failed, or the host is unavailable | "Sorry, voice isn't available right now. Please try again later." |
| `not_caught` | STT failed for one turn | "Sorry, I didn't catch that." |
| `not_delivered` | `PostUtterance` failed after retries | "Sorry, I couldn't pass that on. Please say it again." |
| `session_restarting` | drain | "Voice needs to restart. Please start again in a moment." |

They are generic, carry no host name and are not configurable in v1. They
are rendered by `mise run prompts` with the reference voice and committed
with `SHA256SUMS`. Rendering is not bit-reproducible, so `gen-check`
verifies the committed files against their checksums rather than
re-rendering them, and start-up verifies them again (a mismatch fails
readiness). They are reported in playback facts with reserved item ids
`fixed:<name>:<n>`, where `n` counts uses within the session.

### 5.6 LiveKit adapter

The worker uses `livekit-agents`' `AgentSession` for media, VAD, the turn
detector, interruption and playout, with **no LLM**. **No LiveKit default is
trusted:** S0 showed that the defaults publish transcripts into the room,
accept requests from any participant, rewrite host text and can resolve the
turn detector to LiveKit's cloud. Every option below is set explicitly, and
`test_session_options_explicit` asserts each value on the live session.

**Server:**

- `AgentServer` with `agent_name` from configuration, so dispatch is
  explicit only; an unnamed worker would be dispatched to every room [S2].
- `host` and `port` from configuration (`VOICE_RUNTIME_HEALTH_HOST`,
  `VOICE_RUNTIME_HEALTH_PORT`); the default binds every interface.
- Our own `load_fnc` (§7.5) replaces the default CPU-based one, which shed a
  dispatch on a busy development machine in S0.

**Session** (the settings S0 proved clean, at `livekit-agents` 1.9.1):

```python
await ctx.connect(auto_subscribe=AutoSubscribe.SUBSCRIBE_NONE)
# then subscribe only the named person's microphone track (below)

AgentSession(
    stt=<our STT adapter>, tts=<our TTS adapter>,          # no llm
    vad=inference.VAD(),                                    # local, in livekit-local-inference
    turn_handling=TurnHandlingOptions(
        turn_detection=inference.TurnDetector(version="v1-mini"),
        endpointing={"min_delay": 0.3, "max_delay": 2.5},
        interruption={"enabled": True, "mode": "vad",
                      "min_duration": BARGE_IN_MIN_SPEECH_S,
                      "resume_false_interruption": False,
                      "false_interruption_timeout": None},
        preemptive_generation={"enabled": False},
    ),
    tts_text_transforms=None,          # host text verbatim (§3.2)
    aec_warmup_duration=AEC_WARMUP_S,  # explicit; M8 decides the value
    user_away_timeout=None,            # the runner owns PERSON_AWAY
    conn_options=SessionConnectOptions(
        stt_conn_options=APIConnectOptions(max_retry=0, timeout=<§7.2 per attempt>),
        tts_conn_options=APIConnectOptions(max_retry=0, timeout=<§7.2 per attempt>),
    ),
)

await session.start(
    agent=<VoiceAgent>, room=ctx.room,
    record=False,                      # no recording or upload
    session_host=False,                # no lk.agent.session endpoint (below)
    room_options=RoomOptions(
        participant_identity=<named person>,
        text_input=False, text_output=False,
        audio_input=AudioInputOptions(pre_connect_audio=False),
        close_on_disconnect=False,
    ),
)
```

- **`TurnHandlingOptions`**, not the deprecated keyword arguments.
- **STT and TTS** are thin adapters over `speech.ports`, not LiveKit's
  OpenAI plugin. LiveKit's connection options are `max_retry=0`, so our
  adapter is the only retry policy; the port-suite case
  `attempt_count_matches_policy` counts the attempts a fake engine receives.
- **`tts_text_transforms=None`.** The default transforms strip markdown and
  emoji from host text (S0: `… **bold** _x_ 😀` became `… bold x`), which
  would break the verbatim guarantee (§3.2). `test_host_text_reaches_tts_verbatim`.
- **`aec_warmup_duration`** is set explicitly. LiveKit's default of 3 s
  suppresses barge-in at the start of every item; `AEC_WARMUP_S` starts at
  0.5 s and M8 sets it from measurement.
- **`session_host=False`.** By default the session publishes
  `lk.agent.session` byte streams to every participant (S0 saw one carry the
  transcript) and accepts `get_chat_history`, `get_agent_info` and
  `run_input` requests from any participant.
- **The one thing published** into the room is LiveKit's `lk.agent.state`
  participant attribute (listening or speaking). It carries no content.

**Turn detector and VAD: local, named, asserted.**

- The detector is `inference.TurnDetector(version="v1-mini")`, which runs the
  model embedded in the native `livekit-local-inference` wheel
  (`livekit.local_inference.EOT`), on the CPU, from audio alone. The weights
  are inside the wheel's binary: no download, no cache, no URL. The session's
  VAD (`inference.VAD()`, Silero) is in the same wheel.
- **`version="v1-mini"` is always explicit.** Without it, the detector
  resolves to the **cloud** `v1` when `LIVEKIT_DEV_MODE=1` (set by LiveKit's
  dev and console CLI) or `LIVEKIT_REMOTE_EOT_URL` is set, uses the LiveKit
  API key as an inference credential, and with `local_fallback=True` falls
  back silently. For `v1-mini`, `local_fallback` is a no-op.
- **Interruption `mode="vad"`** is explicit too; the adaptive interruption
  detector has the same cloud path.
- **Start-up refuses** to run when `LIVEKIT_DEV_MODE`,
  `LIVEKIT_REMOTE_EOT_URL` or any `LIVEKIT_INFERENCE_*` variable is set
  (`ConfigError`, naming the variable). Development tooling never sets them.
- **Start-up asserts** `turn_detection.model == "turn-detector-v1-mini"` on
  the constructed session and fails readiness otherwise.
- **Local prediction failures are counted.** A failed local prediction
  becomes probability 1.0 ("end of turn after `min_delay`") and LiveKit only
  logs it; the adapter counts it in
  `voice_runtime.turn_detector.failures` (§10.2) so the silent degradation
  is visible.
- **Tests:** `test_turn_detector_is_local_v1_mini`; `test_refuses_cloud_env`;
  `test_no_cloud_inference`, which runs a full session in a loopback-only
  network (all non-loopback egress denied) and asserts turns are detected,
  with a positive control that shows the defaults would have tried the
  network.
- **Memory:** about 370–450 MB per job process (S0 measured 368 MB peak for
  the detector alone); R6 confirms.
- **Quality:** S0's synthetic speech showed weak discrimination of
  mid-sentence pauses; M8 tunes endpointing on better synthetic and
  consented audio.

**The turn hook and speaking.**

- `Agent.on_user_turn_completed` hands the final transcript to the session
  runner and raises `StopResponse`; `llm_node` is overridden to raise, so a
  framework path that tries to generate a reply fails loudly [S4]. S0: every
  turn reached the hook, the agent was never "thinking", `llm_node` was never
  called.
- Each item is spoken with `session.say(…, allow_interruptions=True,
  add_to_chat_ctx=False)`. **Items are always interruptible:** if the
  playing item is not interruptible, LiveKit skips the turn hook and logs
  the transcript as the `extra` field `lk.pii.user_input`. Fixed prompts are
  passed as audio.
- **One item at a time.** The sink's `playback_started` and
  `playback_finished` events carry no item id, so the adapter starts the next
  item only after the previous one's `playback_finished`. Facts come only
  from those events (§4.5).
- M4a tests interrupts at −10, −1, 0, +10 and +15 ms from an item's end and
  asserts the reported facts are truthful in each case.
- **Interruption:** `BARGE_IN_MIN_SPEECH_S = 0.5`, a code constant tuned by
  M8. With it, S0 measured 0.82–0.87 s from the person's speech start to the
  cut (0.89 s to the last audio heard): input for M8 and §7.6.
  `resume_false_interruption` is off: a cut is a cut. Short barge-ins are
  measured (`voice_runtime.barge_in.speech_duration`, §10.2).

**Room I/O, limited to the named person's microphone.**

- `auto_subscribe=SUBSCRIBE_NONE`; the worker subscribes only to the track
  whose participant identity is the `participant_identity` from
  `RedeemClaim` and whose source is the microphone.
- Every other participant's tracks, and the named person's non-microphone
  tracks, are never subscribed.
- No handlers for data messages, text streams or byte streams; no RPC methods
  registered; `session_host=False`, so the session itself registers none
  either (S0 confirmed: no text, byte or RPC handlers with these settings;
  with defaults it registered `lk.chat`, `lk.agent.pre-connect-audio-buffer`
  and `lk.agent.session`).
- Text input and text output (transcription) off; pre-connect audio off.
- **Test:** `test_ignores_everything_but_named_microphone`: a room opened for
  three in the test; a third participant publishes audio, sends data and
  calls RPC; the named person publishes screen-share audio; a catch-all
  listener on every text and byte stream topic, data packet, legacy
  transcription and attribute searches for canaries. Nothing but
  `lk.agent.state` may arrive. A positive control runs the same scenario
  with LiveKit's defaults and must see the leaks, so the test proves it can
  see them.

**Telemetry and logs.** `livekit-agents` emits spans with content attributes
(`lk.pii.user_input`, `lk.pii.response.text`, `lk.pii.user_transcript`, room
names, identities) [S12] and puts content into log records' `extra` fields.
The worker never hands LiveKit's telemetry module a tracer provider; every
span passes the `AllowListSpanProcessor` (§10.3); and the log formatter drops
every `extra` field of `livekit.*` loggers (§10.4).

**LLM code inside the framework.** `livekit-agents` contains LLM
abstractions and depends on `openai`, which `import livekit.agents` imports.
That cannot be avoided by choice of package; §9.3 makes it a named exception
with guards.

### 5.7 Errors

- One hierarchy rooted at `VoiceRuntimeError`, with typed subclasses per
  port (`HostRefused`, `HostUnavailable`, `SessionEndedByHost`,
  `PassLost`, `SpeechEngineError`, `ProtocolViolation`, `MediaLost`,
  `ConfigError`).
- **No exception message ever contains content, a secret, a URL with a path
  or query string, a room name or an identity.** Messages are constant
  strings; structured fields carry enums. A test raises every error type with
  canary inputs and checks `str`, `repr` and the formatted traceback.
- Adapters translate library exceptions (httpx, connectrpc, livekit) into
  this hierarchy at the boundary; `raise … from None` where the cause's
  message could carry content (for example an HTTP error whose body echoes
  the request).
- Uncaught exceptions never reach a default handler: §9.3's process hooks
  render them content-free.

### 5.8 The speech engine seam

- **Ports:** `SpeechToText.transcribe(audio, deadline) -> Transcript` and
  `TextToSpeech.synthesize(text, deadline) -> AsyncIterator[PcmChunk]`, in
  `speech/ports.py`, each with a conformance suite (including
  `no_content_in_errors` and `attempt_count_matches_policy`).
- **v1 adapters:** one per direction, speaking the OpenAI-compatible HTTP
  protocol (`/v1/audio/transcriptions` with `verbose_json`;
  `/v1/audio/speech` with streamed PCM) to a **self-hosted** engine. The
  reference engines are whisper.cpp and Kokoro (§2.2).
- **One engine per direction per deployment, chosen by configuration**
  (`…_STT_ADAPTER`, URL, model; `…_TTS_ADAPTER`, URL, model, voice). There is
  no list of engines, no fallback and no runtime switch; changing engine is a
  configuration change, a restart and a conformance run.
- **Any other engine must pass the same port suite,** run against that
  engine, before it is used, and must run inside the deployment. v1 ships no
  adapter for a hosted provider and supports none (owner decision, §14 Q2).
- **Engines are invisible to the host.** Nothing in `voice-host-v1` names or
  depends on an engine, so a different engine never changes the contract.

## 6. Configuration

### 6.1 Rules

- **Typed settings** with `pydantic-settings`, environment prefix
  `VOICE_RUNTIME_`, validated at start-up. `voice-runtime check-config`
  validates without starting. A failure names the variable, never its value.
- **No configuration file in the repository** sets anything for a real
  deployment. Defaults exist only for values that are safe everywhere.
- **Refused environment:** start-up fails if `LIVEKIT_DEV_MODE`,
  `LIVEKIT_REMOTE_EOT_URL` or any `LIVEKIT_INFERENCE_*` variable is set
  (§5.6), naming the variable.
- **Secrets are file paths only** (`…_FILE`). The value is read at start-up
  into a `Secret`, re-read when the file changes, and never accepted
  directly in an environment variable: the settings model has no field that
  could hold one, and a test asserts that every field named like a
  credential ends in `_FILE`.
- **Every port comes from the environment.** Nothing in the runtime binds a
  fixed default. Development tooling picks free ports and exports them
  (§11.3).
- **Engine URLs** must be `https`, unless the host is loopback or the
  setting `…_ENGINE_PLAINTEXT_ALLOWED_HOSTS` lists it (for a sidecar on a
  pod network that a NetworkPolicy closes). Anything else is refused.

### 6.2 Settings

| Variable | Type | Default | Notes |
|---|---|---|---|
| `VOICE_RUNTIME_AGENT_NAME` | str | — | required; explicit dispatch name |
| `VOICE_RUNTIME_LIVEKIT_URL` | URL | — | `wss://` (or `ws://` to loopback in dev) |
| `VOICE_RUNTIME_LIVEKIT_API_KEY_FILE` | path | — | a key pair dedicated to this worker fleet |
| `VOICE_RUNTIME_LIVEKIT_API_SECRET_FILE` | path | — | |
| `VOICE_RUNTIME_HOST_SERVICE_URL` | URL | — | `https://`; the service-caller listener |
| `VOICE_RUNTIME_HOST_STREAM_ORIGIN` | origin | — | `reply_stream_url` must match |
| `VOICE_RUNTIME_HOST_CA_FILE` | path | — | verifies the host |
| `VOICE_RUNTIME_TLS_CERT_FILE` / `_TLS_KEY_FILE` | path | — | workload identity; reloaded |
| `VOICE_RUNTIME_STT_ADAPTER` | enum | `openai_compatible` | the only v1 value |
| `VOICE_RUNTIME_STT_URL` / `_STT_MODEL` | URL / str | — | |
| `VOICE_RUNTIME_STT_API_KEY_FILE` | path | none | optional |
| `VOICE_RUNTIME_TTS_ADAPTER` | enum | `openai_compatible` | the only v1 value |
| `VOICE_RUNTIME_TTS_URL` / `_TTS_MODEL` / `_TTS_VOICE` | URL / str / str | — | |
| `VOICE_RUNTIME_TTS_API_KEY_FILE` | path | none | |
| `VOICE_RUNTIME_HEALTH_HOST` | IP | — | required; the address the agent server's HTTP endpoint binds (never all interfaces by default) |
| `VOICE_RUNTIME_HEALTH_PORT` | int | — | required; liveness and readiness |
| `VOICE_RUNTIME_MAX_SESSIONS` | int | 8 | per worker; R6 sets the default |
| `VOICE_RUNTIME_MAX_SESSION_SECONDS` | int | 3600 | local hard cap |
| `VOICE_RUNTIME_IDLE_SECONDS` | int | 120 | |
| `VOICE_RUNTIME_PERSON_AWAY_SECONDS` | int | 60 | max 120; sent to the host in `RedeemClaim` |
| `VOICE_RUNTIME_DRAIN_SECONDS` | int | 300 | see §7.4 |
| `VOICE_RUNTIME_LOG_LEVEL` | enum | `INFO` | |
| `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_*` | standard | unset | OTel's own variables; unset means no export |

Turn, endpointing and barge-in values (§5.6) are code constants in v1,
changed by a reviewed commit, not by deployment.

### 6.3 Ports

- The worker binds exactly one port, `VOICE_RUNTIME_HEALTH_PORT`, on
  `VOICE_RUNTIME_HEALTH_HOST`, both from the environment and passed to
  `AgentServer` explicitly.
- Local tooling (`mise run dev`) picks free ports for LiveKit (signal, TCP,
  UDP range), both engines, `FakeHost` and the worker, and prints them.
- **8080 is never used** by anything this repository starts. whisper.cpp's
  default is 8080, so it is always given `--port`; a script test
  (`scripts/dev_ports_test.py`) asserts no dev command line omits it and no
  chosen port is 8080.

## 7. Reliability

### 7.1 Principles

- Every external call has a per-attempt timeout and a total budget. No call
  waits without one.
- Retries only for idempotent calls, only on transient codes (§4.9), and only
  in our adapters. Backoff is exponential with full jitter, capped.
- Every failure has a defined, visible outcome. None is silent.
- The process can be killed at any moment without leaving anything behind:
  there is nothing to leave.

### 7.2 Time limits and retries

| Step | Per attempt | Total budget | Attempts | Backoff (base / cap) | On final failure |
|---|---|---|---|---|---|
| Room join | 10 s | 10 s | 1 | — | leave; no host call |
| `RedeemClaim` | 3 s | 10 s from room connected | while budget lasts, transient only, same `request_id` | 200 ms / 2 s | leave the room; no audio; counted |
| `RenewPass` | 2 s | until 5 s before pass expiry | while budget lasts | 250 ms / 5 s | `voice_unavailable`, `PASS_LOST` |
| `PostUtterance` | 3 s | 10 s | while budget lasts, same `utterance_id` and `seq` | 200 ms / 2 s | `not_delivered`; 3 in a row → `HOST_UNAVAILABLE` |
| `ReportPlayback` | 2 s | 5 s | while budget lasts, same `report_id` and `seq` | 200 ms / 1 s | counted only |
| `EndSession` | 2 s | 5 s | while budget lasts | 200 ms / 1 s | counted; the host ends the session itself |
| Reply stream connect | 3 s | — | — | 250 ms / 5 s between reconnects | 30 s without a live stream → `STREAM_LOST` |
| Reply stream liveness | — | 20 s without an event or ping | reconnect with `Last-Event-ID` | as above | as above; `410` → `STREAM_LOST` at once |
| STT, one turn | the turn's budget | **5 s + 0.25 × audio seconds, capped at 20 s**, including any engine queue wait | 2: one retry on connect error only, within budget | none | `not_caught`; 3 in a row → `voice_unavailable`, `STT_FAILED` |
| TTS, first audio of an item | 2 s | 2 s | 2: one retry on connect error only, within budget | none | `voice_unavailable`, `TTS_FAILED` |
| TTS, gap between chunks | 2 s | — | 1 | — | as above |
| HTTP connect (all) | 2 s | — | — | — | counts as a transient failure |
| Ending (spoken part) | — | 5 s, then the playing item is cut (`SESSION_END`) | — | — | leave anyway |

- `RESOURCE_EXHAUSTED` with `Retry-After` waits that long if it fits the
  budget, else fails at once.
- An engine's `429` or `503` is a failure within the budget, not a reason to
  wait longer; the engine's own queue absorbs bursts.
- LiveKit's STT and TTS connection options are `max_retry=0` with the
  per-attempt timeout above (§5.6).

### 7.3 Crashes

- LiveKit runs each job in its own process, so one session's crash does not
  touch another [S1].
- A crashed job's session ends: the agent participant leaves without
  `EndSession`, and the host ends the session with `WORKER_LOST` (§4.8).
- **LiveKit re-dispatches an agent** that disconnects unexpectedly, after
  about 15 s [S1]. The new job carries the same metadata, so its
  `RedeemClaim` is refused (single use) and it leaves without speaking.
  That is the intended outcome: a session never resumes on a new worker
  without a new claim from the host.
- The server process is restarted by its supervisor; Kubernetes restarts the
  pod on liveness failure.

### 7.4 Drain

On SIGTERM:

1. The server stops accepting dispatches (LiveKit drain) and reports itself
   not ready.
2. Jobs without a pass leave at once (§5.3).
3. Live sessions continue for up to `VOICE_RUNTIME_DRAIN_SECONDS` (300 s), so
   a short conversation finishes undisturbed.
4. Then each remaining session goes to `ENDING(WORKER_DRAINING)`: the item now
   playing may finish within the 5 s cap, `session_restarting` plays,
   `EndSession` is sent and the worker leaves.
5. LiveKit's `drain_timeout` is `DRAIN_SECONDS + 20`, and the pod's
   `terminationGracePeriodSeconds` is `DRAIN_SECONDS + 30`, so the worker, not
   the platform, ends sessions. (LiveKit's own default is one hour [S2],
   which is longer than any rollout should wait.)

Moving a live session to another worker is not in v1 (§14 Q3).

### 7.5 Health, readiness, back-pressure

- **Liveness:** LiveKit's agent server HTTP endpoint `/` on the health port
  (200 when connected to LiveKit, 503 otherwise) [S2].
- **Readiness:** `/readyz` on the same server, added by task R1. Ready when:
  connected to LiveKit; the turn detector and VAD weights loaded; the fixed
  prompts' checksums verified; each engine answered its probe in the last
  30 s (a fixed one-second synthetic WAV for STT, the fixed word "ready" for
  TTS); certificate files readable and unexpired; not draining. Probes carry
  no person's content. If the pinned LiveKit release cannot host an extra
  route, R1 reports it and the lead decides; a second port is not added by
  the implementer.
- **Load reporting:** our own `load_fnc` replaces LiveKit's CPU-based
  default (which shed a dispatch on a busy machine in S0). It returns
  `active_sessions / MAX_SESSIONS`, and **1.0 when not ready**; CPU is
  handled by sizing `MAX_SESSIONS` in R6, not by a noisy signal, so LiveKit stops dispatching to an unhealthy worker rather than
  sending sessions that would fail. `load_threshold = 0.75`.
- **Hard cap:** a dispatch that arrives at `MAX_SESSIONS` is rejected at the
  job request, so LiveKit offers it to another worker.
- **Engine back-pressure:** one STT request in flight per session (turns are
  sequential, §5.3), and LiveKit runs one process per job, so there is no
  per-process semaphore. Fleet-wide pressure is the engine's: its queue and
  its `429`, inside the turn's budget.
- **Reply back-pressure:** at most 64 queued items (§4.7).
- **Memory:** budget about 370–450 MB per job process (VAD and `v1-mini`
  from `livekit-local-inference`; S0 measured 368 MB peak for the detector
  alone); `MAX_SESSIONS` is set so the pod's memory limit holds
  `MAX_SESSIONS + idle processes` with 20 % headroom. R6 sets the default
  per target.

### 7.6 Latency

**What is measured.** `voice_runtime.turn.response_latency` runs, at the
worker, from the timestamp of the last voiced audio frame the worker received
before the end of the turn (the VAD's speech-end) to the moment the first
audio frame of the reply's first item is handed to the published track. It
excludes the person's uplink and the client's playback path, which the worker
cannot see.

**Reference machines for the budget** (§2.3):

- **Production reference:** a B300-class linux/amd64 server, both engines on
  its GPUs, the worker on CPU cores of the same or a neighbouring node, in one
  site with LiveKit.
- **Supported target:** a DGX Spark (GB10, linux/arm64), engines and worker
  on the one machine.

R6 reports each separately. Apple Silicon (development) and CPU-only engines
(CI) are not held to the budget.

| Stage | p50 | p95 | Measured by worker? |
|---|---|---|---|
| End-of-turn detection after speech stops (S0: 0.26 s on synthetic speech) | 0.40 s | 0.70 s | yes |
| STT queue wait at the engine | 0.02 s | 0.20 s | yes (inside STT time) |
| STT for a turn of up to 8 s | 0.25 s | 0.45 s | yes |
| `PostUtterance` round trip | 0.03 s | 0.10 s | yes |
| Host: first `reply.segment` (the host's budget) | 0.30 s | 0.60 s | yes |
| TTS first audio | 0.15 s | 0.25 s | yes |
| Playout start at the worker | 0.05 s | 0.10 s | yes |
| **Worker-measured total** | **1.20 s** | — | |
| Uplink: client → LiveKit → worker | 0.05 s | 0.15 s | no |
| Downlink: worker → LiveKit → client, plus the client's jitter buffer | 0.10 s | 0.30 s | no |
| **Person-perceived total (estimate)** | **1.35 s** | — | |

- p95s are not additive; the paper sum overstates the real p95. The table is
  a budget for each stage, not a prediction of the total.
- **Barge-in reaction** is a separate figure, not in the total: S0 measured
  0.82–0.87 s from the person's speech start to the cut with
  `BARGE_IN_MIN_SPEECH_S = 0.5`. M8 tunes it; R6 reports it.
- **The objective comes from R6, not from this table.** R6 runs **each
  reference machine** at increasing concurrency and publishes, per target,
  **sessions per GPU** at which p95 still meets the objective, plus p50 and
  p95 of the worker metric, a client-side measurement from a scripted
  participant, and memory per job process. Those numbers become the committed objective (or the target
  is renegotiated); until then 1.2 s / 2.0 s at the worker is provisional.
- If the objective is missed, endpointing (the largest term) is tuned first,
  then STT model size.

## 8. Testing

### 8.1 The pyramid

| Layer | What | Fakes | Runs | Budget |
|---|---|---|---|---|
| Unit | domain types; `SessionMachine` (every state × event, every timer); `SpeechQueue`; `PlaybackLedger`; SSE parser; retry policy; codec limits and id checks; config; telemetry allow-lists; redaction | everything | `mise run test`, every change | < 60 s |
| Port suites | each port's conformance suite against its fake **and** its real adapter (real adapters against fake HTTP servers here) | HTTP fakes | `mise run test` | in the above |
| Contract | the worker's host client and stream against `FakeHost` over real HTTP + mTLS on loopback: every `runtime` and `both` case | `FakeHost`, fake speech | `mise run test` | < 2 min |
| Integration | the full worker with a real `livekit-server --dev` (from `mise`), `FakeHost`, fake speech engines, and a scripted test participant publishing synthetic audio; then the same with real whisper.cpp (`base.en`) and Kokoro on CPU | `FakeHost` | `mise run test-all`; CI on every PR from task S6b | < 10 min |
| End to end | one scripted conversation (§8.4) plus the canary across every sink, on CPU engines; functional assertions only, generous timeouts, no latency assertions | `FakeHost` | `mise run e2e`; CI on every PR and release | < 15 min |
| Host-side conformance | `FakeRuntime` against `FakeHost` here (proves the runner); against a real host in the host's CI | — | `mise run conformance` | < 3 min |
| GPU integration | the integration suite against the GPU engines (whisper.cpp CUDA, Kokoro GPU) | `FakeHost` | `mise run test-gpu` on each reference machine (§2.3); manual until self-hosted runners exist | < 15 min |
| Load | concurrent synthetic sessions on each reference machine; sessions per GPU, latency, memory, the session cap | `FakeHost` with a fixed reply delay | `mise run load` (R6), and before each release | — |

### 8.2 Rules

- **Deterministic time.** All timers go through the `Clock` port. Unit and
  contract tests use `FakeClock`, whose `advance()` resolves sleepers in
  deadline order. No unit test sleeps on wall time; `pytest-timeout` fails a
  test that hangs.
- **Property tests (Hypothesis)** for the ledger and speech queue (random
  sequences of receive, start, complete, barge-in, reply.start, late
  segments, prompt expiry, away and end: completion is never reported for a
  cut, dropped or unstarted item; every item ends in exactly one terminal
  state; `seq` strictly rises), the SSE parser (round trip, arbitrary
  chunking), and `nfc-ws-v1` (idempotent; changes only whitespace and form).
- **The state machine is tested exhaustively** (§5.3).
- **Test audio is synthetic,** generated by the reference Kokoro voice from
  fixed sentences, committed with checksums, never a real person's voice.
- **Integration tests skip at run time** when their services are not
  configured, with the reason printed; **in CI,
  `VOICE_RUNTIME_REQUIRE_INTEGRATION=1` turns every such skip into a
  failure**, so a misconfigured runner cannot pass by skipping.
- **Each new test must fail when its feature is removed.** Task plans list
  the mutation to apply for each security- or truth-relevant test (for
  example: report completion on cut-off → `playback.exactly_once` fails).
- **Coverage floors** (branch coverage, generated code excluded), enforced
  in `mise run test` by `scripts/coverage_floors.py`:
  - 100 % for `domain/`, `session/machine.py`, `session/speech_queue.py`,
    `playback/`, `host/sse.py`, `contract/codec.py`,
    `telemetry/allowlist.py`;
  - 90 % for the package overall.

### 8.3 Named guard tests

| Test | Guards | Lands in |
|---|---|---|
| `test_no_llm_or_tool_dependencies` | lockfile and import graph contain no deny-listed package (§9.3) | S1 |
| `test_neutrality` (via `scripts/neutrality_check.py`) | §9.3 | S1 |
| `test_agent_has_no_llm_and_no_tools` | the live `AgentSession` has `llm is None` and no tools | S6a |
| `test_no_cloud_inference` | in a loopback-only network, a full session detects turns; a positive control shows LiveKit's defaults would have tried the network | M4a |
| `test_turn_detector_is_local_v1_mini` / `test_refuses_cloud_env` | §5.6 | M4a |
| `test_session_options_explicit` | every LiveKit option of §5.6 has its stated value on the live session | M4a |
| `test_host_text_reaches_tts_verbatim` | `tts_text_transforms=None`: markdown and emoji arrive at the TTS port unchanged | M4a |
| `test_facts_near_item_end` | interrupts at −10, −1, 0, +10, +15 ms from an item's end report truthful facts | M4a |
| `test_turn_end_cuts_below_minimum` | a turn ending during playout cuts the item with `TURN_END` | M4b |
| `test_livekit_extra_fields_dropped` | no `extra` field of a `livekit.*` record is emitted | R5 |
| `test_no_secret_in_any_rendering` / `test_no_content_in_any_rendering` | `Secret`, `Content` and every type holding one (§9.2) | S3 |
| `test_errors_carry_no_content` | every exception type with canary inputs | S3, extended per task |
| `test_uncaught_exceptions_carry_no_content` | an exception with canary content raised in the main thread, a thread and an asyncio task of a job process prints none of it | R5 |
| `test_core_dumps_disabled` | `RLIMIT_CORE` is 0 in a job process | R5 |
| `test_metric_labels_on_allow_list` | every exported metric attribute key and value | R3 |
| `test_span_attributes_on_allow_list` | every exported span attribute, including LiveKit's | R4 |
| `test_log_fields_on_allow_list` | every emitted log record, including third-party | R5 |
| `test_every_end_path_reports_and_leaves` | §5.3 | C2 |
| `test_transcription_output_disabled` | no text stream, byte stream or transcription is published into the room; only `lk.agent.state` | M4a |
| `test_ignores_everything_but_named_microphone` | §5.6 | M4a |
| `test_settings_secrets_are_files` | §6.1 | S4 |
| `test_runtime_image_has_no_conformance_package` and `…_no_espeak` | §5.2, §9.4 | X2 |

### 8.4 End-to-end scenario

One scripted session with LiveKit dev server, the reference engines on CPU,
`FakeHost` (scripted replies) and a test participant publishing synthetic
speech:

1. The person says "what's on today"; the host's fake replies with two
   segments; both are played; both are reported completed.
2. The host sends a prompt that awaits an answer; the person answers after it
   finishes; `PostUtterance` carries `last_completed_item_id = prompt` and an
   empty `playing_item_id`.
3. The host sends a prompt; the person speaks over it; a
   `ReportPlayback(cut_off{BARGE_IN})` precedes the utterance by `seq`, and
   the utterance's snapshot names the prompt as playing.
4. A late segment of the barged-in reply arrives; it is dropped (`BARGE_IN`).
5. A new `reply.start` arrives during a segment; the segment is cut
   (`SUPERSEDED`).
6. The stream is cut; the worker reconnects with `Last-Event-ID` and plays the
   replayed segment exactly once. A pass renewal happens during the run and
   the stream is reconnected with the new pass without losing an event.
7. The host sends `session.end` with a farewell; the worker speaks it,
   reports it by its `item_id`, sends `EndSession(HOST_ENDED)` and then
   leaves.
8. **Canary:** step 1's sentence contains a canary phrase made of common
   words in a random order plus a random number, so Whisper transcribes it
   reliably. **The test first asserts the canary reached `FakeHost` as
   posted text**; a canary that was never transcribed fails the test rather
   than passing it. Then every sink is searched for the canary and for the
   pass, the claim, the room name and the participant identity: the worker's
   stdout and stderr (all job processes), the OTel export (in-memory exporter
   and a file exporter), LiveKit server's log, whisper.cpp's and Kokoro's
   logs, and the worker's tmpfs. Each value is searched in plain text, lower
   case, JSON-escaped, URL-encoded, base64 (standard and URL) and hex. Any
   hit fails the build.

### 8.5 Fixtures

`mise run fixtures` regenerates `tests/fixtures/audio/` from
`tests/fixtures/audio/sentences.toml` with the pinned Kokoro voice and writes
`SHA256SUMS`. TTS output is not bit-reproducible, so fixtures change only
with that command, and `gen-check` verifies the committed audio against
`SHA256SUMS` rather than regenerating it. Task M8 adds echo-heavy variants
(the worker's own voice mixed into the person's track at set levels and
delays, plus road-noise recordings with a permissive licence) for barge-in
measurement.

## 9. Security

### 9.1 Identity and credentials

| Credential | Held by the worker | Lifetime | Scope |
|---|---|---|---|
| mTLS workload certificate | file, reloaded | platform-rotated (hours) | proves "a voice worker of this fleet"; grants nothing alone |
| LiveKit API key and secret | file | long-lived, rotated by the operator | a key pair **dedicated to this worker fleet**, so it can be revoked without touching the host's. LiveKit keys are not scopable; this is the worker's broadest credential and the reason it never leaves the process. |
| Claim code | memory, until redeemed | ≤ 60 s, single use | one session, room, dispatch, and an agent in that room |
| Previous private key after rotation | memory only | until every live session has rebound | signs `RebindProof`s, nothing else |
| Pass | memory | ≤ 300 s, renewed | one session's calls and stream; bound to the certificate |
| Engine API keys | file | operator-rotated | one engine |

Nothing else. No host database or service credential, no long-lived host
token.

### 9.2 Secrets and content in memory

- `Secret` and `Content` wrap `str`/`bytes` in a `__slots__` class with a
  private attribute. `__repr__`, `__str__` and `__format__` (every format
  spec) return `voice_runtime.Secret(redacted)` /
  `voice_runtime.Content(redacted)`: the type name and nothing else, never a
  length or prefix.
- `__reduce__` and `__getstate__` raise, so neither pickles; `json.dumps`
  without a custom encoder fails; the logging formatter renders them as the
  placeholder; equality on `Secret` uses `hmac.compare_digest`.
- `.reveal()` is called only at the boundary that sends the value (the
  HTTP header, the request body); a test confines `.reveal()` calls to the
  adapter modules.
- Python's container `repr` calls each element's `repr`, so a dataclass
  holding a `Secret` is safe by construction. The guard tests still cover
  every type that holds one, so a future custom `__repr__` cannot bypass it.
- Audio buffers live in memory only. The root filesystem is read-only, and
  the only writable path is a small tmpfs that the worker does not use for
  audio; the e2e canary searches it.

### 9.3 Process hardening and guards

- **Core dumps off:** the main process sets `RLIMIT_CORE` to 0 **before**
  the agent server starts any job process, so every job process inherits it
  (`test_core_dumps_disabled`).
- **Uncaught exceptions:** every process (the server and each job process,
  in the per-process setup LiveKit runs at process start) installs
  `sys.excepthook`, `threading.excepthook`, `sys.unraisablehook` and the
  asyncio loop's exception handler, all rendering through the content-free
  formatter (exception type and frames, no message, no locals).
  `faulthandler` stays on: it prints only frames.
- **Deny-list test** (`test_no_llm_or_tool_dependencies`): fails if
  `uv.lock` contains any of a committed list of LLM clients, agent and tool
  frameworks and LiveKit model plugins (for example `anthropic`,
  `google-genai`, `langchain*`, `llama-index*`, `mcp`, every
  `livekit-plugins-*` including `-openai`, `-silero` and `-turn-detector`),
  unless the package is a **named transitive exception** in the same file.
  The list lives in `tests/guards/deny_packages.toml`; removing an entry or
  adding an exception is a reviewed change.
- **Named transitive exception: `openai`.** `livekit-agents` 1.9.x depends on
  `openai` and `import livekit.agents` imports it, so "no LLM client, even
  transitively" cannot hold. The exception is pinned to the version in
  `uv.lock` and is guarded by four checks:
  1. **our code never imports it:** import-linter forbids `voice_runtime`
     importing `openai`, `livekit.agents.llm`, `livekit.agents.inference.llm`
     and the other `inference` model modules except `TurnDetector` and
     `VAD`, and `function_tool`;
  2. **no LLM and no tools:** `test_agent_has_no_llm_and_no_tools` on the live
     session;
  3. **`llm_node` raises:** our agent overrides it to raise, so a framework
     path that tries to generate fails loudly (§5.6);
  4. **egress allow-list:** the NetworkPolicy (§9.5) and the loopback-only
     test (`test_no_cloud_inference`) prove nothing leaves for a model API.
- **Neutrality check** (`scripts/neutrality_check.py`, part of `lint` from
  S1): fails if any tracked file contains a term from a deny-list of host
  product names. The list is **not in the repository** (it would itself name
  the hosts): CI reads it from the repository variable
  `NEUTRALITY_DENYLIST`; locally from the file named by
  `VOICE_RUNTIME_NEUTRALITY_DENYLIST_FILE`. In CI a missing variable fails
  the check; locally a missing file prints a warning and the check passes,
  so the gate on CI is the guard. The repository owner sets the variable
  before S1 merges.

### 9.4 Supply chain and licences

- **Python lockfile:** `uv.lock` (SHA-256 for every sdist and wheel by
  default [S13]). `uv lock --check` in the gate from S1; installs use
  `uv sync --locked`, and the image build exports with hashes and installs
  with `--require-hashes`. One lockfile; no `requirements.txt` beside it.
- **Tool lockfile:** `mise.lock` (enabled by `[settings] lockfile = true`)
  records the checksum of every tool binary mise fetches, for every platform
  CI and developers use; it is committed in S1 and checked by `mise install
  --locked` in CI.
- **Engines and models:** `versions.lock.toml` pins whisper.cpp by **commit
  SHA** (tag for reference) and source-archive SHA-256; the Kokoro-FastAPI
  image by **digest** (CI, production) and by commit SHA for the native dev
  install, which uses its own `uv.lock`; LiveKit server by version and
  checksum; every model file by SHA-256. `mise run engines` refuses a
  mismatch.
- **Python dev tools** (ruff, mypy, pytest, pip-audit, import-linter,
  pip-licenses, cyclonedx-bom, zizmor) are pinned in the `dev` group of
  `uv.lock`.
- **`mise run audit`** grows by task:
  - **from S1:** `uv lock --check`; the deny-list test;
  - **from X1:** `pip-audit` over the hashed export of the locked runtime
    and conformance dependencies (`--require-hashes --disable-pip`), failing
    on any known vulnerability without an exception in
    `audit-exceptions.toml` (reason, owner, expiry date); the licence
    allow-list (`pip-licenses --allow-only`); model and engine licences from
    `versions.lock.toml`; `gitleaks` over the tree and history.
- **Licence policy** (decided):
  - **Allowed for what we ship** (our images and our lockfile): MIT,
    BSD-2-Clause, BSD-3-Clause, Apache-2.0, ISC, PSF-2.0, MPL-2.0, Unlicense,
    0BSD, Zlib.
  - **Named exception: the `livekit-local-inference` wheel** (0.3.2), which
    declares `Apache-2.0 AND LicenseRef-LiveKit-Model`. It is binary only and
    holds both the `v1-mini` turn-detector weights and the session's VAD
    weights, which carry no separate notice. It is a mandatory dependency of
    `livekit-agents` 1.9.x, so it is unavoidable with LiveKit Agents. Its
    `MODEL_LICENSE` (the LiveKit Model License Agreement, SHA-256
    `dfd8e206e8d2f207c6e4ca174600610287afc649005127dabe68be74ccf60348`)
    permits use, reproduction and distribution only together with LiveKit
    Agents and with the notice, and forbids using the model or its outputs to
    develop other models. We use it only inside LiveKit Agents, train
    nothing, and ship both licence files in the image under `/licenses/`.
    The weights are pinned by the wheel's hash in `uv.lock`; X1's audit
    names the package and checks the `MODEL_LICENSE` hash, so a changed
    licence fails the gate.
  - **espeak-ng (GPL-3.0) is outside our runtime image.** Kokoro's
    phonemiser uses it. We run Kokoro-FastAPI as a separate, unmodified,
    digest-pinned third-party image (or, for local development, installed
    from upstream on the developer's machine), and talk to it over HTTP only.
    We never link it and never put it in our runtime or conformance images.
    **If we build a Kokoro engine image ourselves** for an architecture
    upstream does not serve (§2.2), publishing it redistributes espeak-ng:
    that image is then built reproducibly from the pinned upstream commit,
    unmodified, published separately (`voice-runtime-engine-kokoro`), and
    complies with GPL-3.0 for espeak-ng (its licence text and the
    corresponding source, at the exact version, published beside the
    image). The licence
    scan's scope is therefore our images and our lockfile, and engine images
    are excluded from it explicitly, with that reason recorded in the audit
    configuration; `test_runtime_image_has_no_espeak` checks our image.
    Audio the engine produces (fixed prompts, fixtures) is engine output, not
    a copy of espeak-ng, and is committed under this repository's licence.
- **Updates:** Renovate opens pull requests with a minimum release age of 14
  days; every update is reviewed and passes the full gate including e2e.
  Nothing updates automatically.
- **GitHub Actions** are pinned by commit SHA; workflow permissions default
  to `contents: read`; `zizmor` lints workflows in `mise run lint`.
- **SBOM:** CycloneDX from `uv.lock` (`cyclonedx-py`), and an image SBOM from
  `syft`, both attached to each release and attested to the image.
- **Provenance and signing:** release images are built in GitHub Actions
  from a tag, with SLSA build provenance (`actions/attest-build-provenance`)
  and keyless `cosign` signatures. Hosts verify signature and provenance
  before deploying a digest.

### 9.5 Container image

- **Multi-stage.** Builder: the pinned Python slim image (by digest) with uv;
  installs locked dependencies into a venv with `--require-hashes`, copies
  the source and compiles bytecode. The VAD and turn-detector weights come
  inside the `livekit-local-inference` wheel, verified by its hash; nothing is
  downloaded. Runtime: the same Python slim base by digest, with the venv and
  `/licenses` copied in, and `pip`, `setuptools` and the package manager
  caches removed.
- **Multi-arch:** built natively for linux/amd64 and linux/arm64 and
  published as one image index; every per-architecture manifest and the
  index are signed and attested.
- **No network at run time for models:** nothing to fetch, and
  `HF_HUB_OFFLINE=1` as a second line of defence.
- **Runs as** a fixed non-root UID/GID (10001), no capabilities.
- **Reference Kubernetes settings** (`deploy/k8s/`): `runAsNonRoot`,
  `readOnlyRootFilesystem`, `allowPrivilegeEscalation: false`, drop `ALL`
  capabilities, `seccompProfile: RuntimeDefault`, a 64 MiB tmpfs at `/tmp`,
  liveness and readiness probes, and a NetworkPolicy whose egress allows only
  LiveKit, the host service and stream origins, the engines, the OTLP
  collector and DNS.
- **Gates:** `hadolint` on the Containerfiles; `trivy image` fails the build
  on fixable HIGH or CRITICAL findings; the image labels carry
  `org.opencontainers.image.*` plus
  `org.laenenai.voice-host.contracts = "voice-host-v1@sha256:…"` (every
  contract digest the image speaks).

### 9.6 The conformance image

Separate from the runtime image, never deployed beside a production host.
It carries `FakeHost`, `FakeRuntime`, the fake engines, the case runner and
`tests.json`, and is labelled with the contract digests it tests.

### 9.7 Engines and LiveKit (reference deployment)

- whisper.cpp: `--port` from the environment, `--host` bound to the pod or
  loopback, `--inference-path /v1/audio/transcriptions`; no `-pr`, no `-pp`,
  no `--convert`; reachable only from worker pods.
- Kokoro-FastAPI: `API_LOG_LEVEL=WARNING`, `ENABLE_VOICE_TAGS=false`,
  `API_KEYS` from a file, read-only root with tmpfs; reachable only from
  worker pods.
- LiveKit server: recording and egress off; log level `info` or higher;
  every option that puts room names or participant identities into logs or
  metric labels off at the pinned version, proven by the canary (§8.4);
  webhooks point only at the host; TURN on 443/TLS for restrictive networks.
- These files are references that the e2e test runs. `deploy/README.md`
  tells operators that changing them voids the canary's proof.

### 9.8 Untrusted input

Dispatch metadata, host responses, stream events and engine responses are all
untrusted. Each is parsed with size limits before decoding (§4.6, §4.7,
§4.10; engine responses at most 64 KiB for STT JSON and a stream of PCM for
TTS), validated against its proto or a strict pydantic model, and rejected
on any violation with a counted, content-free reason.

## 10. Observability

### 10.1 Rules

- **OpenTelemetry** for metrics and traces, exported by OTLP to the
  collector in `OTEL_EXPORTER_OTLP_ENDPOINT`. No export when unset.
- **A fixed allow-list** (`telemetry/allowlist.py`) of metric names, attribute
  keys and, for every key, its closed set of values. Anything else is
  dropped before export and counted in
  `voice_runtime.telemetry.dropped_attributes`.
- **Never** in a label, attribute or log field: room names, participant
  identities, host session ids, utterance or item ids, claim codes, passes,
  URLs with paths or queries, text, audio, or lengths of text or audio.
- **Correlation** uses the W3C trace context: the host may pass
  `traceparent` in the dispatch metadata; the session's root span joins that
  trace, and every host call propagates it. A random **local session id**,
  generated per job and never sent to the host, correlates the worker's own
  logs; the trace id is the only join to the host's data, and the host owns
  that join.

### 10.2 Metrics

| Name | Instrument | Attributes |
|---|---|---|
| `voice_runtime.sessions.active` | up-down counter | — |
| `voice_runtime.sessions.ended` | counter | `reason` |
| `voice_runtime.dispatch.rejected` | counter | `reason` ∈ {capacity, not_ready, bad_metadata, contract} |
| `voice_runtime.claim.redeem` | counter | `outcome` ∈ {ok, refused, timeout, error} |
| `voice_runtime.turn.response_latency` | histogram (s) | — |
| `voice_runtime.reply.first_audio_latency` | histogram (s) | — |
| `voice_runtime.stt.duration` | histogram (s) | `outcome` |
| `voice_runtime.tts.first_audio` | histogram (s) | `outcome` |
| `voice_runtime.host.calls` | counter | `call`, `code` |
| `voice_runtime.host.call.duration` | histogram (s) | `call` |
| `voice_runtime.stream.reconnects` | counter | `cause` ∈ {idle, error, closed, renewal} |
| `voice_runtime.utterances` | counter | `outcome` ∈ {posted, empty, stt_failed, not_delivered} |
| `voice_runtime.playback.stops` | counter | `kind` ∈ {cut_off, dropped}, `cause` (includes `turn_end`) |
| `voice_runtime.barge_in.speech_duration` | histogram (s), boundaries 0.5, 0.75, 1, 1.5, 2, 3, 5 | — (barge-ins with under 1 s of speech are the buckets below 1, the false-cut signal) |
| `voice_runtime.prompts.fixed` | counter | `prompt` |
| `voice_runtime.events.unknown` | counter | — |
| `voice_runtime.turn_detector.failures` | counter | — (local end-of-turn predictions that failed and became "end of turn after `min_delay`") |
| `voice_runtime.engine.ready` | gauge | `engine` ∈ {stt, tts} |
| `voice_runtime.telemetry.dropped_attributes` | counter | — |

Exemplars are off. Resource attributes are limited to `service.name`,
`service.version`, `deployment.environment` and `voice_runtime.contract`.

### 10.3 Traces

- Spans: `voice.session` (root), `voice.turn`, `host.<call>`,
  `host.reply_stream`, `stt.transcribe`, `tts.synthesize`.
- Attributes: the metric allow-list's keys plus `state`, `attempt` and
  `voice_runtime.local_session_id`. Exception events carry the exception
  type only (`exception.type`); `exception.message` and
  `exception.stacktrace` are dropped.
- **`AllowListSpanProcessor`** wraps the exporter's processor, so every
  span from any library, `livekit-agents` included, is filtered before
  export. LiveKit's `lk.pii.*`, room name, participant identity and GenAI
  content attributes are therefore never exported, even though the library
  sets them.

### 10.4 Logs

- JSON lines on stdout, one object per record. Fields are an allow-list:
  `ts`, `level`, `event`, `logger`, `local_session_id`, `state`, `reason`,
  `outcome`, `call`, `code`, `engine`, `attempt`, `duration_ms`,
  `error_type`, `trace_id`, `span_id`.
- **The message is an event name, a constant** (`"session.ended"`), never a
  formatted string. ruff's logging-format rules (`G`) forbid f-strings and
  `%` interpolation in log calls.
- **Third-party log records** (livekit, httpx, connectrpc, aiohttp, uvicorn)
  are capped at WARNING, **every `extra` field of `livekit.*` records is
  dropped** (LiveKit puts content there, for example `lk.pii.user_input`),
  and records are rendered without their message: only logger
  name, level and exception type, unless the record's *unformatted* template
  is on a reviewed allow-list of templates known to carry no content.
- **Tracebacks** are rendered as frames (file, line, function) without the
  exception message or locals, in logs and in the process hooks (§9.3).
- `test_log_fields_on_allow_list` and the canary (§8.4) prove it.

## 11. Tooling

### 11.1 Toolchain

- **Python 3.13** (`requires-python = "==3.13.*"`; it is a service, not a
  library). **uv** for environments and the lock. Both pinned in
  `mise.toml`, the single source of tool versions, with checksums in
  `mise.lock`; CI installs mise and runs the same tasks.
- **ruff** for formatting and linting (rule set in `CONVENTIONS.md`),
  **mypy `--strict`** over `src/`, `conformance/src/` and `tests/`,
  **pytest** with `pytest-asyncio`, `hypothesis`, `pytest-timeout`,
  `pytest-cov`; **import-linter** for the dependency rules; **buf** for proto
  lint, breaking checks and generation with `protoc-gen-py` and
  `protoc-gen-connectrpc`, pinned exactly with `connectrpc` because it is
  pre-1.0 and the runtime and generator must move together.

### 11.2 mise tasks

| Task | Does | Lands in |
|---|---|---|
| `fmt` | format and auto-fix (ruff) | S1 |
| `fmt-check` | fail if formatting would change anything | S1 |
| `lint` | ruff, import-linter, neutrality check; buf lint and breaking from S2; hadolint from X2; zizmor from S1 | S1 |
| `typecheck` | mypy `--strict` | S1 |
| `test` | unit, port suites and contract tests: no network, no LiveKit, no engines | S1 |
| `audit` | lock check and deny-list from S1; pip-audit, licences, gitleaks from X1 | S1 |
| `generate` | buf generate, `CONTRACT_DIGEST`, `tests.json` | S2 |
| `gen-check` | fail when generated code, `CONTRACT_DIGEST` or `tests.json` are stale, or committed prompt and fixture audio fail their checksums | S2 |
| `check` | the merge gate | S1 |
| `test-all` | `test` plus integration against LiveKit dev server, then the engines | S6b |
| `conformance` | run `voice-host-v1` cases: runtime side against FakeHost; host side against a target URL | C7 |
| `engines` | fetch or build the pinned engines and models into a cache outside the repo, verifying checksums | M1 |
| `prompts` | render the fixed prompts with the reference voice and update checksums | M5 |
| `fixtures` | render the synthetic test audio and update checksums | M6 |
| `dev` | start LiveKit dev server, the engines, FakeHost and the worker on free ports; print them | M7 |
| `e2e` | the end-to-end scenario and the canary | X3 |
| `test-gpu` | the integration suite against the GPU engines, on a reference machine (§2.3) | G1 |
| `load` | the R6 load test on a reference machine; writes the per-target report | R6 |
| `image` | build the runtime and conformance images, lint and scan them, write image SBOMs | X2 |
| `sbom` | CycloneDX SBOM from `uv.lock` | X2 |

**`check` lists only tasks that exist, and passes from S1.** In S1 it is
`fmt-check lint typecheck test audit`; S2 adds `gen-check`. A task joins
`check` in the same commit that implements it, and never as a placeholder.
In this design commit, every task fails loudly with "not implemented"; S1
replaces those it implements.

`test-all` and `e2e` need LiveKit and the engines; CI runs them as separate
required jobs.

### 11.3 Local development

`mise run dev`:

1. checks `mise run engines` has run (or tells you to run it);
2. picks free ports for LiveKit (signal, RTC TCP, a UDP range), whisper.cpp,
   Kokoro, FakeHost and the worker's health port; never 8080;
3. starts `livekit-server --dev` with the reference config, the engines,
   FakeHost and the worker in reload mode, supervised, all stopped together
   on Ctrl-C;
4. prints the ports and a FakeHost URL that starts a session and returns a
   client token, so a browser can join at `http://localhost`.

A real host replaces FakeHost by pointing the worker's host settings at
itself. No containers are needed locally. Apple Silicon with 16 GB or more is
the reference machine; whisper.cpp uses Metal there.

### 11.4 CI (GitHub Actions)

- **Matrix:** every job runs on linux/amd64 and on linux/arm64 (native arm64
  runners). Neither has a GPU; GPU suites run on the reference machines
  (§2.3, §14 Q6).
- `check` job, from S1: `mise install --locked`, then `mise run check`, on
  every pull request and push to `main`.
- `integration` job, from S6b: `livekit-server` from mise, fake speech
  engines, then `mise run test-all` with `VOICE_RUNTIME_REQUIRE_INTEGRATION=1`.
  From M1 it also runs `mise run engines` (cached by the hash of
  `versions.lock.toml`) and the real-engine integration tests.
- `e2e` job, from X3: `mise run e2e` on CPU engines; functional assertions
  with generous timeouts; latency is measured by R6, not asserted here.
- `image` job, from X2: `mise run image` with scan, per architecture, then
  the multi-arch index; on tags, the release workflow (§12).
- `gpu` workflow, from G1: `workflow_dispatch` only, targeting a
  self-hosted runner label per reference machine (`b300`, `dgx-spark`); it
  stays manual until those runners exist.
- All jobs required by branch protection on `main`; pull requests need one
  approving review; signed commits are required on `main`.

## 12. Release, versioning and pinning

- **Runtime versions:** SemVer, tags `vX.Y.Z` on `main`. A minor release may
  add support for a new contract digest; a major release drops a contract
  version.
- **Contract versions:** by name (`voice-host-v1`) and content digest
  (§4.2). The release notes and the image label list every digest the
  release speaks.
- **Artifacts per release:**
  - `ghcr.io/laenenai/voice-runtime:<version>`, a multi-arch index
    (linux/amd64, linux/arm64), and its digest;
  - `ghcr.io/laenenai/voice-runtime-conformance:<version>`, multi-arch, and
    its digest;
  - `ghcr.io/laenenai/voice-runtime-engine-kokoro:<version>` only if we build
    a Kokoro image ourselves (§9.4), with its GPL-3.0 source bundle;
  - CycloneDX SBOMs, SLSA provenance and cosign signatures for every image,
    per architecture and for the index;
  - the R6 report per reference machine (sessions per GPU, p95) and the
    GPU-suite runs the release relies on;
  - a `CHANGELOG.md` entry, including any contract change.
  No wheel, sdist or PyPI package: the image is the product, and an
  unsigned side artifact would be the weakest link (§14 Q4).
- **The release gate** runs `check`, `test-all`, `e2e`, image build, scan,
  SBOM and signing from the tag; nothing is published from a laptop.
- **How a host pins, in four steps:**
  1. Record the contract digest (`CONTRACT_DIGEST`) in its own decision
     record.
  2. Run the conformance image's `host` cases at that digest in its CI.
  3. Deploy a runtime image **by digest** whose
     `org.laenenai.voice-host.contracts` label includes an accepted v1
     digest; within v1, any accepted digest interoperates.
  4. Verify the image's signature and provenance before deploying.
- **Moving a pin** is an explicit change agreed by both leads, with a
  passing conformance run, never a floating tag.

## 13. Build plan

Each task is sized for one implementer and ends in one commit. Task plans
(written by the lead from this section) carry exact tests and mutations.
**40 tasks** in six phases; S0 is done, 39 remain. "∥" marks tasks that can run in parallel.

### Phase 0: de-risk, then a walking skeleton

| Id | Task | Depends on |
|---|---|---|
| S0 | **Done** (branch `spike/s0`, `spikes/s0/REPORT.md`). Spike: (1) turn hook with `llm=None`: yes; (2) local audio-only `v1-mini`, offline: yes, with explicit selection and the `livekit-local-inference` licence; (3) truthful playout: from the sink's `playback_finished`, not `SpeechHandle`; (4) nothing published: yes with the full settings of §5.6. Its nine design consequences are applied in draft 2.2. | — |
| S1 | Scaffold: `pyproject.toml` (uv workspace: root and `conformance/`), `uv.lock` with `livekit-agents` 1.9.1 and `livekit-local-inference` 0.3.2; `mise.lock` working with `mise install --locked` on macOS arm64, linux/amd64 and linux/arm64 (fixing S0's "failed to resolve uv for linux-arm64: lock-time provenance verification failed"); `livekit-server` from source commit `8a74bad9…` with per-platform checksums; ruff, mypy strict, pytest config; tasks `fmt`, `fmt-check`, `lint` (ruff, import-linter, zizmor, neutrality), `typecheck`, `test`, `audit` (lock check, deny-list), `check`; CI `check` job; `SECURITY.md`; `README.md`. `check` passes. | — |
| S2 | Contract draft: protos, README with definitions and rules and the digest test vector, buf lint, `scripts/contract_digest.py`; `generate`, `gen-check`; `CONTRACT_DIGEST` | S1 |
| S3 | `domain/`: `Content`, `Secret`, `Clock`/`FakeClock`, enums, ids, errors; redaction guard tests | S1 |
| S4 | `config/` and the JSON log formatter with allow-list | S3 |
| S5 | `FakeHost` minimal (redeem, post, stream with `reply.start`/`reply.segment`) and `FakeSpeechEngines` | S2, S3 |
| S6a | Skeleton worker: `AgentServer` with `agent_name`, job validation, join, redeem, `AgentSession` with fake STT/TTS adapters, post every turn, speak every segment; unit-tested with fakes | S0, S4, S5 |
| S6b | Integration test with `livekit-server --dev` and a scripted participant; `test-all`; CI `integration` job | S6a |

Order: S0 ∥ S1; then S2 ∥ S3; then S4 ∥ S5; then S6a, S6b.

### Phase 1: the session core

| Id | Task | Depends on |
|---|---|---|
| C1 | `PlaybackLedger` with `seq`, snapshots and events; property tests | S3 |
| C2 | `SessionMachine` (pure), every state and timer of §5.3, the exhaustive table | S3, C1 |
| C3 | `SpeechQueue` (pure): current reply, prompt lane, expiry, supersede, barge-in drops | C1 |
| C4 | Host Connect client: mTLS, certificate reload and rebinding renewal, pass, retries and budgets per §7.2, error mapping per §4.9 | S2, S4 |
| C5 | SSE parser and `ReplyStream`: ids, full replay, `410`, liveness, make-before-break reconnect after renewal, limits | S2, S3 |
| C6 | `FakeHost` complete: renewal, reports, end, replay, pass expiry closing the stream, certificate binding, scripted failures, refusal opacity | S5 |
| C7 | Conformance cases: `tests.yaml`, generator to `tests.json`, case runner; every `runtime` and `both` case green against `FakeHost` | C4, C5, C6 |
| C8 | `SessionRunner`: drives machine and queue against the ports; replaces S6a's direct wiring | C2, C3, C4, C5 |

Order: C1 ∥ C4 ∥ C5 ∥ C6; C2 ∥ C3 after C1; C7 after C4–C6; C8 after C2–C5.

### Phase 2: real speech and media behaviour

| Id | Task | Depends on |
|---|---|---|
| M1 | `versions.lock.toml`, `mise run engines`: whisper.cpp built from its commit for macOS (Metal), linux/amd64 + CUDA and linux/arm64 + CUDA with both compute capabilities; Kokoro images by digest per architecture, verified on both reference machines (else our own reproducible build, §9.4), native by commit; models by checksum; reference engine configs | S1 |
| M2 | OpenAI-compatible STT adapter (`verbose_json`, fixed filename, scaled budget, LiveKit `max_retry=0`) + port suite | S3, M1 |
| M3 | OpenAI-compatible TTS adapter (streamed PCM, first-audio budget) + port suite | S3, M1 |
| M4a | LiveKit media adapter with the exact settings of §5.6: explicit `v1-mini` and `mode="vad"`, refused environment, model assertion, failure counter; one item at a time, facts from `playback_finished`; room filter with the catch-all test and its defaults positive control; loopback-only test | C8, M2, M3 |
| M4b | Interruption and presence: barge-in with the tunable minimum, `TURN_END` cuts below the minimum, items always interruptible, `PERSON_AWAY`, `MEDIA_RECONNECTING`, room deleted; ending with the 5 s cap | M4a |
| M5 | Fixed prompts: `mise run prompts`, catalogue, checksum verification in `gen-check` and at start-up | M3 |
| M6 | `mise run fixtures` and the synthetic audio set | M3 |
| M7 | `mise run dev` with free ports and the 8080 guard | M1, S5, S6b |
| M8 | Barge-in and margin measurement on echo-heavy and car-network profiles: false-cut rate against `BARGE_IN_MIN_SPEECH_S`; for each candidate confirmation margin, the missed-overlap and false-overlap rates; the recommended margin (missed overlaps about 0 at p99) and its false-overlap rate published in the contract README; constant updates | M4b, M6 |

Order: M1; then M2 ∥ M3; then M5 ∥ M6 ∥ M7; M4a after M2, M3, C8; M4b; M8.

### Phase 3: reliability and observability

| Id | Task | Depends on |
|---|---|---|
| R1 | Readiness, our own `load_fnc` (sessions, not CPU), `AgentServer` host and port from configuration, session cap, engine probes | M4a |
| R2 | Drain per §7.4, including drain before a pass is held | M4b, M5 |
| R3 | Metrics with the allow-list and its guard test | C8 |
| R4 | Tracing: provider, `AllowListSpanProcessor`, `traceparent` join; LiveKit span filtering test | C8 |
| R5 | Process hardening: third-party log capping, `livekit.*` `extra` fields dropped, template allow-list, exception hooks, `RLIMIT_CORE` | S4, S6a |
| R6 | `mise run load` on **each** reference machine (B300, DGX Spark): sessions per GPU at the p95 objective, p50/p95, client-side latency, barge-in reaction, memory per job process; the `MAX_SESSIONS` default per target; the published report | R1, M4b, G1 |
| G1 | GPU suite: `mise run test-gpu`, the `gpu` workflow (manual dispatch, self-hosted runner labels), and the first run on both reference machines | M1, M4a |

Order: R1 ∥ R3 ∥ R4 ∥ R5 ∥ G1; R2 after R1; R6 last.

### Phase 4: security, supply chain, end to end

| Id | Task | Depends on |
|---|---|---|
| X1 | `audit` completed: pip-audit, licence policy with the named `livekit-local-inference` exception and its `MODEL_LICENSE` hash, the `openai` transitive exception, the engine-image exclusion, model licences, gitleaks | S1, M1 |
| X2 | Containerfiles, hardening, `/licenses`, multi-arch (linux/amd64, linux/arm64) builds and index, `mise run image`, trivy, SBOMs; image tests (no conformance package, no espeak) | M4b |
| X3 | E2E scenario and canary across every sink (§8.4); reference LiveKit config; CI `e2e` job | M4b, M5, M6, R4, R5 |
| X4 | `FakeRuntime` as a LiveKit agent and the host-side runner; conformance image; `VoiceHostTestService` | C7, X2 |
| X5 | CI `image` job; Renovate config; branch protection documented | X2, X3 |

Order: X1 ∥ X2 ∥ X3; X4 after X2; X5 last.

### Phase 5: release and the first pin

| Id | Task | Depends on |
|---|---|---|
| L1 | Release workflow: tag → gate → images, provenance, signatures, release notes | X5 |
| L2 | Contract acceptance: both leads review `voice-host-v1`; record the digest in `ACCEPTED.toml`; enable `buf breaking` against it | C7, X4, M8 |
| L3 | `v0.1.0`; the first host runs host-side conformance and pins digest and image | L1, L2 |

Count: 8 (phase 0, S0 done) + 8 (phase 1) + 9 (phase 2) + 7 (phase 3, with G1)
+ 5 (phase 4) + 3 (phase 5) = 40 rows, of which S0 is done: 39 tasks to build.

### Left to the builder (within the rules above)

- Endpointing and VAD values, tuned on synthetic audio and consented
  internal recordings that are never committed.
- The reference Kokoro voice and speaking rate.
- Exact prompt wording.
- Internal names below module level.
- Re-checking every pin in §2.1 when M1 lands.

## 14. Open questions for the owner

1. **Licence.** *Decided by the owner: MIT.*
2. **Hosted speech providers.** *Decided by the owner: the deployment is
   fully self-hosted, a promise the product makes.* v1 supports only
   self-hosted engines, ships no hosted-provider adapter and documents no
   provider as a production option. The engine port stays generic (§5.8):
   one engine per direction per deployment, chosen by configuration, never
   switched silently, and any other engine must pass the same port suite.
3. **Sessions across worker restarts.** *Stands as recommended: no migration
   in v1.* On deploy, sessions get 5 minutes to finish, then a spoken notice
   and a clean end; the host starts a new session.
4. **Distribution.** *Stands as recommended: signed images on GHCR, no
   PyPI.* The wheel is dropped rather than signed and attested separately:
   it is a service, the image is what runs, and every published artifact
   must be signed and attested.
5. **STT engine on NVIDIA.** *Stands as recommended: whisper.cpp in v1*
   (§2.2), with faster-whisper reconsidered only if R6 misses the latency
   objective.
6. **GPU runners (open infrastructure item).** GitHub-hosted runners have no
   GPU, so the GPU suites and R6 run on the reference machines. *Recommend:*
   one self-hosted runner per target (a B300 server and a DGX Spark),
   ephemeral (one job per runner instance), on an isolated network, used
   only by the manually dispatched `gpu` workflow and never by pull requests
   from forks. Until they exist, a maintainer runs `mise run test-gpu` and
   `mise run load` by hand and attaches the output to the release.

## 15. Sources

Checked on 2026-12-19.

- [S1] LiveKit, *Agent server lifecycle*: <https://docs.livekit.io/agents/server/lifecycle/>
  (process per job, drain on deploy, re-dispatch after about 15 s).
- [S2] LiveKit, *Agent server options* and *Agent dispatch*:
  <https://docs.livekit.io/agents/server/options/>,
  <https://docs.livekit.io/agents/server/agent-dispatch/> (`agent_name` for
  explicit dispatch, metadata up to 512 KiB, `drain_timeout` default one
  hour, `load_fnc`, `load_threshold` 0.7, health endpoint `/`).
- [S3] LiveKit, *Turn detector*: <https://docs.livekit.io/agents/build/turns/turn-detector/>
  (`v1` on cloud inference vs local `v1-mini` on CPU, `local_fallback`,
  audio-only signals, memory per loaded copy, endpointing defaults).
- [S4] LiveKit, *Pipeline nodes and hooks*: <https://docs.livekit.io/agents/logic/nodes/>
  (`on_user_turn_completed`, `StopResponse`).
- [S5] LiveKit, *Webhooks*: <https://docs.livekit.io/guides/webhooks>;
  Python `WebhookReceiver`: <https://docs.livekit.io/reference/python/livekit/api/webhook.html>.
- [S6] Hookdeck, *Guide to LiveKit webhooks*:
  <https://hookdeck.com/webhooks/platforms/guide-to-livekit-webhooks-features-and-best-practices>
  (JWT plus body `sha256` check on the raw body).
- [S7] *faster-whisper vs whisper.cpp vs WhisperX (2026)*:
  <https://dev.to/jovan_chan_9500711396d4e6/faster-whisper-vs-whispercpp-vs-whisperx-2026-o29>.
- [S8] *faster-whisper vs whisper.cpp vs OpenAI Whisper (2026)*:
  <https://codersera.com/blog/faster-whisper-vs-whisper-cpp-speech-to-text-2026/>.
- [S9] Kokoro-FastAPI: <https://github.com/remsky/Kokoro-FastAPI> (OpenAI
  `/v1/audio/speech`, streaming, port 8880; `api/src/main.py` log level,
  `api/src/services/text_processing/text_processor.py` chunk logging,
  `api/src/core/config.py` `enable_voice_tags`, `api/src/core/auth.py`).
- [S10] LiveKit, *Kokoro TTS*: <https://docs.livekit.io/agents/models/tts/kokoro>.
- [S11] LiveKit, *Turn handling options*: <https://docs.livekit.io/reference/agents/turn-handling-options/>
  (interruption minimum duration, `resume_false_interruption`).
- [S12] `livekit/agents` at `livekit-agents@1.9.6`:
  `livekit-agents/livekit/agents/telemetry/trace_types.py` and `pii.py`
  (content-bearing `lk.pii.*` span attributes); `MODEL_LICENSE` (the LiveKit
  Model License); the source tree (location of the turn detectors).
- [S13] uv, *Exporting a lockfile* and *Locking*:
  <https://docs.astral.sh/uv/concepts/projects/export/> (hashes by default).
- [S14] RFC 8705, *OAuth 2.0 Mutual-TLS Client Authentication and
  Certificate-Bound Access Tokens*: <https://www.rfc-editor.org/rfc/rfc8705>
  (`cnf` / `x5t#S256`).
- [S15] Task S0 spike report, `spikes/s0/REPORT.md` on branch `spike/s0`
  (2026-12-19): turn hook with `llm=None`, `livekit-local-inference`
  contents and licence, playout truth from `playback_finished`, the room I/O
  settings, the cloud-resolution trap.
- Kokoro-FastAPI README, "Prebuilt multiplatform images" (CUDA images for
  linux/amd64 and linux/arm64): <https://github.com/remsky/Kokoro-FastAPI>.
- PyPI, `livekit-local-inference` 0.3.2 files (manylinux aarch64 and x86_64
  wheels): <https://pypi.org/project/livekit-local-inference/0.3.2/#files>.
- whisper.cpp server source at the pinned tag:
  <https://github.com/ggml-org/whisper.cpp/blob/master/examples/server/server.cpp>
  (port 8080 default, `--inference-path`, `-pr`, `--convert`,
  `Received request`).

## Appendix A. Review findings and changes (draft 1 → draft 2)

Independent review:

| # | Finding | Change |
|---|---|---|
| 1 | Pin by content hash | §4.2: `CONTRACT_DIGEST` over the directory's files; `ACCEPTED.toml` and the image label carry digests. Draft 1's constant lived outside the directory, so it was not self-referential, but squash merges and rebases rewrite commits; a content digest survives them. |
| 2 | Stream outlives its pass | §4.7, §4.8: host closes the stream at pass expiry or revocation; make-before-break reconnect after renewal; `stream.closed_on_revoke`, `stream.reconnect_after_renewal`. |
| 3 | Certificate-bound pass | §4.3 (RFC 8705); rebinding only on `RenewPass`, for the same workload identity, after rotation; `pass.cert_bound`, `pass.rebind_on_rotation`, `stream.requires_cert`. |
| 4 | Agent identity at redemption | §4.4: `agent_identity`, checked through the room API at redemption and renewal; `claim.agent_not_in_room`, `pass.renew_agent_gone`. |
| 5 | Track the current reply; prompts | §4.7 event table and barge-in rule; §5.4 `SpeechQueue`; three cases. |
| 6 | Replay semantics | §4.7: decimal `uint64` ids; full replay or `410`; first connection gets everything. |
| 7 | Relative TTLs | §4.4: `pass_ttl_seconds`, `session_ttl_seconds`, `ttl_ms`, from receipt; absolute times informational. |
| 8 | Playback facts | §4.5: `PlaybackSnapshot` (on `PostUtterance`) and `PlaybackEvent` (on `ReportPlayback`), one meaning each; `playing_item_id`, `playing_played_ms`, `last_completed_at`; timing caveats and the host's margin. |
| 9 | Farewell id; 5 s cap | §4.7 `session.end.farewell.item_id`; §5.3 `ENDING` cuts at 5 s with `SESSION_END`. |
| 10 | STT concurrency and budget | §7.5: no per-process semaphore; §7.2: 5 s + 0.25 × audio s, cap 20 s. |
| 11 | LiveKit retries | §5.6, §7.2: `APIConnectOptions(max_retry=0, timeout=…)`; our adapter is the one retry owner; `attempt_count_matches_policy`. I set LiveKit's retries to zero rather than matching them, so there is one policy, not two layered ones. |
| 12 | State machine gaps | §5.3: `MEDIA_RECONNECTING`, room deleted, stream failure in `AWAITING_PERSON`, drain before a pass, redeem timeout from room connected. |
| 13 | Latency | §7.6: measurement points, network and jitter rows, reference hardware, objective from R6. |
| 14 | Tool and engine pinning | §9.4: `mise.lock`; whisper.cpp by commit SHA; Kokoro by digest. |
| 15 | Licences | §9.4: LiveKit Model License as a named exception; espeak-ng outside our distribution, engine images excluded from the scan scope with the reason. |
| 16 | Crash-path leaks | §9.3: exception hooks in every process, `RLIMIT_CORE` before job processes; §2.2, §9.7: `--convert` off. |
| 17 | Ignore all but the named microphone | §5.6 and `test_ignores_everything_but_named_microphone`. |
| 18 | Gate passes from S1 | §11.2: `check` lists only existing tasks; S1 adds lock check, deny-list and neutrality. |
| 19 | CI integration in S6; e2e on CPU | §11.4, §8.1, §8.4 (pre-assertion kept). |
| 20 | Spike S0 | §13 S0. |
| 21 | Plan order and count | C7 after C4–C6; S6 and M4 split; `gen-check` verifies audio by checksum; 38 tasks. |
| — | Neutral definitions | Front matter and §4.1: "pass" and "service-caller listener" defined in the contract README. |

Host review (round one):

| # | Change |
|---|---|
| B1, B2 | merged with finding 8; `seq` across `PostUtterance` and `ReportPlayback` (§4.4). |
| B3 | §4.4: same `session_id`, fresh pass, earlier pass revoked; keyed hash of `request_id` only; passes never at rest. |
| S4 | §4.4: room live = exists and not ended; redeem may precede the person. |
| S5 | §4.4, §6.2: `person_away_seconds` in `RedeemClaim`, default 60, max 120; rejoin only for full reconnects (§4.8). |
| S6 | §4.8, §7.3: host ends with `WORKER_LOST`; `end.worker_lost` (both). |
| S7 | §4.4: `EndReason` is content-free and may be passed to the client. |
| S11 | §5.6, §10.2: `barge_in.speech_duration`; tunable constant; task M8. |
| S12 | §4.8: join-only client token, SDK reconnect first, rejoin after it fails. |
| N9 | §4.7 host guidance. |
| B10 | §14 Q2 held for the owner. |

Host review, second look at draft 2 (draft 2 → draft 2.1). The four
deviations recorded above were accepted.

| # | Finding | Change |
|---|---|---|
| 1 | Rebind with "same SAN" lets any fleet certificate rebind a stolen pass | §4.3: `RebindProof` signed with the previously bound private key over (session id, request id, new thumbprint); worker keeps the old key in memory until all sessions rebound; no proof, no rebind, `PASS_LOST` at old pass expiry; §9.1; case `pass.rebind_requires_old_key`. |
| 2 | Idempotent retry must match the first redemption | §4.4: same `agent_identity` and `dispatch_id` required; negative cases added to `claim.idempotent_retry`. |
| 3 | Unbounded buffer before the first stream connection | §4.7: at most 64 events of 16 KiB and the 60 s window; new host-side `EndReason` `STREAM_NOT_OPENED`; §4.8; case `stream.unopened_buffer_bounded`. |
| 4 | Margin by measured error rates | §4.5: missed and false overlaps per candidate margin, missed overlaps about 0 at p99 on both profiles, false-overlap rate published, natural gaps about 200 ms; task M8 rewritten. |
| — | Completion must precede the answer | §4.5, §4.8: a confirming utterance needs the prompt's `ItemCompleted` with a lower `seq`; a missing report means ask again. |

Draft 2.1 → draft 2.2: the S0 spike's design consequences and two owner
decisions.

| Source | Change |
|---|---|
| S0 consequence 1 | §2.1: `livekit-agents` 1.9.1, `livekit-local-inference` 0.3.2; Silero and turn-detector plugins dropped and deny-listed; S1. |
| S0 consequence 2 | §5.6: the "Risk" paragraph replaced by the mechanism; explicit `version="v1-mini"` and `mode="vad"`; refused `LIVEKIT_DEV_MODE`, `LIVEKIT_REMOTE_EOT_URL`, `LIVEKIT_INFERENCE_*` (§6.1); model assertion; `turn_detector.failures` (§10.2); loopback-only test with positive control; `local_fallback` a no-op; 370–450 MB per job (§7.5). |
| S0 consequence 3 | §9.4: the `livekit-local-inference` wheel is the named exception, with the `MODEL_LICENSE` SHA-256; Silero row removed; weights pinned by wheel hash; X1 names the package. |
| S0 consequence 4 | §9.3, CONVENTIONS: `openai` as a named transitive exception, guarded by no-import rules, no LLM or tools, `llm_node` raising, egress allow-list. |
| S0 consequence 5 | §5.6: the full settings block (`session_host=False`, `record=False`, `pre_connect_audio=False`, `tts_text_transforms=None`, explicit `aec_warmup_duration`, `user_away_timeout=None`, preemptive generation off, `TurnHandlingOptions`); `lk.agent.state` named as the one thing published; the catch-all test with a defaults positive control. |
| S0 consequence 6 | §4.5, §5.4, §5.6: facts only from the sink's `playback_finished`; one item at a time; `duration_ms` from our sample count, `played_ms = min(position, duration)`; `cut_off` with `played_ms == duration_ms` allowed; near-end interrupt tests; barge-in reaction 0.83 s into M8 and §7.6. |
| S0 consequence 7 | §4.5 `STOP_CAUSE_TURN_END`; §5.3; items always interruptible; R5 drops `livekit.*` `extra` fields (§10.4). |
| S0 consequence 8 | §5.6, §6.2, §6.3: `AgentServer` host and port from configuration; §7.5: our own sessions-based `load_fnc`. |
| S0 consequence 9 | §2.1, `mise.toml`, S1: `livekit-server` built from commit `8a74bad9688b94282ffb8f511a1f6645738886d1` with per-platform checksums; the `mise.lock` provenance failure fixed in S1. |
| Task count | Draft 2 said 38 tasks; its table had 39. With G1 there are 40 rows, S0 done, 39 to build (§13). |
| Owner: fully self-hosted | Front matter, §1, §1.2, §1.3 (new anti-goal "it leaves the deployment"), §5.8, §14 Q2 closed. |
| Owner: hardware targets | §2.3 (B300 linux/amd64 production reference; DGX Spark GB10 linux/arm64 supported; Apple Silicon for development; what runs where); §2.1/§2.2 per-architecture engines; §7.6 both reference machines; R6 per target; G1 and `test-gpu`; multi-arch images (§9.5, §12); CI matrix (§11.4); §14 Q6. |
