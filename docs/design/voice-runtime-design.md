# voice-runtime: design

- **Status:** draft for review, 2026-12-19. Nothing is built before the
  runtime lead and the first host's lead accept this document and the
  contract text in §4. Sections marked **Owner** in §14 wait for the product
  owner.
- **Repository:** `github.com/laenenai/voice-runtime` (public).
- **Binding companions:** `AGENTS.md` (how implementers work), `CONVENTIONS.md`
  (house style), `mise.toml` (tool pins and task names).
- **Words used here:**
  - **host**: the application that owns the conversation, the person and every
    decision. It creates the room, dispatches the worker and produces the
    answers.
  - **worker**: this repository's process. It joins a LiveKit room for one
    host session at a time per job.
  - **person**: the human talking.
  - **item**: one thing the worker speaks: a reply segment or a prompt.
  - **utterance**: one finished turn of the person's speech, as text.

## 1. Purpose

voice-runtime lets a person talk to a host application's assistant in real
time. It is a LiveKit Agents worker, written in Python, that:

1. joins a LiveKit room when the host dispatches it;
2. turns the person's speech into text with a self-hosted Whisper engine;
3. hands that text, verbatim, to the host;
4. speaks the host's replies with a self-hosted Kokoro engine;
5. handles turn-taking: it detects the end of a turn, stops speaking at once
   when the person interrupts, and reports exactly what was played.

**It translates speech and nothing else.** The host produces every answer
and makes every decision. The runtime has no language model, no tools, no
prompts in the language-model sense, and no knowledge of any host.

### 1.1 Goals

1. **Natural turn-taking** in cars, on phones and in browsers: end-of-turn
   detection, barge-in, and no reaction to the worker's own voice. Echo is
   cancelled on the client (§5.6).
2. **Low latency.** From the end of the person's speech to the first reply
   audio: **p50 ≤ 1.2 s, p95 ≤ 2.0 s**, provided the host's first reply
   segment arrives within 600 ms of `PostUtterance` returning. The budget is
   in §7.6.
3. **A small, versioned, app-neutral host contract,** `voice-host-v1`, with
   conformance tests that run on both sides (§4).
4. **Enterprise grade** from the first release:
   - workload identity (mTLS), with no secrets in the repository;
   - a hashed lockfile and audited dependencies;
   - no content in logs, metrics or traces, proven by a canary;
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
- Hosted speech providers. The adapters speak an OpenAI-compatible HTTP
  protocol, so a provider is a configuration choice, but the runtime is
  tested and supported only with the self-hosted reference engines (§14 Q2).
- Training or tuning speech models.

### 1.3 Anti-goals: it fails even if it works

- **It decides something.** Any intent classification, model, tool, phrase
  match or approval in the worker. The host decides; the worker reports
  facts.
- **It rewrites what is said.** The worker never summarises, shortens,
  corrects or filters the person's words or the host's spoken text. It only
  normalises whitespace and Unicode form (§4.6).
- **It keeps or leaks content.** Audio, transcripts or reply text in a log,
  metric label, span, error message, file or crash dump.
- **It switches engines quietly.** A fallback to another engine, model,
  voice or provider that nobody configured, or LiveKit's cloud inference
  used without being asked.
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
      ▲  ▲                                                        │   │   (whisper.cpp)
      │  └─(3) RedeemClaim, RenewPass, PostUtterance, ────────────┘   │   TTS engine
      │       ReportPlayback, EndSession  [Connect, POST, mTLS]       │   (Kokoro)
      └──(4) reply stream  [SSE, bearer pass] ────────────────────────┘
