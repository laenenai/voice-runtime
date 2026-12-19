# Python conventions for voice-runtime

These carry the laenenai shared-module conventions (written for Go) over to
Python, for this repository. Where a rule exists for a reason stated in those
conventions, the reason is repeated here briefly so the rule can be judged on
its own. Binding for every change.

## Toolchain and gates

- **Python 3.13**, `requires-python = "==3.13.*"`. This is a service, not a
  library; one interpreter version is tested and shipped.
- **Platforms:** linux/amd64 and linux/arm64 (both built and tested in CI,
  both in every image) and macOS on Apple Silicon for development. Nothing
  may assume one architecture; a dependency without wheels for both linux
  architectures is not accepted.
- **mise** pins every tool binary (`mise.toml`), with checksums in the
  committed `mise.lock`; **uv** manages environments and the lock. Nothing is installed globally. Python dev tools (ruff, mypy,
  pytest and plugins, pip-audit, import-linter, pip-licenses, cyclonedx-bom)
  are pinned in the `dev` dependency group, so `uv.lock` holds their hashes.
- **Generators are pinned exactly** (buf, `protoc-gen-py`,
  `protoc-gen-connectrpc`), and `connectrpc` and `protobuf-py` are pinned to
  the generator's release. Generated code is committed; an unpinned
  generator turns every `mise run generate` into a diff.
- **Task names are fixed** (`mise.toml`): `fmt`, `fmt-check`, `lint`,
  `typecheck`, `test`, `test-all`, `e2e`, `conformance`, `audit`,
  `generate`, `gen-check`, `check`, `engines`, `prompts`, `fixtures`, `dev`,
  `image`, `sbom`, `test-gpu`, `load`. `check` is the merge gate and passes on every commit from
  the scaffold task on. A task is implemented when the thing it runs exists;
  until then it fails loudly with "not implemented". **`check` lists only
  implemented tasks**: a task joins `check` in the commit that implements
  it, never as a placeholder.
- **ruff** formats and lints. Enabled rule sets: `E F W I N UP B A C4 SIM
  RET PTH TRY BLE S ASYNC DTZ T20 G LOG PIE PT RUF ERA PL`. Notably:
  - `T20`: no `print` outside `scripts/`;
  - `G`, `LOG`: no f-strings or `%` in log calls;
  - `DTZ`: no naive datetimes;
  - `S`: bandit's security checks;
  - `BLE`: no bare `except Exception` without re-raise or a typed reason;
  - `ASYNC`: no blocking calls in async code.
  A per-file ignore needs a comment saying why.
- **mypy `--strict`** over `src/`, `conformance/src/` and `tests/`. `Any` in a
  public signature needs a comment saying why. Generated modules may get a
  narrow per-module override with a comment naming the generator's defect.
- **import-linter** contracts are part of `lint` (see Package layout).

## Package layout

- `src/voice_runtime/domain/` holds every domain type and value object, and
  imports nothing but the standard library.
- **Ports** are `typing.Protocol` classes in a `ports.py` beside the code
  that needs them. **Adapters** implement them and are the only modules that
  import `livekit`, `httpx`, `connectrpc` or an engine's protocol.
- **The core performs no I/O.** `session/machine.py` and `playback/` take
  events and return effects; they never read a clock, open a socket or sleep.
- **Dependencies point inward,** enforced by import-linter:
  - `domain` imports nothing of ours;
  - `session` and `playback` import only `domain`;
  - adapters import `domain` and ports, never each other;
  - `worker` wires everything; nothing imports `worker`;
  - `voice_runtime` never imports `voice_runtime_conformance`.
- One `Settings` object, built once at start-up and passed down. No module
  reads `os.environ` except `config/`.

## Time

- **`Clock` is a convention, not a dependency.** `domain/clock.py` declares
  `Clock` (`now() -> datetime` in UTC, `monotonic() -> float`,
  `async sleep(seconds)`), `SystemClock`, and `FakeClock` with `advance()`
  that wakes sleepers in deadline order.
