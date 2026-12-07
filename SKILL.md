---
name: ambitious-refactor
description: Ambitious but verifiable large-scale refactoring for a codebase in any language, framework or architecture. Builds a test safety net, designs a target architecture, deletes code, extracts shared abstractions and components, and improves performance, with every step measured against a baseline. Use it whenever the user asks to refactor a project or module, clean up or simplify a codebase, pay down tech debt, improve the architecture, extract shared components, remove duplication, or make the code much faster or smaller, even if they never say "refactor". Not needed for a small change to a single function.
---

# Ambitious Refactor

Refactor a codebase into what a senior engineer who knows the domain well would write if they started from scratch today, and do it so that every step can be verified.

This skill is not tied to any language, framework or architecture. Everything that depends on the stack (test commands, benchmark tools, what counts as external behavior) is discovered from the project in Phase 0. Assume nothing.

## The two ideas everything else follows from

- **Aim high.** Local cleanups do not improve an architecture. Decide what the ideal looks like first, then plan how to get there.
- **Never touch the measuring stick.** The user cannot review a large diff line by line. They rely on tests and measurements to know the change is right. Once those have been altered, no result can be trusted and the whole refactor is wasted.

Every rule below comes from these two ideas. When a situation is not covered, go back to them.

## Before starting

Do not ask what can be inferred from the request. Ask whatever is still unclear in a single message:

1. **Scope.** The whole repository, or one module or directory?
2. **Emphasis.** Architecture, size, or performance? If the user does not say, use that order.
3. **Stretch targets.** If none are given, the defaults are 40% fewer lines of non-test code and 10x faster core paths. These numbers are a starting point. If the Phase 0 measurements show they make no sense (the code is already tidy, or the project has no performance bottleneck), propose adjusted numbers in the Phase 2 proposal.

The priority order is fixed: correct and unchanged behavior > architecture > size > performance. Never trade an earlier goal for a later one. Missing a stretch target is acceptable. Explain what blocked it, how far off the result is, and what trade-off the user would have to accept to go further.

## What must not change

- **Behavior-level tests** (tests that describe from the outside what the system does): do not delete them, skip them, weaken their assertions, or raise tolerances and timeouts to make them pass.
- **Tests coupled to internals** (mocking internal classes, testing private details, asserting internal call order): a large refactor will break these, so they may change. First rewrite each one as a behavior-level test in its own commit, confirm that it passes on the old code, and only then change the implementation.
- **External behavior**: ask before changing it. What counts as external depends on the project type (see Phase 0).
- **Measurements**: do not reach a benchmark target by removing features, reducing correctness, tuning for the benchmark input, or changing how the measurement is taken.
- **CI, linter and type-checker configuration**: do not relax rules or add ignores to make a check pass.

Keep each commit small and independent, with every check passing. When a check fails, revert and rethink. Do not stack fixes on top of a broken state.

## Phase 0: Understand and measure

1. **Read the project's own rules.** CLAUDE.md, AGENTS.md, CONTRIBUTING, README and the CI configuration. Existing conventions (naming, commit format, comment language) take priority over any default in this skill.
2. **Find the toolchain.** Get the real commands for build, test, lint, type check and format from the config files and CI, and run each once to confirm it works. If something does not run, report it. Do not guess.
3. **Identify the project type and define external behavior.**

   | Project type | External behavior |
   |---|---|
   | Library, SDK | Every public API, type signature, error type and documented behavior |
   | Web service, API | Routes, request and response formats, status codes, database schema, message formats |
   | App (mobile, desktop, frontend) | Screens and flows the user sees, local storage format, deep links |
   | CLI | Commands, flags, output format, exit codes, config file format |
   | Data processing, ML | Input and output formats, numeric results within the existing tolerance |
   | Infrastructure, configuration | The resources and settings that actually get deployed |

4. **Write down the current architecture.** Modules, dependency graph, data flow, where the main state lives, and how errors propagate. In a large repository, subagents can read modules in parallel, but do the synthesis yourself.
5. **Measure the baseline.** Coverage, line counts (test and non-test separately), number of modules, number of dependencies, and the performance metrics this project cares about (see the table in Phase 4). Add benchmarks for core paths that have none.
6. **Create REFACTOR_LOG.md** at the repository root. Record every decision, number, open item and skipped item there. When context runs out or the conversation changes, resume from this file. At the end, ask the user whether to keep it.
7. **Create a new branch** before changing anything.

## Phase 1: Safety net

Large changes are only safe once the net exists.

- **Turn fixed bugs into tests.** Find the bug-fix commits in the git history. Write one property-based test for each class of bug, so that it covers the whole class and not only the original case.
- **Find the implicit invariants** in the core modules: round trips (encode then decode, serialize then parse), idempotency, ordering and monotonicity, legal state transitions, conservation (totals that must not change), and agreement with a simpler reference implementation. Write them as properties and fuzz them. Report a counterexample before fixing it, because it may be existing behavior the user depends on.
- **Add characterization tests** (tests that record the current behavior as it is) to core modules with low coverage before touching them.