```

1. The client asks the host to start voice. The host checks access, creates a
   LiveKit room (at most two participants), mints the client's LiveKit token
   with an opaque participant identity, and mints a **claim code**.
2. The host dispatches the worker through LiveKit's explicit agent dispatch,
   naming the worker's `agent_name`. The dispatch metadata carries the
   contract name, the claim code and, optionally, a W3C `traceparent`. Nothing
   else: no host credential passes through LiveKit.
3. The worker redeems the claim with the host over mutual TLS and gets a
   short-lived **pass** that authorises this one session.
4. The worker reads the host's replies from a server-sent event stream that
   serves this session's person only.
5. The worker calls the speech engines over HTTP.

**One deployment serves exactly one host.** The host's service URL, stream
origin and CA are configuration, never dispatch input (§6). A second host
gets its own deployment with its own `agent_name`, LiveKit key and workload
identity. This removes a whole class of confused-deputy bugs (a dispatch
pointing the worker at an attacker's URL) at the cost of one deployment per
host, which is cheap.

### 2.1 Third-party components

All are used off the shelf, pinned exactly in `versions.lock.toml` (engines,
servers, models, with checksums) or `uv.lock` (Python packages, with hashes).

| Component | Used for | Pinned at design time |
|---|---|---|
| LiveKit server | media, explicit dispatch, TURN in production | 1.14.1 (2026-12-16) |
| `livekit-agents` (Python) | room participation, Silero VAD, the turn detector, interruption, playout tracking, drain, load reporting | 1.9.6 (2026-12-18); the release that ships the local `v1-mini` turn detector |
| whisper.cpp server | speech to text: reference engine on every platform | v1.9.6 (2026-11-23) |
| Kokoro-FastAPI | text to speech: reference engine | v0.10.0 (2026-11-08) |
| Models | Whisper `large-v3-turbo` (dev, production), `base.en` (CI); Kokoro-82M with one reference voice; Silero VAD; the turn detector's `v1-mini` weights | by SHA-256 in `versions.lock.toml` |

Each pin is checked again when the first task lands, and only versions at
least 14 days old are taken (§9.4).

### 2.2 Engine choice

- **Speech to text: whisper.cpp server, everywhere.** One engine for Apple
  Silicon (Metal), NVIDIA (CUDA) and CPU, one C++ binary with no Python or CUDA
  wheel stack in the supply chain, and its server already accepts the
  multipart transcription request the adapter sends. faster-whisper
  (CTranslate2) is faster on NVIDIA GPUs and is the usual server choice
  [S7][S8], but it brings a CUDA and cuDNN Python stack and a community-
  maintained HTTP wrapper, and the gain matters for batch transcription more
  than for short turns. **Decision:** whisper.cpp for v1; we measure p95 STT
  time at the target load in the load test and revisit only if it breaks the
  latency budget (§7.6). The adapter's wire protocol is the same for both, so
  a switch is a deployment change plus a conformance run, not code.
- **whisper.cpp facts that the design depends on** (checked in its
  `examples/server/server.cpp` at the pinned tag):
  - its default port is **8080**; we always pass `--port` from the
    environment and never use 8080 (§6.3);
  - its default path is `/inference`; we pass
    `--inference-path /v1/audio/transcriptions`;
  - it prints transcripts only with `-pr/--print-realtime` and progress only
    with `-pp`; both stay off, and the canary proves it;
  - it prints `Received request: <filename>` for each request, so the
    adapter always sends the fixed filename `audio.wav`;
  - it has no authentication, so it is reachable only from worker pods
    (NetworkPolicy) or on loopback (§9.6).
- **Text to speech: Kokoro-FastAPI.** OpenAI-compatible `/v1/audio/speech`
  with streamed PCM, CPU and GPU images, Apache-2.0, actively maintained
  [S9][S10]. Facts the design depends on:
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
    the worker reads it from a file.

## 3. What the runtime guarantees (the contract's promises)

These are the properties a host relies on. Each is tested (§8) and each is
in the contract text (§4).

1. **Speech only.** No model, no tools, no prompts. A dependency test proves
   it (§9.3).
2. **Verbatim.** Every utterance is posted as transcribed, with only
   whitespace and NFC normalisation. Every item is spoken as sent.
3. **Truthful playback facts.** The worker never reports an item as completed
   unless all of its audio was played out to the room, and always reports
   what was cut off and why (§4.5).
4. **Stateless.** Nothing survives the session: no files, no cache of text or
   audio, no state between sessions.
5. **Asker only.** It reads replies only from the stream the host returned
   for this session, and listens only to the participant identity the host
   named.
6. **No content in telemetry,** proven by a canary across the worker and the
   reference LiveKit and engine configurations.
7. **No silent fallback.** A failing engine ends the session with a reason
   the host sees, after a fixed spoken notice.

## 4. Host contract: `voice-host-v1`

### 4.1 Form

The contract lives in `docs/contracts/voice-host-v1/`:

| Path | What |
|---|---|
| `README.md` | the normative text: every MUST in this section, with numbered rules (`VH-1` …) that conformance cases cite |
| `proto/laenenai/voicehost/v1/host.proto` | `VoiceHostService`: the unary calls the host serves |
| `proto/laenenai/voicehost/v1/events.proto` | `ReplyEvent`: the reply stream's event payloads |
| `proto/laenenai/voicehost/v1/dispatch.proto` | `DispatchMetadata`: the dispatch metadata, in proto-JSON |
| `proto/buf.yaml` | lint `STANDARD` + `COMMENTS`; breaking `FILE` |
| `conformance/tests.yaml` | the cases, each tagged `runtime`, `host` or `both`, each citing rules |
| `conformance/tests.json` | generated from `tests.yaml` (`mise run generate`), committed |
| `fixtures/` | canonical request, response and event examples in proto-JSON |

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

- **`CONTRACT_COMMIT`.** A host pins the contract by the commit of the
  contract directory: `git log -1 --format=%H -- docs/contracts/voice-host-v1`.
  `mise run generate` writes that value into
  `src/voice_runtime/contract/__init__.py` as `CONTRACT_COMMIT`, beside
  `CONTRACT = "voice-host-v1"`; `mise run gen-check` fails when it is stale.
  Because the constant lives outside the directory, writing it does not move
  the directory's commit.
- **Accepted commits** are listed in `docs/contracts/ACCEPTED.toml` (outside
  the directory, for the same reason): each entry has the commit, the date
  and who accepted it. `buf breaking` runs against the latest accepted commit.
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
- **The worker refuses** a dispatch whose `contract` it does not speak: it
  leaves the room without redeeming and counts
  `dispatch.rejected{reason=contract}`.
- **Moving a host's pin** is a change agreed by the runtime lead and that
  host's lead, recorded in the host's own decision record, with a passing
  host-side conformance run at the new commit.

### 4.3 Transport and identity

- **Unary calls:** Connect over HTTPS, protobuf binary encoding, `POST` only.
  The host serves them on a **service-caller listener** that is not a public
  route.
- **Workload identity (mTLS):** the worker presents a client certificate and
  key read from file paths (`…_TLS_CERT_FILE`, `…_TLS_KEY_FILE`). The files
  are re-read when they change (checked every 30 s), so the platform (for
  example SPIFFE/SPIRE or cert-manager) can rotate them without a restart.
  **The identity grants nothing by itself:** every call except `RedeemClaim`
  also needs the pass, and `RedeemClaim` needs a valid claim.
- **Host identity:** the worker verifies the host's server certificate
  against `…_HOST_CA_FILE` and the configured host name. No system trust
  store for host calls.
- **The pass** is an opaque bearer string. The worker sends it as
  `Authorization: Bearer <pass>` and never parses it.
- **The reply stream** is served from `reply_stream_url`, which `RedeemClaim`
  returns. The worker accepts it only if it is `https` and its origin equals
  the configured `…_HOST_STREAM_ORIGIN`; otherwise it ends the session
  (`HOST_PROTOCOL_ERROR`). The stream request carries the pass; the client
  certificate is presented if the server asks for it.

### 4.4 Calls (worker → host)

All requests carry `contract = "voice-host-v1"` in a header
(`Voice-Host-Contract`) so the host can refuse a contract it does not serve.

| Call | Request | Response | Rules |
|---|---|---|---|
| `RedeemClaim` | `claim_code`, `room_name`, `dispatch_id`, `request_id` | `pass`, `pass_expires_at`, `session_id`, `session_deadline`, `participant_identity`, `reply_stream_url`, `host_contract_commit` | Single use. The host checks the claim against the room and dispatch it was minted for, refuses it if older than 60 s or if the room is not live, consumes it atomically, and rate-limits. **Idempotent by `request_id`:** a retry with the same `request_id` from the same workload identity within the claim's lifetime returns the same session, so a lost response does not lose the session. |
| `RenewPass` | `session_id`, `request_id` | `pass`, `pass_expires_at` | Needs the current pass. The host renews only while its session is live **and** it has confirmed the room is live. `pass_expires_at` never exceeds `session_deadline`. Idempotent by `request_id`. |
| `PostUtterance` | `session_id`, `utterance_id` (UUIDv7), `text`, `speech_started_at`, `speech_ended_at`, `playback` (§4.5), `stt` (§4.6) | empty | Idempotent by `utterance_id`: a retry is a no-op. The text is verbatim (§4.6). |
| `ReportPlayback` | `session_id`, `report_id` (UUIDv7), `playback` | empty | Sent whenever an item completes or is cut off, so the host knows what was heard even when the person says nothing. Idempotent by `report_id`. |
| `EndSession` | `session_id`, `reason` (`EndReason`) | empty | Best effort. The host MUST also end sessions on its own (§4.8). Idempotent. |

`EndReason`: `PARTICIPANT_LEFT`, `IDLE`, `DEADLINE`, `HOST_ENDED`,
`PASS_LOST`, `STREAM_LOST`, `HOST_UNAVAILABLE`, `HOST_PROTOCOL_ERROR`,
`STT_FAILED`, `TTS_FAILED`, `WORKER_DRAINING`, `WORKER_ERROR`.

**Times** are `google.protobuf.Timestamp` in UTC, truncated to microseconds.
**Ids** the worker creates are UUIDv7. **Ids** the host creates
(`session_id`, `reply_id`, item ids) are opaque strings of at most 128 bytes
from `[A-Za-z0-9._~-]`; anything else is a protocol error.

### 4.5 Playback facts: facts, not decisions

The host may ask the person to confirm something, for example by reading back
an action and asking for a phrase. Deciding whether an answer confirms
anything is entirely the host's. The worker's job is to say precisely what
was played and when the person began to speak.

```proto
message PlaybackFacts {
  // The last item (segment or prompt) whose audio was played out in full.
  string last_completed_item_id = 1;
  // The item that was playing and was stopped, if any, since the last report.
  CutOff cut_off = 2;
  // Items that were queued and never started.
  repeated string dropped_item_ids = 3;
  google.protobuf.Timestamp observed_at = 4;
}
message CutOff {
  string item_id = 1;
  CutOffCause cause = 2;   // BARGE_IN, SUPERSEDED, EXPIRED, PARTICIPANT_AWAY, SESSION_END
  google.protobuf.Timestamp at = 3;
  uint32 played_ms = 4;    // audio played before the cut
}
```

- **On `PostUtterance`, the facts are a snapshot taken when the person's
  speech started** (the VAD's speech-start event), not when the turn ended.
  So if the person starts talking before a read-back has finished, the
  read-back shows as `cut_off{cause=BARGE_IN}` and is not
  `last_completed_item_id`.
- **"Completed" means played out to the room:** every audio frame of the item
  was handed to the published track and the playout finished (LiveKit's
  `SpeechHandle` playout wait returned without interruption). The worker
  cannot know what the client's speaker produced; the contract says so.
- **Truthfulness is a conformance rule** (`VH-PLAY-*`): the worker never
  reports completion for an item that was cut off, dropped or never started,
  and never reports an item twice as completed. The `PlaybackLedger` is
  property-tested for it (§8.2).
- **A host's confirmation rule**, as an illustration only: accept a
  confirmation when `last_completed_item_id` is the read-back prompt's id,
  `cut_off` is empty, and the utterance text matches the host's own phrase
  rule. The runtime never sees or implements such a rule.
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
  by refusing a confirmation with low confidence). Whisper can produce text
  from noise, and only the host may decide what that text is worth.
- **Limits:** at most 5,000 characters; at most 60 s of audio per turn (the
  worker forces the end of a turn at 60 s).

### 4.7 Reply stream (host → worker)

`GET reply_stream_url` with `Accept: text/event-stream`, the pass, and
`Last-Event-ID` on reconnect. Each event has `id:` (strictly increasing
within the session), `event:` (the kind) and one `data:` line holding the
proto-JSON `ReplyEvent`.

| Kind | Payload | What the worker does |
|---|---|---|
| `reply.start` | `reply_id`, `in_response_to` (utterance id or empty) | Cuts off the current item (`SUPERSEDED`) and drops queued items of earlier replies. A new reply always supersedes. |
| `reply.segment` | `reply_id`, `item_id`, `text` | Queues the text for speech in order; synthesis starts at once. The text is the host's spoken form, final and speakable. |
| `reply.end` | `reply_id` | Nothing beyond marking the reply complete. |
| `prompt` | `item_id`, `text`, `awaits_answer`, `expires_at` | Speaks it after the current item, ahead of queued segments. If it has not **started** by `expires_at`, it is dropped and reported as dropped. `awaits_answer` is passed into playback facts only; the worker does not act on it otherwise. |
| `session.end` | `reason`, optional `farewell_text` | Finishes the current item, speaks the farewell if given, then leaves with `HOST_ENDED`. |
| `ping` | none | Keeps the stream alive. The host sends one at least every 10 s; 20 s of silence means the stream is dead. |

- **The worker never rewrites host text.** It applies `nfc-ws-v1` and
  nothing else. If a segment is unsuitable for speech, that is the host's to
  fix.
- **Replay:** on reconnect with `Last-Event-ID`, the host replays every event
  after that id that is less than 60 s old. If it cannot (the id is older or
  unknown), it answers `410 Gone` and the worker ends with `STREAM_LOST`.
  Duplicates (an id at or below the last processed) are dropped.
- **Limits:** `text` at most 2,000 characters; an event at most 16 KiB; at
  most 64 items queued. A violation ends the session with
  `HOST_PROTOCOL_ERROR`, because it means the host is broken, and speaking
  half of a broken stream is worse than stopping.

### 4.8 What the host must do (host-side rules)

The contract states these as MUSTs; the host-side conformance cases test the
observable ones.

- **Claim:** at least 128 bits of randomness; stored only as a keyed hash;
  bound to session, room and dispatch; single use; consumed atomically;
  expires within 60 s; rate-limited per caller and globally; refusals carry
  no reason (§4.9).
- **Pass:** lifetime at most 300 s; renewed only while the session is live
  and the room is confirmed live through LiveKit's room API; never beyond
  `session_deadline`; revoked at session end; authorises only this session's
  calls and stream.
- **Session end on its own:** from its own deadline, a reconcile timer, and
  LiveKit webhooks. **Webhooks may only shorten a session, never extend
  one.** Each webhook is verified the way LiveKit's `WebhookReceiver` does:
  the `Authorization` header is an HS256 JWT signed with the API secret, its
  issuer is the API key, and its `sha256` claim must equal the base64
  SHA-256 of the raw, unparsed body [S5][S6]. On top of that the host checks
  `iat` freshness and drops duplicate event ids.
- **Reconnects of the person** (for example a network handover): the host
  mints a fresh client token with the **same** participant identity, so
  LiveKit replaces the old connection; the worker waits for the identity to
  return (§5.3). Only the host decides who may reconnect.
- **Stream:** serves only this session's person; pings at least every 10 s;
  keeps 60 s of replay.
- **Never** asks the worker to send content anywhere but the host.

### 4.9 Errors

Connect error codes, with one detail message `VoiceHostError { Reason
reason; }` where a reason is safe to give. The worker's retry policy (§7.2)
keys off the code.

| Situation | Code | Detail | Worker does |
|---|---|---|---|
| Claim refused for any reason (used, expired, wrong binding, room not live) | `PERMISSION_DENIED` | none, deliberately: the refusal must not say which check failed | leave the room; no retry |
| Pass expired or revoked | `UNAUTHENTICATED` | none | stop; `PASS_LOST` |
| Session no longer live | `FAILED_PRECONDITION` | `SESSION_ENDED` | stop; `HOST_ENDED` |
| Contract not served | `FAILED_PRECONDITION` | `CONTRACT_UNSUPPORTED` | stop; `HOST_PROTOCOL_ERROR` |
| Request invalid | `INVALID_ARGUMENT` | none | no retry; bug, counted |
| Rate limited | `RESOURCE_EXHAUSTED` | none; `Retry-After` header honoured within the call's budget | retry within budget |
| Host overloaded or down | `UNAVAILABLE`, `DEADLINE_EXCEEDED`, connect errors | none | retry within budget |
| Anything else | as sent | ignored | no retry; counted |

### 4.10 Dispatch metadata

Proto-JSON of `DispatchMetadata`, at most 4 KiB:

```json
{"contract": "voice-host-v1", "claimCode": "<base64url, 22–64 chars>", "traceparent": "00-…"}
```

The worker validates shape and size before anything else, never logs it,
and keeps the claim code in a `Secret` (§9.2) until it is redeemed, then
drops it. LiveKit server may record dispatch metadata in its own state; the
claim's 60 s single-use lifetime is what makes that acceptable.

### 4.11 Conformance

- **`conformance/tests.yaml`** lists cases. Each has an id, the rules it
  covers, a side (`runtime`, `host`, `both`), a script of steps and the
  expected observable results.
- **Runtime side:** this repository runs every `runtime` and `both` case
  against **`FakeHost`** on every change (`mise run test`).
- **Host side:** **`FakeRuntime`** plays the worker's part over the wire
  against a real host: it redeems a claim the host's test hook mints, renews,
  posts, reports, reads the stream, and checks the host's answers (single
  use, binding, pass lifetime ≤ 300 s, renewal stops after end, replay and
  `410`, refusal opacity, stream scoped to the session). Hosts run it in
  their own CI from the conformance image (§9.5, §12), at their pinned commit.
- **Host test hook:** host-side conformance needs the host to mint a claim
  and to end a session on request. The contract defines this as a separate,
  test-only service `VoiceHostTestService` that a host enables only in its
  test environment. It is never part of a production listener, and a
  host-side case checks that the production listener refuses it.

Representative cases (the full list is task C1's):

| Id | Side | Checks |
|---|---|---|
| `claim.single_use` | both | a second redemption with a new `request_id` is refused |
| `claim.idempotent_retry` | both | the same `request_id` returns the same session |
| `claim.opaque_refusal` | host | expired, reused and wrong-room refusals are byte-identical |
| `pass.max_lifetime` | host | `pass_expires_at - now ≤ 300 s` |
| `pass.renew_after_end` | host | renewal after end is refused |
| `utterance.idempotent` | both | a repeated `utterance_id` is a no-op |
| `utterance.verbatim` | runtime | the posted text is the STT text under `nfc-ws-v1`, byte for byte |
| `playback.barge_in` | runtime | speech started mid-prompt → `cut_off{BARGE_IN}`, prompt not completed |
| `playback.complete_then_answer` | runtime | prompt played out, then speech → `last_completed_item_id = prompt` |
| `playback.never_false_completion` | runtime | generated sequences; completion only for fully played items |
| `stream.replay` | both | reconnect with `Last-Event-ID` gets every later event once |
| `stream.gone` | both | `410` ends the session with `STREAM_LOST` |
| `stream.supersede` | runtime | `reply.start` cuts off the current item with `SUPERSEDED` |
| `prompt.expired` | runtime | a prompt not started by `expires_at` is reported dropped |
| `limits.oversize_event` | runtime | a 17 KiB event ends the session with `HOST_PROTOCOL_ERROR` |
| `end.best_effort` | runtime | `EndSession` sent with the right reason on every path |
| `test_service.not_on_production` | host | the production listener refuses `VoiceHostTestService` |

## 5. Architecture

### 5.1 Principles

- **Functional core, imperative shell.** The session's decisions about its
  own lifecycle (state, timers, what to send when) live in a pure state
  machine that takes events and returns effects. It does no I/O, reads no
  clock and is tested exhaustively.
- **Ports and adapters.** Every external thing is behind a `Protocol` in a
  `ports.py`: LiveKit media, the host, STT, TTS, the clock, telemetry. Every
  adapter has a fake, and every port has a conformance suite that both the
  fake and the real adapter pass (CONVENTIONS.md, "Ports and conformance
  suites").
- **Dependencies point inward,** enforced by import-linter:
  `domain` ← `session`, `playback` ← adapters ← `worker`. The core never
  imports `livekit`, `httpx` or `connectrpc`.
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
  domain/                # pure types; no I/O, no third-party imports but stdlib
    content.py           # Content, Secret (redacting wrappers)
    ids.py               # UtteranceId (UUIDv7), host id validation
    clock.py             # Clock protocol, SystemClock, FakeClock
    enums.py             # EndReason, CutOffCause, SessionState, FixedPrompt
    playback.py          # PlaybackFacts, CutOff (domain mirror of the proto)
    errors.py            # the exception hierarchy (§5.7)
  config/
    settings.py          # Settings (pydantic-settings), validation
    files.py             # SecretFile: file-backed secret with reload
  contract/
    __init__.py          # CONTRACT, CONTRACT_COMMIT (generated)
    gen/                 # buf output, committed, never edited
    codec.py             # proto ⇄ domain, size and id checks, DispatchMetadata
  session/
    machine.py           # SessionMachine: pure; event → (state, [Effect])
    effects.py           # Effect types: CallHost, Speak, CutOff, StartTimer, Leave…
    runner.py            # SessionRunner: drives the machine, owns tasks and timers
  playback/
    ledger.py            # PlaybackLedger: queued/started/completed/cut/dropped
  host/
    ports.py             # HostPort, ReplyStreamPort
    connect_client.py    # Connect adapter (mTLS, pass header, retries)
    sse.py               # SSE parser (pure, property-tested)
    stream.py            # ReplyStream adapter: reconnect, Last-Event-ID, liveness
    retry.py             # RetryPolicy, budgets, full-jitter backoff
  speech/
    ports.py             # SpeechToText, TextToSpeech
    openai_stt.py        # multipart POST /v1/audio/transcriptions (verbose_json)
    openai_tts.py        # POST /v1/audio/speech, streamed PCM
    audio.py             # WAV encoding, resampling, frame sizing
  prompts/
    catalog.py           # FixedPrompt → packaged audio, checksum-verified at start
    assets/              # pre-rendered WAVs + SHA256SUMS (built by `mise run prompts`)
  media/
    ports.py             # MediaPort: events in (speech start/end, turn audio,
                         #   participant away/back), say(item) → PlayoutHandle
    livekit_session.py   # AgentSession wiring (§5.6)
    livekit_speech.py    # adapts speech.ports to livekit's STT/TTS interfaces
  worker/
    server.py            # AgentServer: agent_name, load_fnc, drain, prewarm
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
    fake_runtime/        # FakeRuntime: worker side, over the wire, for hosts
    fake_speech/         # FakeSpeechEngines: OpenAI-compatible STT/TTS fakes
    cases.py             # loads conformance/tests.json, runs cases
    cli.py               # `voice-host-conformance run --side host --target URL`
docs/contracts/voice-host-v1/   # §4.1
docs/contracts/ACCEPTED.toml
tests/
  unit/  contract/  integration/  e2e/
  fixtures/audio/        # synthetic WAVs + SHA256SUMS (generated, §8.5)
deploy/
  livekit/livekit.yaml   # reference config: no recording, content-free logging
  engines/               # whisper.cpp and Kokoro reference run configs
  k8s/                   # reference manifests: securityContext, NetworkPolicy, probes
scripts/                 # free_port.py, dev.py, neutrality_check.py, coverage_floors.py
versions.lock.toml       # LiveKit server, engines, models: versions and SHA-256
Containerfile            # runtime image
Containerfile.conformance
```

