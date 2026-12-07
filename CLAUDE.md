# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**Symphact** — capability-based actor runtime for .NET, co-designed with the Cognitive Fabric Processing Unit (CFPU). Today a reference runtime on any .NET host; long-term CFPU goal: each core schedules multiple isolated actors, communicating through hardware mailboxes. Apache-2.0.

Version: **0.5 (pre-alpha)** — the actor core (mailbox / ref / actor / system), supervision (M0.3), scheduler API with per-actor parallelism (M0.4 — `IScheduler`, `TInlineScheduler`, `TDedicatedThreadScheduler`), and persistence BCL-only slices (M0.5 — `IJournal` + `TInMemoryJournal`, `ISnapshotStore` + `TInMemorySnapshotStore`) are complete. Content-addressed persistence (`TCasJournal`, `TCasSnapshotStore`) and distribution are next milestones.

Sister repo: [`FenySoft/CLI-CPU`](https://github.com/FenySoft/CLI-CPU) (CFPU hardware, CERN-OHL-S). OS → HW feedback flows via `docs/osreq-to-cfpu/` and the `osreq-for-cfpu` issue template.

## Administration Scale

Before planning or changing architecture, read [`docs/Admin Scale/Admin Scale-hu.md`](docs/Admin%20Scale/Admin%20Scale-hu.md) and the relevant scale document, especially [async messaging and Hot Code Swapping](docs/Admin%20Scale/Actor%20Messaging%20and%20Hot%20Code%20Swapping-hu.md). Actor-to-actor communication is asynchronous mailbox messaging; one core may schedule multiple actors. The .NET reference runtime's one-thread-per-actor scheduler is not the target hardware model. The roadmap, trust model, accepted ADRs, OSREQs, code and tests remain the sources of implementation truth. Keep the .NET reference runtime distinct from CFPU guarantees; mark unapproved future capability/security claims as proposals. The Scale does not supersede an ADR.

## Build / test commands

```bash
# full build
dotnet build Symphact.sln -c Debug

# run all tests
dotnet test

# run a single test class
dotnet test --filter "FullyQualifiedName~TMailboxTests"

# run a single test method
dotnet test --filter "FullyQualifiedName~TMailboxTests.Post_ConcurrentWritesAreThreadSafe"

# incremental build (once restored)
dotnet build Symphact.sln -c Debug --no-restore
```

CI runs on ubuntu / windows / macos against **.NET 10 SDK** (`.github/workflows/ci.yml`).
`Directory.Build.props` sets `TreatWarningsAsErrors=true` + `GenerateDocumentationFile=true` for the whole solution — all warnings are build-breaking, and all public members need XML docs.

## Architecture

Actor-to-actor communication is asynchronous mailbox messaging. The long-term hardware mapping is N:M: a core schedules several isolated actors; do not assume one actor per core. The .NET thread-per-actor scheduler is only a reference mode. Read the Admin Scale cross-cut document for async send, backpressure and Hot Code Swapping goals.

Three primitives form the core; understanding their contracts is enough to navigate the codebase:

1. **`IMailbox` / `TMailbox`** (`src/Symphact.Core/IMailbox.cs`, `TMailbox.cs`)
   FIFO mailbox with `Post` / `TryReceive`. `TMailbox` is the in-memory reference impl on `ConcurrentQueue<object>` (lock-free MPMC). Designed so a future `TMmioMailbox` against CFPU hardware FIFO can drop in without API changes — keep the interface narrow and thread-safe.

2. **`TActorRef`** (`src/Symphact.Core/TActorRef.cs`)
   `readonly record struct TActorRef(int SlotIndex)` — value-type capability token. `default` is invalid (`IsValid=false`, `TActorRef.Invalid`). Equality/hash by `SlotIndex`. The `SlotIndex` is an opaque CST (Capability Slot Table) index — the hardware resolves it at runtime to core-id + mailbox offset + permissions. Software must not interpret or construct SlotIndex values directly.

3. **`TActor<TState>` + `TActorSystem`** (`src/Symphact.Core/TActor.cs`, `TActorSystem.cs`)
   - `TActor<TState>` abstract: `Init()` returns initial state; `Handle(state, msg)` returns new state. Handlers must be side-effect-free — the only legitimate "side-effect" (sending messages) will arrive via a future context parameter.
   - `TActorSystem` is the runtime: `Spawn<TActorType, TState>()` → `TActorRef`; `Send(ref, msg)` enqueues; `Drain()` processes every mailbox in rounds until empty (legacy single-threaded mode); `QuiesceAsync(timeout)` delegates to the attached scheduler (M0.4); `GetState<T>(ref)` is diagnostics-only (in a real system state is private).

4. **`IScheduler` + `TInlineScheduler` / `TDedicatedThreadScheduler`** (`src/Symphact.Core/IScheduler.cs`, `TInlineScheduler.cs`, `TDedicatedThreadScheduler.cs`) — M0.4
   - `IScheduler` decouples actor execution from the system: `Send` posts then `Signal`s the scheduler; the scheduler decides when (and on which thread) to call back via `ISchedulerHost.RunOneSlice`.
   - `TInlineScheduler` is the synchronous, single-threaded reference impl — Drain-mode-equivalent.
   - `TDedicatedThreadScheduler` allocates one OS thread per actor for reference parallelism, default cap **1000 actors** (configurable via ctor); it does not simulate the CFPU target scheduler. One CFPU core may schedule multiple actors.
   - Multi-core scheduling and supervision are integrated; per-actor FIFO is preserved on every scheduler. Persistence and distribution are deferred milestones.

### Design invariants (do not violate without an architecture discussion)

- **No shared memory between actors.** State lives inside the actor; messages are immutable objects crossing mailboxes.
- **Let it crash.** Defensive error handling is an anti-pattern here; the model is supervision.
- **Location transparency.** `TActorRef` must not leak whether the target is local, remote, or on another chip.
- **Determinism (per-actor).** Each actor sees its messages in deterministic FIFO order. Under multi-threaded schedulers (e.g. `TDedicatedThreadScheduler`) the *global* interleaving across actors is non-deterministic — tests must assert end-state, not cross-actor ordering. The single-threaded `TInlineScheduler` (and `Drain`) preserve the original strict ordering.
- **Single-threaded actor handler.** A given actor's `Handle` runs on at most one thread at any time; the scheduler enforces this. `TDedicatedThreadScheduler` trivially holds it (one thread per actor); future multi-worker schedulers must use a per-actor `Interlocked.CompareExchange` running flag.
- **Capability = reference.** Holding a `TActorRef` is the authorization to send; there is no ambient actor lookup.

### Project layout

```
src/Symphact.Core/              runtime + HAL interfaces (IScheduler, IMailboxSignal, supervision, ...)
src/Symphact.Platform.DotNet/   .NET reference platform (ConcurrentQueue mailbox, AutoResetEvent signal)
src/Symphact.Platform.Cfpu/     CLI-CPU simulator bridge (stub — awaiting F4 multi-core)
src/Symphact.Persistence/       IJournal, ISnapshotStore + BCL-only in-memory reference impls
tests/Symphact.Core.Tests/      xUnit, mirrors src/ structure (scheduler + concurrency + stress)
tests/Symphact.Platform.DotNet.Tests/  TMailbox + TDotNetMailboxSignal tests
tests/Symphact.Persistence.Tests/      TInMemoryJournal + TInMemorySnapshotStore tests
samples/CounterActor/           minimal runnable end-to-end demo (Increment / Decrement / Query)
docs/osreq-to-cfpu/             OS→HW requirements feeding CLI-CPU
.github/workflows/ci.yml        multi-OS build+test
Directory.Build.props           net10.0, warnings-as-errors, docs on
```

## TDD is enforced (not optional here)

`CONTRIBUTING.md` mandates test-first. Concretely this means: **do not add/modify runtime code in `src/Symphact.Core/` without a corresponding failing test first in `tests/Symphact.Core.Tests/`.** Exceptions are limited to `.csproj`, docs, workflow files. An assertion-free test counts as no test.

If you touch existing untested code, add the tests before modifying.

## Conventions (project-specific reminders)

Most global conventions (naming `T/I/A/F`, bilingual XML docs, blank lines around control structures, commit prefix types) are listed in the user's global `~/.claude/CLAUDE.md` and this repo's `CONTRIBUTING.md`. Project-specific notes:

- **`TreatWarningsAsErrors=true`** is repo-wide — a missing XML doc on a public member of a `src/` library project fails the build (`CS1591` is **not** suppressed for the public API; `Directory.Build.props` carries no `NoWarn` for it). Test and sample projects opt out via `GenerateDocumentationFile=false`, so the rule is: document every public member of the runtime libraries.
- **Actor-specific rule:** there is currently no `ActorContext` — handlers receive `(state, message)` only. Do not sneak in cross-actor calls via captured fields; wait for the context parameter to be introduced as a deliberate API step.
- **`TActorSystem.GetState` is test-only.** Production code must not read another actor's state directly — use a message round-trip.
- **Every new runtime type belongs behind an interface if it has a hardware-backed future variant** (mailbox is the template: `IMailbox` + `TMailbox`). This keeps the CFPU drop-in path clean.