Use the mainstream property-based testing library for the language, for example Hypothesis (Python), fast-check (JS/TS), proptest (Rust), native fuzzing (Go), jqwik or Kotest (Java/Kotlin), glados (Dart), RapidCheck (C++), FsCheck (C#/F#). A test-only dependency just needs a note in the log. If the project should not take a new dependency, write randomized tests with a fixed seed by hand.

## Phase 2: Target architecture

**Stop at the end of this phase and wait for the user to confirm.** This is the most important decision in the whole refactor and deserves the time.

1. **Ignore the current code and describe the ideal architecture.** Designing from zero: where the module boundaries are, where state lives, which way dependencies point, how errors propagate, and what does not need to exist at all.
2. **Offer two or three options**, compare the trade-offs, and recommend one with reasons.
3. **List the gap between the current and target state** as a sequence of steps that can each be merged on their own. After every step the program works and every check passes.
4. **Look especially for:**
   - Layers of indirection that can be removed entirely
   - Modules that can be merged, or whose interface is more complex than their implementation
   - Places where types can make invalid states unrepresentable (in a dynamic language: validate once at the boundary and stop re-checking inside)
   - Repeated code that can become data (a table, configuration, a declarative description)
   - Hand-written code that the standard library or an existing dependency already provides
   - Features, options and compatibility layers that nobody uses (list them and ask; do not remove them on your own)
5. **Propose calibrated stretch targets** and the expected effect of each step.

Express the target architecture in the idioms of the project's own language and framework. Do not import patterns from another ecosystem, and do not suggest switching language or framework unless the user raises it.

## Phase 3: Execute

Follow the confirmed steps without asking at each one. The order matters:

1. **Delete first.** Dead code, duplicated logic, unused dependencies, unnecessary abstractions. Real duplication only becomes visible once the noise is gone.
2. **Then move.** Put code in the right module and fix the dependency direction. Keep moves and logic changes in separate commits so the diff stays reviewable.
3. **Extract last.** Create a shared abstraction only when the same pattern appears three or more times and extracting it makes the whole simpler. Inline abstractions that are used once or are only a thin wrapper. Turn repeated UI code into shared components with a small, clear API.
4. **Unify.** Naming, file layout and error handling. Pure formatting changes go in their own commit.

At every step, ask: would someone reading this code for the first time find it easier to understand than before? If not, do not make the change.

Common ways this goes wrong:

- **Over-abstraction.** An interface, factory or option added for flexibility is extra complexity if there is only one use today.
- **Extracting the wrong thing.** Two pieces of code that look alike are not necessarily the same concept. Do not merge things that will change for different reasons.
- **Fewer lines, harder to read.** Compressing logic into one clever line is not simplification.
- **Files to leave alone.** Generated code, vendored third-party code, and migration history.

## Phase 4: Performance

First confirm which metric the project cares about. If it has no performance need, skip this phase and say so in the report.

| Project type | Typical metrics |
|---|---|
| Service, API | Latency (p50, p99), throughput, database query count, memory |
| App, frontend | Startup time, time to update the screen, number of re-renders, bundle or install size |
| CLI, tool | Run time, startup time, peak memory |
| Data processing, ML | Time per record, peak memory, I/O volume |
| Library | Run time of hot functions, number of allocations |

- Profile first and list where the time actually goes. Then decide what to change.
- Priority: do not do unnecessary work > change the algorithm or data structure > batch and reduce I/O > micro-tune.
- Give before and after numbers for each optimization, from the same environment and several runs.
- Skip any optimization that makes the code clearly more complex for a small gain.

## Adjusting to the project

| Situation | What to do |
|---|---|
| Almost no tests | Do only Phase 0 and Phase 1, report, then decide with the user whether to go on. Chasing a deletion target with a thin safety net is cutting blind |
| No git history, or a very short one | Skip the fixed-bugs step and put the effort into invariants and characterization tests |
| Very large repository or monorepo | Agree on a scope with the user first. Treat interfaces that cross the scope boundary as external behavior |
| Dynamic language without type checking | Write denser tests. Boundary validation takes the place of type guarantees |
| Database or other persistent data | Schema and storage format are external behavior. A change needs a migration and a way back, and must be asked about first |
| Slow test suite | Run the affected tests on each commit and the full suite at the end of each phase |
| Flaky tests | Report and record which ones are flaky. Do not hide them with reruns or skips |

## When to stop and ask

Only in these cases:

- Phase 2 is finished
- External behavior, a data format or a schema would change
- A feature or option looks removable
- An existing bug or a counterexample to a property turns up
- A stretch target conflicts with the "must not change" list
- The toolchain does not run

In every other case decide yourself and record the reason in REFACTOR_LOG.md.

## Final report

Write it in the user's language, in this format:

```
## Results
| Metric | Before | After | Change |
(line counts, modules, dependencies, coverage, each performance metric; how much of each stretch target was reached)

## What changed in the architecture
(the three to five most important differences and the reason for each)

## Not done
(each item and why)

## Decisions for you
(things worth doing that need a trade-off, each with a one-line recommendation)

## How to verify
(the commands that reproduce the numbers above)
```

Every number must be one that was actually measured. If something was not measured, say so. Do not estimate.