The `conformance` package is a separate distribution so that nothing that
accepts any claim (`FakeHost`) can end up in the production image.
import-linter forbids `voice_runtime` importing `voice_runtime_conformance`,
and an image test asserts the package is absent from the runtime image.

### 5.3 Session state machine

One `SessionMachine` per job. States, in order:

| State | Entered when | Leaves on | Timeout |
|---|---|---|---|
| `VALIDATING` | job accepted | metadata valid → `JOINING`; invalid or unknown contract → `ENDED` (no host call) | — |
| `JOINING` | metadata valid | room connected → `REDEEMING` | 10 s → `ENDED(WORKER_ERROR)` |
| `REDEEMING` | room connected | pass received → `AWAITING_PERSON`; refused → `ENDED` (no `EndSession`, there is no pass) | 10 s total from dispatch (§7.2) |
| `AWAITING_PERSON` | pass held, stream opening | named identity's audio track subscribed and stream open → `LIVE` | 60 s → `ENDED(PARTICIPANT_LEFT)` |
| `LIVE` | person and stream present | see below | idle 120 s → `ENDING(IDLE)` |
| `PERSON_AWAY` | named identity disconnected | identity back → `LIVE`; timeout → `ENDING(PARTICIPANT_LEFT)` | 30 s |
| `ENDING(reason)` | any end condition | current fixed prompt or farewell played, `EndSession` sent → `ENDED` | 5 s cap for the spoken part, 5 s for `EndSession` |
| `ENDED` | terminal | — | — |

