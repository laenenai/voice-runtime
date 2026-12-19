# Working in this repository

This is **voice-runtime**: an app-neutral, fully self-hosted live-voice worker
in Python. It joins a LiveKit room for a host application, turns speech into
text with a self-hosted Whisper engine, speaks the host's replies with a self-hosted Kokoro
engine, and handles turn-taking and interruptions. It runs no language model
and has no tools: **the host produces every answer and makes every decision.**

You are an implementer. A lead engineer assigns you one task at a time from a
plan and reviews what you produce before it is accepted.

## Before you write anything

1. Read the task you were given, in full, in the plan file you were pointed to
   (`docs/plans/…`). Also read that plan's **Global Constraints** and
   **Review Focus**.
2. Read the design sections the task names in
   `docs/design/voice-runtime-design.md`. If the task touches the host
   contract, read `docs/contracts/voice-host-v1/README.md` as well.
3. Read `CONVENTIONS.md`. It is binding.
4. Look at what already exists under `src/voice_runtime/`,
   `conformance/src/` and `tests/`, so you extend it rather than duplicate it.
   Earlier tasks' **Interfaces** blocks give the exact names you consume.

## How to work

- **Test first.** Write the task's tests exactly as the plan gives them. Run
  them, and see them fail for the right reason before implementing.
- **Do only your task.** Do not start the next task, refactor unrelated code,
  or add features the task does not ask for.
- **Never weaken a test.** Do not delete, skip, loosen or rewrite a test from
  the plan to make it pass. If a test looks wrong or cannot pass as written,
  stop and say so in your report.
- **Use the names in the plan exactly.** Modules, classes, functions, proto
  messages and fields, metric names, attribute keys, environment variables
  and task names are contracts that other tasks and hosts depend on.
- **A new dependency is named and justified in your report,** added through
  `uv add` so `uv.lock` records its hashes, and must pass `mise run audit`.
  Prefer the standard library.
- **Do not edit anything under `docs/`** unless the task says to. If the
  design and the plan disagree, the plan wins; report the disagreement.
- **Never edit generated code** (`src/voice_runtime/contract/gen/`,
  `CONTRACT_DIGEST`, `conformance/tests.json`). Change the source and run
  `mise run generate`. Never regenerate prompt or fixture audio unless the
  task says so: it is not bit-reproducible, and `gen-check` verifies it by
  checksum.
- **The contract is a promise to hosts.** Any change under
  `docs/contracts/voice-host-v1/` changes `CONTRACT_DIGEST` and needs both
  leads; make one only when the task says so, and say so in your report.
- Run every Python command through mise and uv:
  `mise exec -- uv run pytest tests/unit/…`.
- **No host names.** No host product's name, data model or rule appears in
  code, tests, fixtures, comments, commit messages or documents. Say "the
  host". The neutrality check fails the gate otherwise.
- **Never put content or secrets anywhere they can leak:** no utterance text,
  reply text, audio, pass, claim code, API key, room name, participant
  identity or host id in a log, metric attribute, span attribute, exception
  message or test snapshot. Carry content as `Content` and credentials as
  `Secret` (CONVENTIONS.md, "Content and secrets").
- **No `print`** in `src/`. Log through `logging` with a constant event name.
- **Every external call has a time limit** from §7.2 of the design, and goes
  through the `Clock` port for anything time-based. Retries live only in our
  adapters; LiveKit's own STT and TTS retries stay at zero.
- **Playback facts are truthful.** Nothing reports an item as completed
  unless its audio was played out in full; every item ends in exactly one of
  completed, cut off or dropped, reported once.
- **The worker listens only to the named person's microphone.** Never
  subscribe to another track, and never register a data, text-stream or RPC
  handler.
- **No LiveKit default is trusted.** Every `AgentServer`, `AgentSession`,
  `session.start` and room option the design names (§5.6) is set
  explicitly, to the stated value. Never rely on a default, and never set
  `LIVEKIT_DEV_MODE`, `LIVEKIT_REMOTE_EOT_URL` or `LIVEKIT_INFERENCE_*`
  (the worker refuses to start with them). The turn detector is always
  `version="v1-mini"`.
- **Playback facts come only from the audio sink's `playback_finished`,**
  one item at a time, never from `SpeechHandle`. Items are always
  interruptible.
- **Never import `openai`** (a transitive dependency of `livekit-agents`),
  `livekit.agents.llm` or LiveKit's inference model modules other than
  `TurnDetector` and `VAD`. import-linter enforces it.
- **Self-hosted only.** Nothing you add may call a service outside the
  deployment: no hosted provider, no LiveKit Cloud feature.
- **Ports come from the environment** or a free-port pick. Never hard-code a
  port, and never use 8080.

## Services and the shared machine

- `mise run test` needs no network and no services. Run it freely for the
  packages you touched.
- Integration and end-to-end tests need a LiveKit dev server and the speech
  engines. Use the ones the lead assigned to you, set their addresses
  explicitly on the command line, and never start, stop or remove a container
  or a shared service. GPU suites (`test-gpu`, `load`) run only on the
  reference machines, and only when the task says so. If a service is unavailable, **stop and report**; never
  start a substitute and never let a test pass by skipping.
- Do not run `mise run check`, `test-all` or `e2e` yourself unless the task
  says so; the lead runs them once, in the merge gate.
- `mise run check` must pass on every commit from the first scaffold task on.
  If your task adds a gate task, add it to `check` in the same commit; never
  add a placeholder to `check`.

## Definition of done

The tests of what you touched pass, and you have run them yourself:

```bash
mise exec -- uv run pytest <the test files you touched>
mise run fmt && mise run lint && mise run typecheck
```

Before you report done, answer each of these in your report, with the file
and line or the test that shows it:

1. The worker still decides nothing: no model, no tool, no phrase match, no
   rewriting of what was said or what the host sent.
2. Every external call you added has a per-attempt timeout and a total budget
   matching the design's table, and its failure has a defined, visible
   outcome (no silent fallback).
3. No content, secret, room name, participant identity or host id can reach a
   log, metric, span or exception message from your change, and the guard
   test that proves it.
4. Each new test fails when its feature is removed. Say how you checked
   (which line you broke, which test failed).
5. Playback facts stay truthful and every path that held a pass still sends
   `EndSession` before leaving the room (the machine table and the ledger's
   property tests pass).
6. No existing test or guardrail was weakened, skipped, reordered or given a
   wider tolerance, and no coverage floor or allow-list grew without the plan
   saying so. A guardrail is never satisfied by renaming or reshaping what it
   looks for: if one trips, fix the cause, or stop and say what the guardrail
   would need.
7. Every process, task or connection you start is cancelled and cleaned up
   (`async with`, `asyncio.TaskGroup`, fixtures with teardown).

Then commit with the message the task gives. **One commit per task. Do not
push.**

## Your report

End with a short report:

- what you built, file by file;
- the exact commands you ran and whether each passed;
- anything in the plan that was unclear or wrong, or that you had to decide
  yourself;
- anything you did not finish.

Say plainly if something does not work. A wrong "done" costs more than an
honest "stuck".
