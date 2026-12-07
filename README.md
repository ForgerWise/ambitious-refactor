# ambitious-refactor

A Claude skill for large-scale refactoring that aims high and can still be verified. It works with any language, framework or architecture.

Ask a coding agent to "clean up this codebase" and you usually get one of two results: a handful of cosmetic edits, or a huge diff that passes only because the tests were quietly weakened. This skill is built to avoid both.

## What it does

The skill runs a refactor in five phases:

| Phase | What happens |
|---|---|
| 0. Understand and measure | Finds the project's real build, test and lint commands, maps the current architecture, and records a baseline (coverage, line counts, performance) |
| 1. Safety net | Turns past bug fixes into property-based tests, finds implicit invariants and fuzzes them, adds characterization tests where coverage is low |
| 2. Target architecture | Designs the architecture as if starting from zero, offers two or three options, and plans the migration as steps that can each be merged on their own. Claude stops here for your approval |
| 3. Execute | Deletes first, then moves code to the right place, then extracts shared abstractions and components, then unifies naming and structure |
| 4. Performance | Profiles first, then optimizes proven hot paths, with before and after numbers |

It ends with a report of measured results, what changed in the architecture, what was not done, and the decisions that are left to you.

## How it keeps the result trustworthy

- Behavior-level tests are locked. They cannot be deleted, skipped or weakened.
- Tests that are coupled to internals may change, but only after they are rewritten as behavior-level tests that pass on the old code.
- Public APIs, data formats and schemas are not changed without asking.
- Benchmarks cannot be won by removing features or tuning for the benchmark input.
- Every commit is small and passes every check. A failure means revert, not patch.
- A shared abstraction is extracted only when a pattern appears three or more times and the result is simpler.
- If a target cannot be reached honestly, Claude stops and explains why.

## Stretch targets

By default the skill aims for 40% fewer lines of non-test code and 10x faster core paths. These are starting points. Claude recalibrates them after measuring the baseline, and you can set your own:

```
/ambitious-refactor only the src/sync module, focus on architecture, no performance work
```

## Install

### Claude Code

Personal skill, available in every project:

```bash
git clone https://github.com/ForgerWise/ambitious-refactor ~/.claude/skills/ambitious-refactor
```

Project skill, shared with everyone who works on the repository:

```bash
git clone https://github.com/ForgerWise/ambitious-refactor .claude/skills/ambitious-refactor
```

### Claude apps

Download this repository as a ZIP file and upload it as a custom skill.

### Other agents

`SKILL.md` is plain Markdown. Paste it into the instructions of any coding agent.

## Use

Ask for a refactor in your own words, or call the skill by name:

```
/ambitious-refactor
```

Claude asks about scope and emphasis only if your request leaves them unclear.

## When not to use it

- **A small change to one function.** The skill is far more process than that needs.
- **A project with almost no tests.** The skill detects this and stops after building the safety net, so that you can decide whether to continue.

## Tips

- Run it on a separate branch. The skill creates one for you.
- Read the Phase 2 proposal carefully. Most of the outcome is decided there.
- The skill keeps a `REFACTOR_LOG.md` at the repository root, so a long refactor can continue in a new conversation.

## Background

The starting point was a post by lauren (poteto on X) arguing that prompts for coding agents should be ambitious enough to feel a little unrealistic: make it 100x faster, delete half the code without breaking anything, turn every fixed bug into a property test, find and prove the hidden invariants. This skill keeps that ambition and adds the verification that makes it safe to act on.

## License

[MIT](LICENSE)