**Always-on timers while a pass is held** (in `AWAITING_PERSON`, `LIVE`,
`PERSON_AWAY`):

- **Pass renewal** at 60 % of the pass's remaining life, ±10 % jitter. A
  refusal → `ENDING(PASS_LOST)` or `ENDING(HOST_ENDED)`; transient failures
  retry until 5 s before expiry, then `ENDING(PASS_LOST)`.
- **Deadline:** `min(session_deadline, start + VOICE_RUNTIME_MAX_SESSION_SECONDS)`
  → `ENDING(DEADLINE)`. The worker enforces the host's deadline locally as a
  second line of defence.
- **Drain:** SIGTERM → after `VOICE_RUNTIME_DRAIN_SECONDS` →
  `ENDING(WORKER_DRAINING)` with the fixed `session_restarting` prompt.

**Inside `LIVE`, two independent sub-machines** run in parallel, because the
person can speak while the worker speaks:

- **Listening:** `QUIET` → (VAD speech start; ledger snapshot taken)
  `PERSON_SPEAKING` → (turn detector: end of turn, or 60 s cap)
  `TRANSCRIBING` → (text) `POSTING` → `QUIET`. Empty text → `QUIET`, nothing
  posted. Turns are processed in order; a second turn that ends while the
  first is still being posted waits behind it, so the host sees utterances
  in the order spoken.
- **Speaking:** `SILENT` ⇄ `PLAYING(item)`. Barge-in (VAD speech lasting
  ≥ the interruption minimum while `PLAYING`) → stop audio at once, ledger
  `cut_off(BARGE_IN)`, drop the rest of the current reply's queue, send
  `ReportPlayback`. `reply.start` → `cut_off(SUPERSEDED)`. Each completed
  item → ledger `completed`, `ReportPlayback`.

**Idle** means neither the person nor the worker has spoken for 120 s. Both
directions reset it.

**Every path to `ENDED` after a pass was obtained sends `EndSession`** with
its reason, best effort, and every path leaves the room. A test enumerates
all transitions and asserts both (`test_every_end_path_reports_and_leaves`).

### 5.4 The ledger

`PlaybackLedger` records, per item: queued, started (time), completed,
cut off (time, cause, played ms) or dropped. It produces `PlaybackFacts`
snapshots. It is pure and is the only source of playback facts; the media
adapter reports raw playout events to it and nothing else writes facts.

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
are rendered by `mise run prompts` with the reference voice, committed with
`SHA256SUMS`, and verified at start-up (a mismatch fails readiness). They are
reported in playback facts with reserved item ids `fixed:<name>`.

### 5.6 LiveKit adapter

The worker uses `livekit-agents`' `AgentSession` for media, VAD, the turn
detector, interruption and playout, with **no LLM**:

- `AgentServer` with `agent_name` from configuration, so dispatch is
  explicit only; an unnamed worker would be dispatched to every room [S2].
- `AgentSession(stt=…, tts=…, vad=silero, turn_detection=<local v1-mini>,
  llm=None)`. The STT and TTS objects are thin adapters over
  `speech.ports`, not LiveKit's OpenAI plugin, which would pull an LLM client
  library into the graph (§9.3).
- **Turn detector:** the multimodal turn detector, pinned to its **local
  `v1-mini`** version, which runs on the CPU from audio alone [S3]. The `v1`
  version calls LiveKit's cloud inference and its `local_fallback` switches
  models silently; both are anti-goals, so `version="v1-mini"` is set
  explicitly and a test asserts no network call leaves for inference.
  Endpointing starts at the detector's documented defaults for the
  multimodal detector (`min_delay` 0.3 s, `max_delay` 2.5 s) and is tuned on
  synthetic audio (§13).
- **The user turn hook:** `Agent.on_user_turn_completed` hands the turn to
  the session runner and raises `StopResponse`, so the framework never tries
  to generate a reply [S4].
- **Speaking:** each item is spoken with `session.say(…,
  allow_interruptions=True, add_to_chat_ctx=False)`; its `SpeechHandle`
  gives the playout result the ledger needs. Fixed prompts are passed as
  audio, not text.