- Every timeout, backoff and deadline goes through the clock. No
  `time.time()`, `datetime.now()` or `asyncio.sleep()` outside
  `SystemClock`; a grep test enforces it.
- **Timestamps are UTC, truncated to microseconds** before they enter a
  proto, a comparison or an idempotency key (`domain.canonical_time`), with
  its test, so a value never compares equal in memory and unequal on the
  wire.

## Async

- `asyncio` only. Structured concurrency: `asyncio.TaskGroup` and
  `async with`; no fire-and-forget `create_task` without an owner that
  cancels it.
- Every await on the network sits inside a deadline from the call's budget
  (`host/retry.py`), not an ad hoc `wait_for`.
- **One owner per retry policy.** Our adapters retry; libraries beneath them
  do not. Where a library retries by default (LiveKit's `APIConnectOptions`,
  an HTTP client's transport retries), set it to zero explicitly and test
  the attempt count.
- **Durations from the other side are relative.** A lifetime the host sends
  is measured from receipt on the monotonic clock; absolute times are for
  logs only.
- Cancellation is not an error: catch `CancelledError` only to clean up, and
  re-raise it.

## Errors

- One hierarchy rooted at `VoiceRuntimeError` in `domain/errors.py`. Adapters
  translate library exceptions into it at their boundary, so callers never
  branch on `httpx` or `connectrpc` shapes.
- **An exception message is a constant.** Structured fields carry enums.
  Never interpolate content, a secret, a URL with a path or query, a room
  name or an identity. Use `raise … from None` where the cause's message could
  carry any of them (for example an HTTP error whose body echoes the request).
- **A refusal does not say which check failed** when saying so hands an
  attacker a dimension to search along. The worker gets an opaque claim
  refusal from the host and does not try to explain it; the same rule applies
  to anything we refuse.

- **Uncaught exceptions never reach a default handler.** Every process
  (the server and each job process) installs `sys.excepthook`,
  `threading.excepthook`, `sys.unraisablehook` and the asyncio loop's
  exception handler, rendering type and frames only, never the message or
  locals. Core dumps are disabled before any job process starts.

## Content and secrets: redaction belongs on the type

There is deliberately no scrubbing logger. A scrubber covers only the calls
that go through it; it does not cover an f-string in an exception, a `repr`
in a crash report, or a `%r` a library applies to something it was handed.
So redaction is a property of the type that holds the material.

- **`Secret`** holds credentials (passes, claim codes, API keys and secrets,
  private keys). **`Content`** holds what people say or hear (utterance text,
  host reply text, prompt text, audio bytes).
- Both are `__slots__` classes with a private attribute. Every rendering
  yields one fixed placeholder that names the type and nothing else:
  `voice_runtime.Secret(redacted)`, `voice_runtime.Content(redacted)`. Never
  a prefix, a fingerprint or a length: length is a side channel.
- The renderings to cover, all of them: `__repr__`, `__str__`,
  `__format__` (every format spec), `%s`/`%r`, logging under our formatter and
  the standard one, `json.dumps` (must fail, not serialise), `pickle` and
  `copy.copy`'s reduce path (`__reduce__` raises), and `vars()`/`__dict__`
  (none, because of `__slots__`).
- `.reveal()` returns the value and may be called only in adapter modules at
  the point of sending; a test confines it.
- `Secret.__eq__` uses `hmac.compare_digest`.
- **Every type that holds a `Secret` or `Content` gets a guard test**
  (`test_no_secret_in_any_rendering`, `test_no_content_in_any_rendering`):
  it takes the value and the material, renders the value every way above,
  and asserts the material appears in none of them, in plain text, lower
  case, JSON-escaped, URL-encoded, base64 (standard and URL-safe) or hex.
  It ships with a negative fixture, a type that leaks under one rendering,
  asserted to fail, so a copy that drops a rendering is caught.

## Telemetry

- **Allow-lists, not deny-lists.** Metric names, attribute keys and their
  value sets, span attribute keys and log fields are closed sets in
  `telemetry/allowlist.py`. Adding to them is a reviewed change named in the
  task.
- Log calls pass a constant event name and allow-listed fields:
  `log.info("session.ended", extra={"reason": reason.value})`.
- Never put an id of a person, room, session, utterance or item in a label or
  attribute. Correlate with the trace id and the worker-local session id.

## Testing

- **pytest**, with `pytest-asyncio` (strict mode), `hypothesis`,
  `pytest-timeout` and `pytest-cov`.
- **`mise run test` is the inner loop:** no network beyond loopback, no
  LiveKit, no engines, no containers. `mise run test-all` adds them.
- **Tests that need a service skip at run time** with the reason, checked by
  a fixture, never by commenting out or a hidden marker; in CI,
  `VOICE_RUNTIME_REQUIRE_INTEGRATION=1` turns every such skip into a
  failure.
- **Every port ships a conformance suite** in
  `voice_runtime_conformance.suites`, a plain function
  `run_<port>_suite(make: Callable[[], AsyncContextManager[Port]])` that
  calls `make()` once per case, so each case gets fresh state. Both the fake
  and the real adapter run it. The suite, not the protocol, is the
  authoritative description of the port's edge cases; say so in the port's
  docstring. Security invariants get their own named case (for example
  `no_content_in_errors`).
- **Deterministic time:** unit and contract tests use `FakeClock`; no unit
  test sleeps on wall time.
- **Test audio is synthetic,** generated from fixed sentences with the
  reference voice and committed with checksums. Never a real person's
  recording.
- Table-driven tests with `pytest.mark.parametrize` and ids; property tests
  for parsers, the ledger and anything with an invariant.
- **Coverage floors** (branch): 100 % for `domain/`, `session/machine.py`,
  `session/speech_queue.py`, `playback/`, `host/sse.py`, `contract/codec.py`,
  `telemetry/allowlist.py`; 90 % overall. Generated code is excluded.

## Documentation

- Module docstrings explain *why the module exists and what invariant it
  holds*, not what the classes are called.
- Public names are documented. Non-obvious decisions carry the reason inline,
  not a restatement of the code.
- The design is in `docs/design/`, the contract in `docs/contracts/`, plans
  in `docs/plans/`. Code comments point to sections (`design §7.2`), they do
  not copy them.

## Dependencies

- Added with `uv add`, named and justified in the task report, and checked by
  `mise run audit` (vulnerabilities, licence allow-list, the LLM and tool
  deny-list).
- Only versions at least 14 days old.
- **Licences:** what we ship (our images, our lockfile) uses only the
  allow-list in the design (§9.4); any other licence is a named exception
  with a reason. The one named exception today is the
  `livekit-local-inference` wheel (Apache-2.0 AND the LiveKit Model
  License), whose `MODEL_LICENSE` hash the audit checks. Third-party engines run as separate, unmodified, pinned
  images and are outside that scope; never copy their code or binaries into
  ours. Updates come through reviewed Renovate
  pull requests, never automatically.
- No dependency that pulls in an LLM client or agent framework, with one
  named transitive exception: `openai`, which `livekit-agents` requires and
  imports. Our code never imports it (import-linter), the session has no LLM
  and no tools, `llm_node` raises, and the egress allow-list and the
  loopback-only test prove nothing leaves for a model API. A new exception
  is a reviewed change to `tests/guards/deny_packages.toml`.
- No `livekit-plugins-*` package at all: the VAD and the turn detector come
  from `livekit-local-inference`, our engines from our own adapters. No
  cloud model or cloud inference, ever: the deployment is fully
  self-hosted.
- **Library defaults are not trusted.** Where a library's default changes
  behaviour the design cares about (publishing, retries, text transforms,
  model selection, bind addresses), set the value explicitly and assert it in
  a test.