- **Interruption:** minimum speech duration 0.5 s (LiveKit's default) [S11];
  `resume_false_interruption` is **off** in v1: a cut is a cut, which keeps
  the ledger simple and truthful. Revisited with measurements (§13).
- **Room I/O:** audio in from the named participant identity only; text
  input off; **transcription output off** (LiveKit would otherwise publish
  the person's transcript and the spoken text into the room, which is
  content leaving through a second channel); `close_on_disconnect` off, so
  the runner owns the `PERSON_AWAY` grace period.
- **LiveKit Cloud features off:** no cloud inference, no session recording
  or observability upload, and no cloud-only noise cancellation plugin.
  Echo cancellation and noise suppression are the client's (voice-chat
  audio modes on phones, the browser's AEC).
- **Telemetry:** `livekit-agents` emits spans with content attributes
  (`lk.pii.user_input`, `lk.pii.response.text`, `lk.pii.user_transcript`,
  room names, identities) [S12]. The worker never hands LiveKit's telemetry
  module a tracer provider, and every span from any library passes through
  the `AllowListSpanProcessor` (§10.3), which drops every attribute not on
  the allow-list.

### 5.7 Errors

- One hierarchy rooted at `VoiceRuntimeError`, with typed subclasses per
  port (`HostRefused`, `HostUnavailable`, `SessionEndedByHost`,
  `PassLost`, `SpeechEngineError`, `ProtocolViolation`, `ConfigError`).
- **No exception message ever contains content, a secret, a URL with a
  query string, a room name or an identity.** Messages are constant strings;
  structured fields carry enums. A test raises every error type with canary
  inputs and checks `str`, `repr` and the formatted traceback.
- Adapters translate library exceptions (httpx, connectrpc, livekit) into
  this hierarchy at the boundary; `raise … from None` where the cause's
  message could carry content (for example an HTTP error whose body echoes
  the request).

## 6. Configuration

### 6.1 Rules

- **Typed settings** with `pydantic-settings`, environment prefix
  `VOICE_RUNTIME_`, validated at start-up. `voice-runtime check-config`
  validates without starting. A failure names the variable, never its value.
- **No configuration file in the repository** sets anything for a real
  deployment. Defaults are only for values that are safe everywhere.
- **Secrets are file paths only** (`…_FILE`). The value is read at start-up
  into a `Secret`, re-read when the file changes, and never accepted
  directly in an environment variable: the settings model has no field that
  could hold one, and a test asserts that every field named like a
  credential ends in `_FILE`.
- **Every port comes from the environment.** Nothing in the runtime binds a
  fixed default. Development tooling picks free ports and exports them
  (§11.3).
- **Engines are chosen by configuration:** one URL, model and voice per
  engine. There is no list of fallbacks, by design.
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
| `VOICE_RUNTIME_STT_URL` / `_STT_MODEL` | URL / str | — | |
| `VOICE_RUNTIME_STT_API_KEY_FILE` | path | none | optional |
| `VOICE_RUNTIME_STT_MAX_INFLIGHT` | int | 4 | per worker process |
| `VOICE_RUNTIME_TTS_URL` / `_TTS_MODEL` / `_TTS_VOICE` | URL / str / str | — | |
| `VOICE_RUNTIME_TTS_API_KEY_FILE` | path | none | |
| `VOICE_RUNTIME_HEALTH_PORT` | int | — | required; liveness and readiness |
| `VOICE_RUNTIME_MAX_SESSIONS` | int | 8 | per worker; tuned by the load test |
| `VOICE_RUNTIME_MAX_SESSION_SECONDS` | int | 3600 | local hard cap |
| `VOICE_RUNTIME_IDLE_SECONDS` | int | 120 | |
| `VOICE_RUNTIME_PERSON_AWAY_SECONDS` | int | 30 | max 60 |
| `VOICE_RUNTIME_DRAIN_SECONDS` | int | 300 | see §7.4 |
| `VOICE_RUNTIME_LOG_LEVEL` | enum | `INFO` | |
| `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_*` | standard | unset | OTel's own variables; unset means no export |

Turn and endpointing values (§5.6) are code constants in v1, changed by a
reviewed commit, not by deployment.

### 6.3 Ports

- The worker binds exactly one port, `VOICE_RUNTIME_HEALTH_PORT`, from the
  environment.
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
- Retries only for idempotent calls and only on transient codes (§4.9).
  Backoff is exponential with full jitter, capped.
- Every failure has a defined, visible outcome. None is silent.
- The process can be killed at any moment without leaving anything behind:
  there is nothing to leave.

### 7.2 Time limits and retries

| Step | Per attempt | Total budget | Retries | Backoff (base / cap) | On final failure |
|---|---|---|---|---|---|
| Room join | 10 s | 10 s | 0 | — | leave; `WORKER_ERROR` (no host call possible) |
| `RedeemClaim` | 3 s | 10 s from dispatch | while budget lasts, transient only, same `request_id` | 200 ms / 2 s | leave the room; no audio; counted |
| `RenewPass` | 2 s | until 5 s before pass expiry | while budget lasts | 250 ms / 5 s | `voice_unavailable`, `PASS_LOST` |
| `PostUtterance` | 3 s | 10 s | while budget lasts, same `utterance_id` | 200 ms / 2 s | `not_delivered`; 3 in a row → `HOST_UNAVAILABLE` |
| `ReportPlayback` | 2 s | 5 s | while budget lasts | 200 ms / 1 s | counted only; the next `PostUtterance` carries the facts anyway |
| `EndSession` | 2 s | 5 s | while budget lasts | 200 ms / 1 s | counted; the host ends the session itself |
| Reply stream connect | 3 s | — | — | 250 ms / 5 s between reconnects | 30 s without a live stream → `STREAM_LOST` |
| Reply stream liveness | — | 20 s without an event or ping | reconnect with `Last-Event-ID` | as above | as above; `410` → `STREAM_LOST` at once |
| STT, one turn | 5 s including queue wait | 5 s | 1, on connect error only, within budget | none | `not_caught`; 3 in a row → `voice_unavailable`, `STT_FAILED` |
| TTS, first audio of an item | 2 s | 2 s | 1, on connect error only, within budget | none | `voice_unavailable`, `TTS_FAILED` |
| TTS, gap between chunks | 2 s | — | 0 | — | as above |
| HTTP connect (all) | 2 s | — | — | — | counts as a transient failure |
| Ending (spoken part) | — | 5 s | — | — | leave anyway |

`RESOURCE_EXHAUSTED` with `Retry-After` waits that long if it fits the
budget, else fails at once.

### 7.3 Crashes

- LiveKit runs each job in its own process, so one session's crash does not
  touch another [S1].
- A crashed job's session ends: the host sees the participant leave (webhook)
  and its own pass and deadline lapse.
- **LiveKit re-dispatches an agent** that disconnects unexpectedly, after
  about 15 s [S1]. The new job carries the same metadata, so its
  `RedeemClaim` is refused (single use) and it leaves without speaking.
  That is the intended outcome: a session never resumes on a new worker
  without a new claim from the host. The host decides whether to start a
  new session.
- The worker process supervisor restarts the server process; Kubernetes
  restarts the pod on liveness failure.

### 7.4 Drain

On SIGTERM:

1. The server stops accepting dispatches (LiveKit drain) and reports itself
   not ready.
2. Live sessions continue for up to `VOICE_RUNTIME_DRAIN_SECONDS` (300 s),
   so a short conversation finishes undisturbed.
3. Then each remaining session finishes its current item, plays
   `session_restarting`, sends `EndSession(WORKER_DRAINING)` and leaves.
4. LiveKit's `drain_timeout` is set to `DRAIN_SECONDS + 20`, and the pod's
   `terminationGracePeriodSeconds` to `DRAIN_SECONDS + 30`, so the worker,
   not the platform, ends sessions. (LiveKit's own default is one hour [S2],
   which is longer than any rollout should wait.)

Moving a live session to another worker is not in v1 (§14 Q3).

### 7.5 Health, readiness, back-pressure

- **Liveness:** LiveKit's agent server HTTP endpoint `/` on the health port
  (200 when connected to LiveKit, 503 otherwise) [S2].
- **Readiness:** `/readyz` on the same server. Ready when: connected to
  LiveKit; the turn detector and VAD weights loaded; the fixed prompts'
  checksums verified; each engine answered its probe in the last 30 s (a
  fixed one-second synthetic WAV for STT, the fixed word "ready" for TTS);
  certificate files readable and unexpired; not draining. Probes carry no
  person's content.
- **Load reporting:** `load_fnc` returns
  `max(cpu_load, active_sessions / MAX_SESSIONS)`, and **1.0 when not
  ready**, so LiveKit stops dispatching to an unhealthy worker rather than
  sending sessions that would fail. `load_threshold = 0.75`.
- **Hard cap:** a dispatch that arrives at `MAX_SESSIONS` is rejected at the
  job request, so LiveKit offers it to another worker.
- **Engine back-pressure:** a per-process semaphore of `STT_MAX_INFLIGHT`;
  waiting counts against the 5 s STT budget. 429 or 503 from an engine is a
  failure within that budget, not a reason to wait longer.
- **Reply back-pressure:** at most 64 queued items (§4.7).
- **Memory:** each job process holds VAD and `v1-mini` (about 310–340 MB per
  loaded copy [S3]); `MAX_SESSIONS` is set so the pod's memory limit holds
  `MAX_SESSIONS + idle processes` copies with 20 % headroom. The load test
  (task R6) sets the default.

### 7.6 Latency budget (p50 / p95)

| Stage | p50 | p95 |
|---|---|---|
| End-of-turn detection after speech stops | 0.40 s | 0.70 s |
| STT for a turn of up to 8 s (turbo; GPU or Apple Silicon) | 0.25 s | 0.45 s |
| `PostUtterance` round trip | 0.03 s | 0.10 s |
| Host: first `reply.segment` (host's budget, not ours) | 0.30 s | 0.60 s |
| TTS first audio | 0.15 s | 0.25 s |
| Playout start | 0.05 s | 0.10 s |
| **Total** | **1.18 s** | **2.20 s** → tuned to ≤ 2.0 s |

The p95 sum is over budget on paper; the sum of p95s overstates a real p95,
and the load test measures the real distribution. If it fails, endpointing
(the largest term) is tuned first, then STT model size. The metric
`voice_runtime.turn.response_latency` measures exactly this span.

## 8. Testing

### 8.1 The pyramid

| Layer | What | Fakes | Runs | Budget |
|---|---|---|---|---|
| Unit | domain types; `SessionMachine` (every state × event, every timer); `PlaybackLedger`; SSE parser; retry policy; codec limits and id checks; config; telemetry allow-lists; redaction | everything | `mise run test`, every change | < 60 s |
| Port suites | each port's conformance suite against its fake **and** its real adapter (real adapters against fake HTTP servers here) | HTTP fakes | `mise run test` | in the above |
| Contract | the worker's host client and stream against `FakeHost` over real HTTP + mTLS on loopback: every `runtime` and `both` case | `FakeHost`, fake speech | `mise run test` | < 2 min |
| Integration | the full worker with a real `livekit-server --dev`, real whisper.cpp (`base.en`) and Kokoro, `FakeHost`, and a scripted test participant publishing synthetic audio | `FakeHost` | `mise run test-all`; CI on every PR | < 10 min |
| End to end | one scripted conversation (§8.4) plus the canary across every sink | `FakeHost` | `mise run e2e`; CI on every PR and release | < 10 min |
| Host-side conformance | `FakeRuntime` against `FakeHost` here (proves the runner); against a real host in the host's CI | — | `mise run conformance` | < 2 min |
| Load | N concurrent synthetic sessions against one worker; latency, memory, the session cap | `FakeHost` with a fixed reply delay | manual and before each release | — |

### 8.2 Rules

- **Deterministic time.** All timers go through the `Clock` port. Unit and
  contract tests use `FakeClock`, whose `advance()` resolves sleepers in
  deadline order. No unit test sleeps on wall time; `pytest-timeout` fails a
  test that hangs.
- **Property tests (Hypothesis)** for the ledger (random sequences of
  queue, start, complete, barge-in, supersede, expiry, away: completion is
  never reported for a cut, dropped or unstarted item; every item ends in
  exactly one terminal state), the SSE parser (round trip, arbitrary
  chunking), and `nfc-ws-v1` (idempotent; changes only whitespace and form).
- **The state machine is tested exhaustively:** a table of every state ×
  every event, asserting the next state and the effects, with a test that
  fails if a state or event is added without a row.
- **Test audio is synthetic,** generated by the reference Kokoro voice from
  fixed sentences, committed with checksums, never a real person's voice.
- **Integration tests skip at run time** when their services are not
  configured, with the reason printed; **in CI,
  `VOICE_RUNTIME_REQUIRE_INTEGRATION=1` turns every such skip into a
  failure**, so a misconfigured runner cannot pass by skipping. No marker or
  flag hides a test from `test-all`.
- **Each new test must fail when its feature is removed.** Task plans list
  the mutation to apply for each security- or truth-relevant test (for
  example: report completion on cut-off → `playback.never_false_completion`
  fails).
- **Coverage floors** (branch coverage, generated code excluded), enforced
  in `mise run test` by `scripts/coverage_floors.py`:
  - 100 % for `domain/`, `session/machine.py`, `playback/`, `host/sse.py`,
    `contract/codec.py`, `telemetry/allowlist.py`;
  - 90 % for the package overall.

### 8.3 Named guard tests

| Test | Guards |
|---|---|
| `test_no_llm_or_tool_dependencies` | lockfile and import graph contain no deny-listed package (§9.3) |
| `test_agent_has_no_llm_and_no_tools` | the live `AgentSession` has `llm is None` and the agent's tool list is empty |
| `test_no_cloud_inference` | with networking to everything but the test's own services blocked, a full session succeeds (turn detector is local) |
| `test_no_secret_in_any_rendering` | `Secret` and every type holding one (§9.2) |
| `test_no_content_in_any_rendering` | `Content` and every type holding it |
| `test_errors_carry_no_content` | every exception type with canary inputs |
| `test_metric_labels_on_allow_list` | every exported metric attribute key and value |
| `test_span_attributes_on_allow_list` | every exported span attribute, including LiveKit's |
| `test_log_fields_on_allow_list` | every emitted log record, including third-party |
| `test_every_end_path_reports_and_leaves` | §5.3 |
| `test_transcription_output_disabled` | no text stream is published into the room |
| `test_settings_secrets_are_files` | §6.1 |
| `test_runtime_image_has_no_conformance_package` | §5.2 |
| `test_neutrality` | §9.3 |

### 8.4 End-to-end scenario

One scripted session with LiveKit dev server, the reference engines,
`FakeHost` (scripted replies) and a test participant publishing synthetic
speech:

1. The person says "what's on today"; the host's fake replies with two
   segments; both are played; the facts show both completed.
2. The host sends a prompt that awaits an answer; the person answers after it
   finishes; `PostUtterance` carries `last_completed_item_id = prompt`.
3. The host sends a prompt; the person speaks over it; the utterance carries
   `cut_off{BARGE_IN}` for the prompt.
4. A new `reply.start` arrives during a segment; the facts show `SUPERSEDED`.
5. The stream is cut; the worker reconnects with `Last-Event-ID` and plays
   the replayed segment exactly once.
6. The host sends `session.end` with a farewell; the worker speaks it, sends
   `EndSession(HOST_ENDED)` and leaves.
7. **Canary:** step 1's sentence contains a unique random canary phrase. After
   the run, every sink is searched for it and for the pass, the claim, the
   room name and the participant identity: the worker's stdout and stderr,
   the OTel export (in-memory exporter and a file exporter), LiveKit
   server's log, whisper.cpp's and Kokoro's logs. Each value is searched in
   plain text, lower case, JSON-escaped, URL-encoded, base64 (standard and
   URL) and hex. Any hit fails the build. The canary values are rendered so
   that whisper transcribes them reliably (common words in a random order,
   plus a random number) and the test first asserts the canary did reach
   `FakeHost`, so a canary that was never transcribed cannot pass.

### 8.5 Fixtures

`mise run fixtures` regenerates `tests/fixtures/audio/` from
`tests/fixtures/audio/sentences.toml` with the pinned Kokoro voice and writes
`SHA256SUMS`. Fixtures change only with that command; `gen-check` fails on
drift.

## 9. Security

### 9.1 Identity and credentials

| Credential | Held by the worker | Lifetime | Scope |
|---|---|---|---|
| mTLS workload certificate | file, reloaded | platform-rotated (hours) | proves "the voice worker"; grants nothing alone |
| LiveKit API key and secret | file | long-lived, rotated by the operator | a key pair **dedicated to this worker fleet**, so it can be revoked without touching the host's. LiveKit keys are not scopable; this is the worker's broadest credential and the reason it never leaves the process. |
| Claim code | memory, until redeemed | ≤ 60 s, single use | one session, room and dispatch |
| Pass | memory | ≤ 300 s, renewed | one session's calls and stream |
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
  HTTP header, the request body), and import-linter plus a grep test confine
  `.reveal()` calls to the adapter modules.
- Unlike some languages, Python's container `repr` calls each element's
  `repr`, so a dataclass holding a `Secret` is safe by construction. The
  guard tests still cover every type that holds one, so a future custom
  `__repr__` cannot bypass it.
- Audio buffers live in memory only. The root filesystem is read-only, and
  the only writable path is a small tmpfs that the worker does not use for
  audio. Core dumps are disabled (`RLIMIT_CORE = 0` at start).

### 9.3 What the worker may depend on

- **Deny-list test** (`test_no_llm_or_tool_dependencies`): fails if
  `uv.lock` contains any of a committed list of LLM clients, agent and tool
  frameworks and LiveKit LLM/realtime plugins (for example `openai`,
  `anthropic`, `google-genai`, `langchain*`, `llama-index*`,
  `livekit-plugins-openai`, `livekit-plugins-anthropic`,
  `livekit-plugins-google`, `mcp`), or if `voice_runtime` imports
  `livekit.agents.llm` tool APIs (`function_tool`, `llm.LLM` subclasses).
  The list lives in `tests/guards/deny_packages.toml`; removing an entry is a
  reviewed change.
- **Neutrality check** (`mise run lint` → `scripts/neutrality_check.py`):
  fails if any tracked file contains a term from a deny-list of host product
  names. The list is **not in the repository** (it would itself name the
  hosts): CI reads it from the repository variable
  `NEUTRALITY_DENYLIST`; locally from the file named by
  `VOICE_RUNTIME_NEUTRALITY_DENYLIST_FILE`. CI fails if the variable is
  missing.

### 9.4 Supply chain

- **Lockfile:** `uv.lock` (SHA-256 for every sdist and wheel by default
  [S13]). `uv lock --check` in the gate; installs use `uv sync --locked`, and
  the image build exports with hashes and installs with
  `--require-hashes`. One lockfile; no `requirements.txt` kept beside it.
- **Python dev tools** (ruff, mypy, pytest, pip-audit, import-linter,
  pip-licenses, cyclonedx-bom) are pinned in the `dev` dependency group in
  `uv.lock`, not installed globally. Toolchain binaries (Python, uv, buf,
  the protoc plugins, LiveKit server, gitleaks, hadolint, trivy, syft,
  cosign) are pinned in `mise.toml`.
- **`mise run audit`** (part of `check`):
  1. `uv lock --check`;
  2. `pip-audit` over the hashed export of the locked runtime and
     conformance dependencies (`--require-hashes --disable-pip`), failing on
     any known vulnerability without an exception in
     `audit-exceptions.toml` (each with a reason, owner and expiry date);
  3. licence allow-list with `pip-licenses --allow-only`: MIT, BSD-2-Clause,
     BSD-3-Clause, Apache-2.0, ISC, PSF-2.0, MPL-2.0, Unlicense, 0BSD,
     Zlib. Anything else needs an exception with a reason;
  4. model and engine licences from `versions.lock.toml` checked against
     the same list (Whisper MIT, Kokoro-82M Apache-2.0, Silero MIT; the turn
     detector weights' licence is checked when pinned and must permit use in
     this worker);
  5. `gitleaks` over the working tree and history;
  6. the deny-list test (§9.3).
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
  the source, compiles bytecode, and downloads the VAD and `v1-mini` weights
  by checksum. Runtime: the same Python slim base by digest, with the venv
  and weights copied in, `pip`, `setuptools` and the package manager caches
  removed.
- **No network at run time for models:** `HF_HUB_OFFLINE=1`; LiveKit's
  preload uses the baked weights.
- **Runs as** a fixed non-root UID/GID (10001), no capabilities.
- **Reference Kubernetes settings** (`deploy/k8s/`): `runAsNonRoot`,
  `readOnlyRootFilesystem`, `allowPrivilegeEscalation: false`, drop `ALL`
  capabilities, `seccompProfile: RuntimeDefault`, a 64 MiB tmpfs at `/tmp`,
  liveness and readiness probes, and a NetworkPolicy whose egress allows only
  LiveKit, the host service and stream origins, the engines, the OTLP
  collector and DNS.
- **Gates:** `hadolint` on the Containerfiles; `trivy image` fails the build
  on fixable HIGH or CRITICAL findings; the image labels carry
  `org.opencontainers.image.*` plus `org.laenenai.voice-host.contracts`
  (the contract commits the image speaks).
- **The conformance image** is separate, never deployed next to a host in
  production, and carries `FakeHost`, `FakeRuntime` and the case runner.

### 9.6 Engines and LiveKit (reference deployment)

- whisper.cpp: `--port` from the environment, `--host` bound to the pod or
  loopback, `--inference-path /v1/audio/transcriptions`, no `-pr`, no `-pp`;
  reachable only from worker pods.
- Kokoro-FastAPI: `API_LOG_LEVEL=WARNING`, `ENABLE_VOICE_TAGS=false`,
  `API_KEYS` from a file, read-only root with tmpfs; reachable only from
  worker pods.
- LiveKit server: recording and egress off; log level `info` or higher; every
  option that puts room names or participant identities into logs or metric
  labels off at the pinned version, proven by the canary (§8.4); webhooks
  point only at the host; TURN on 443/TLS for restrictive networks.
- These files are references that the e2e test runs. Operators are told,
  in `deploy/README.md`, that changing them voids the canary's proof.

### 9.7 Untrusted input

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
| `voice_runtime.turn.response_latency` | histogram (s) | — |
| `voice_runtime.reply.first_audio_latency` | histogram (s) | — |
| `voice_runtime.stt.duration` | histogram (s) | `outcome` |
| `voice_runtime.tts.first_audio` | histogram (s) | `outcome` |
| `voice_runtime.host.calls` | counter | `call`, `code` |
| `voice_runtime.host.call.duration` | histogram (s) | `call` |
| `voice_runtime.stream.reconnects` | counter | `cause` ∈ {idle, error, closed} |
| `voice_runtime.utterances` | counter | `outcome` ∈ {posted, empty, stt_failed, not_delivered} |
| `voice_runtime.playback.cut_offs` | counter | `cause` |
| `voice_runtime.prompts.fixed` | counter | `prompt` |
| `voice_runtime.events.unknown` | counter | — |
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
  export. LiveKit's `lk.pii.*`, `lk.room_name`, participant identity and
  GenAI content attributes are therefore never exported, even though the
  library sets them.

### 10.4 Logs

- JSON lines on stdout, one object per record. Fields are an allow-list:
  `ts`, `level`, `event`, `logger`, `local_session_id`, `state`, `reason`,
  `outcome`, `call`, `code`, `engine`, `attempt`, `duration_ms`,
  `error_type`, `trace_id`, `span_id`.
- **The message is an event name, a constant** (`"session.ended"`), never a
  formatted string. ruff's logging-format rules (`G`) forbid f-strings and
  `%` interpolation in log calls.
- **Third-party log records** (livekit, httpx, connectrpc, aiohttp, uvicorn)
  are capped at WARNING and rendered without their message: only logger
  name, level and exception type, unless the record's *unformatted* template
  is on a reviewed allow-list of templates known to carry no content.
- **Tracebacks** are rendered as frames (file, line, function) without the
  exception message.
- `test_log_fields_on_allow_list` and the canary (§8.4) prove it.

## 11. Tooling

### 11.1 Toolchain

- **Python 3.13** (`requires-python = "==3.13.*"`; it is a service, not a
  library). **uv** for environments and the lock. Both pinned in
  `mise.toml`, the single source of tool versions; CI installs mise and runs
  the same tasks.
- **ruff** for formatting and linting (rule set in `CONVENTIONS.md`),
  **mypy `--strict`** over `src/`, `conformance/src/` and `tests/`,
  **pytest** with `pytest-asyncio`, `hypothesis`, `pytest-timeout`,
  `pytest-cov`; **import-linter** for the dependency rules; **buf** for proto
  lint, breaking checks and generation with `protoc-gen-py` and
  `protoc-gen-connectrpc`, pinned exactly with `connectrpc` because it is
  pre-1.0 and the runtime and generator must move together.

### 11.2 mise tasks

| Task | Does |
|---|---|
| `fmt` | format and auto-fix (ruff) |
| `fmt-check` | fail if formatting would change anything |
| `lint` | ruff, import-linter, buf lint and breaking, hadolint, zizmor, neutrality check |
| `typecheck` | mypy `--strict` |
| `test` | unit, port suites and contract tests: no network, no LiveKit, no engines |
| `test-all` | `test` plus integration against LiveKit dev server and the engines |
| `e2e` | the end-to-end scenario and the canary |
| `conformance` | run `voice-host-v1` cases: runtime side against FakeHost; host side against a target URL |
| `audit` | lock check, pip-audit, licences, model licences, gitleaks, deny-list |
| `generate` | buf generate, `CONTRACT_COMMIT`, `tests.json` |
| `gen-check` | fail when generated code, `CONTRACT_COMMIT`, `tests.json` or fixtures are stale |
| `check` | the merge gate: `fmt-check lint typecheck test gen-check audit` |
| `engines` | fetch or build the pinned engines and models into a cache outside the repo, verifying checksums |
| `prompts` | render the fixed prompts with the reference voice and update checksums |
| `fixtures` | render the synthetic test audio and update checksums |
| `dev` | start LiveKit dev server, the engines, FakeHost and the worker on free ports; print them |
| `image` | build the runtime and conformance images, scan them, write SBOMs |
| `sbom` | CycloneDX SBOM from `uv.lock` |

`check` is hermetic and fast (target under 10 minutes on a CI runner).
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

- `check` job: `mise run check` on every pull request and push to `main`.
- `integration` job: `mise run engines` (cached by `versions.lock.toml`
  hash), then `mise run test-all` with `VOICE_RUNTIME_REQUIRE_INTEGRATION=1`.
- `e2e` job: `mise run e2e`.
- `image` job: `mise run image` with scan; on tags, the release workflow
  (§12).
- All jobs required by branch protection on `main`; pull requests need one
  approving review; signed commits are required on `main`.

## 12. Release, versioning and pinning

- **Runtime versions:** SemVer, tags `vX.Y.Z` on `main`. A minor release may
  add support for a new contract commit; a major release drops a contract
  version.
- **Contract versions:** by name (`voice-host-v1`) and commit (§4.2). The
  release notes and the image label list the contract commits the release
  speaks.
- **Artifacts per release:**
  - `ghcr.io/laenenai/voice-runtime:<version>` and its digest;
  - `ghcr.io/laenenai/voice-runtime-conformance:<version>` and its digest;
  - wheel and sdist on the GitHub release (not on PyPI for v1, §14 Q4);
  - CycloneDX SBOMs, SLSA provenance, cosign signatures;
  - `CHANGELOG.md` entry, including any contract change.
- **The release gate** runs `check`, `test-all`, `e2e`, image build, scan,
  SBOM and signing from the tag; nothing is published from a laptop.
- **How a host pins, in four steps:**
  1. Record the contract commit (`CONTRACT_COMMIT`) in its own decision
     record.
  2. Run the conformance image's `host` cases at that commit in its CI.
  3. Deploy a runtime image **by digest** whose
     `org.laenenai.voice-host.contracts` label includes a v1 commit;
     within v1, any accepted commit interoperates.
  4. Verify the image's signature and provenance before deploying.
- **Moving a pin** is an explicit change agreed by both leads, with a
  passing conformance run, never a floating tag.

## 13. Build plan

Each task is sized for one implementer, ends in one commit, and lists the
tests to write first. Task plans (written by the lead from this section)
carry exact tests and mutations.

### Phase 0: walking skeleton

Goal: a real LiveKit room, a real worker, `FakeHost`, fake speech, audio in
and audio out, end to end, through the gate in CI.

| Id | Task | Depends on |
|---|---|---|
| S1 | Repository scaffold: `pyproject.toml` (uv workspace: root and `conformance/`), `uv.lock`, ruff, mypy strict, pytest config, `mise.toml` tasks `fmt`, `fmt-check`, `lint` (ruff only), `typecheck`, `test`, `check`; CI `check` job; `LICENSE`; `SECURITY.md` (private vulnerability reporting) | — |
| S2 | Contract draft: `docs/contracts/voice-host-v1/` protos, README with rules, buf lint; `generate`, `gen-check`; `CONTRACT_COMMIT` | S1 |
| S3 | `domain/`: `Content`, `Secret`, `Clock`/`FakeClock`, enums, ids; redaction guard tests | S1 |
| S4 | `config/` and `telemetry/` skeleton: settings, file secrets with reload, JSON log formatter with allow-list | S3 |
| S5 | `FakeHost` minimal (RedeemClaim, PostUtterance, stream with `reply.segment`) and `FakeSpeechEngines` | S2, S3 |
| S6 | Skeleton worker: `AgentServer` with `agent_name`, job validation, redeem, `AgentSession` with fake STT/TTS adapters, post every turn, speak every segment; integration test with `livekit-server --dev` and a scripted participant | S4, S5 |

Parallel: S2 ∥ S3 after S1; S4 ∥ S5 after their inputs.

### Phase 1: the session core

| Id | Task | Depends on |
|---|---|---|
| C1 | Conformance cases: `tests.yaml`, generator to `tests.json`, case runner; runtime-side cases wired to `FakeHost` | S5 |
| C2 | `PlaybackLedger` with property tests | S3 |
| C3 | `SessionMachine` (pure) with the exhaustive table, all timers | S3, C2 |
| C4 | `SessionRunner`: drives the machine against ports; replaces S6's direct wiring | C3, S6 |
| C5 | Host Connect client: mTLS, pass, retries and budgets per §7.2, error mapping per §4.9 | S2, S4 |
| C6 | SSE parser and `ReplyStream`: reconnect, `Last-Event-ID`, liveness, `410`, limits | S2, S3 |
| C7 | `FakeHost` complete: renew, report, end, replay, scripted failures, opacity | S5, C1 |

Parallel: C2 ∥ C5 ∥ C6; C3 after C2; C7 ∥ C3.

### Phase 2: real speech and media behaviour

| Id | Task | Depends on |
|---|---|---|
| M1 | `versions.lock.toml`, `mise run engines`: build or fetch whisper.cpp and Kokoro, download models with checksums; reference engine configs | S1 |
| M2 | OpenAI-compatible STT adapter (`verbose_json`, fixed filename, budgets) + port suite | S3, M1 |
| M3 | OpenAI-compatible TTS adapter (streamed PCM, first-audio budget) + port suite | S3, M1 |
| M4 | LiveKit adapter in full: `v1-mini` turn detector, interruption, playout → ledger, transcription output off, person-away handling | C4, M2, M3 |
| M5 | Fixed prompts: `mise run prompts`, catalogue, checksum check | M3 |
| M6 | `mise run fixtures` and the synthetic audio set | M3 |
| M7 | `mise run dev` with free ports and the 8080 guard | M1, S5, S6 |

Parallel: M1 first; then M2 ∥ M3; M5 ∥ M6 after M3; M4 after M2, M3, C4.

### Phase 3: reliability and observability

| Id | Task | Depends on |
|---|---|---|
| R1 | Readiness, `load_fnc`, session cap, engine probes | M4 |
| R2 | Drain on SIGTERM per §7.4 | M4, M5 |
| R3 | Metrics with the allow-list and its guard test | C4 |
| R4 | Tracing: provider, `AllowListSpanProcessor`, `traceparent` join; LiveKit span filtering test | C4 |
| R5 | Third-party log capping and template allow-list | S4 |
| R6 | Load test harness and the `MAX_SESSIONS` default | R1, M4 |

Parallel: R1 ∥ R3 ∥ R4 ∥ R5; R2 after R1; R6 last.

### Phase 4: security, supply chain, end to end

| Id | Task | Depends on |
|---|---|---|
| X1 | `mise run audit`: pip-audit, licences, model licences, gitleaks, deny-list test, neutrality check | S1, M1 |
| X2 | Containerfiles, hardening, `mise run image`, trivy, SBOMs; image tests | M4 |
| X3 | E2E scenario and canary across all sinks (§8.4), reference LiveKit config | M4, M5, M6, R4, R5 |
| X4 | `FakeRuntime` and the host-side runner; conformance image; `VoiceHostTestService` | C7, X2 |
| X5 | CI jobs `integration`, `e2e`, `image`; Renovate config; branch protection documented | X2, X3 |

Parallel: X1 ∥ X2 ∥ X3; X4 after X2; X5 last.

### Phase 5: release and the first pin

| Id | Task | Depends on |
|---|---|---|
| L1 | Release workflow: tag → gate → images, provenance, signatures, release notes | X5 |
| L2 | Contract acceptance: both leads review `voice-host-v1`; record the commit in `ACCEPTED.toml`; enable `buf breaking` against it | C7, X4 |
| L3 | `v0.1.0`; the first host runs host-side conformance and pins contract commit and image digest | L1, L2 |

### Left to the builder (within the rules above)

- Endpointing and VAD values, tuned on synthetic audio and consented
  internal recordings that are never committed.
- The reference Kokoro voice and speaking rate.
- Exact prompt wording.
- Internal names below module level.
- Re-checking every pin in §2.1 when M1 lands.

## 14. Open questions for the owner

Each has a recommendation; the design proceeds on the recommendation unless
the owner decides otherwise.

1. **Licence.** *Recommend MIT,* matching the sibling laenenai runtime and
   the expectation of hosts that adopt it. Apache-2.0 would add a patent
   grant; the dependencies (LiveKit Apache-2.0, whisper.cpp MIT, Kokoro
   Apache-2.0) allow either. Hard to change once public.
2. **Hosted speech providers.** *Recommend: out of scope for v1.* The
   adapters' wire protocol would work with a provider's OpenAI-compatible
   endpoint, but the runtime is tested and supported only with self-hosted
   engines; a host that wants a provider does that as its own reviewed
   data-processing decision, and we add a provider to CI only then.
3. **Sessions across worker restarts.** *Recommend: no migration in v1.* On
   deploy, sessions get 5 minutes to finish, then a spoken notice and a clean
   end; the host starts a new session. Live migration would need a second
   claim exchange and a new contract call, and the cost is not worth it until
   deploys interrupt real users measurably.
4. **Distribution.** *Recommend: signed images on GHCR and the wheel on the
   GitHub release only; no PyPI for v1.* It is a service, not a library, and
   a PyPI package is a public promise of import compatibility we do not need
   to make.
5. **STT engine on NVIDIA.** *Recommend whisper.cpp everywhere for v1*
   (§2.2), with faster-whisper reconsidered only if the load test misses the
   latency budget.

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
- [S12] `livekit/agents` at `livekit-agents@1.9.6`,
  `livekit-agents/livekit/agents/telemetry/trace_types.py` and `pii.py`
  (content-bearing `lk.pii.*` span attributes).
- [S13] uv, *Exporting a lockfile* and *Locking*:
  <https://docs.astral.sh/uv/concepts/projects/export/> (hashes by default).
- whisper.cpp server source at the pinned tag:
  <https://github.com/ggml-org/whisper.cpp/blob/master/examples/server/server.cpp>
  (port 8080 default, `--inference-path`, `-pr`, `Received request`).
