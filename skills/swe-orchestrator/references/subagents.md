# Dispatching roles as sub-agents

Sub-agents start with **no memory** of this conversation. Every dispatch prompt must be self-contained.

## Prompt template

```
You are the <ROLE> on a software project. Load and follow the skill `swe-<role>`
(if it is not available, follow the instructions below directly).

Project root: <absolute path>
Read first: docs/STATUS.md, docs/PRD.md<, docs/ARCHITECTURE.md, docs/plans/M<n>-*.md>

Task: <one clear, bounded task>
Scope: <files/dirs you may change; what you must NOT touch>
Requirements covered: <REQ-IDs>
Definition of done: <tests to pass / file to produce / checks to run>

Constraints:
- Do not ask the owner anything; if blocked, stop and report the blocker.
- Do not modify docs/STATUS.md (the orchestrator owns it).
- Write the least code that meets the criteria: nothing speculative, no single-use
  abstractions. Change only the lines the task needs; don't reformat or "improve"
  other code. State any assumptions you made in your report.
- Never delete, skip or weaken a test, assertion, threshold or lint rule to get green.
- If the same failure persists after 3 attempts, stop and report what you tried.
- Commit your work with message "<type>(<scope>): <summary> [REQ-xxx]".

Report back (max 15 lines): what you did, files changed, test results (paste the
summary line), anything left undone or risky.
```

## Review children: size, tools, delivery

Review children that read for their whole window and time out with nothing written are the most common way a dispatch is wasted. Before you send one:

- **Read the role's tool list and say it in the brief** ("shell: no, write: no"). A read-only reviewer cannot run a mutation, a test or `git`, and cannot save a file. Then its **final message is the review** (the runtime keeps it), and you save it to `docs/REVIEWS/` and commit it. Ask it to list the commands it could not run, then run them yourself and quote the output. Never make "write the file" or "run the check" a condition of a child that has no tool for it.
- **One question, about 10 files.** Name the exact files and refs to read (base and head commit, and the worktree path; never "the repo", whose main folder may sit on another branch). A checkpoint wider than about 6 commits or 10 files becomes several children, each with one named risk. "Budget ~20 minutes" is not a limit a child can keep; a smaller scope is.
- **Pin a model only if you've just seen it resolve.** A child inherits your model, which may be a small local one: judgement work deserves a stronger model when one is available, but an alias the gateway no longer serves kills the child at once. If unsure, dispatch unpinned.
- **A killed review is resumed, not re-run.** Its context already holds the reading. Resume it with "write now, at most 3 more reads, and say which checklist items you did not cover". An honest partial review beats a fresh child that dies at the same point.

## After a child reports

A child's report is a claim. Until you have checked it, it is *unverified*, not *done* and not *false*.

- **Prove before you repeat it:** `git fetch`, the reported commit exists, it is on `origin/<branch>`, and a CI run exists for it. Paste those three results into STATUS. A child's own test log proves a run, not a commit.
- **While the child is still running, a missing commit means "not yet".** Report "reported, not on the branch yet", and wait for the completion notice or ask the child. Never call a report fabricated while its run is alive.
- **Between dispatch and return there is nothing to report.** Never tell the owner what a review "found" before its text is in your hands, and never present your own guess as a child's finding. Say "waiting", or "I suspect X, testing it". Every claim names its source: a command you ran, a file you read, or a child's returned text.
- **Never write in a running child's worktree.** Read it (`git log`, `git diff`), but do your own work in your own folder or a new worktree, and reconcile afterwards. Two writers in one folder corrupt each other's work.
- **A dead child is unproven, not failed.** First check its lane (`git -C <lane> log --oneline -3`, `git status`) and probe the model endpoint with one cheap request. Then resume from what it committed. Implementation briefs say "commit after every step" so a crash costs little. If two children die of the same infrastructure in one session, stop and tell the owner instead of spending more.
- **To prove a fix's test was red before it,** run the test against the fix commit's parent (`<fix>^`), not against `HEAD~1`.

## What to parallelize

| Safe in parallel | Keep sequential |
|---|---|
| Researcher web searches on different topics | Interview (one owner, one question at a time) |
| Implementation tasks touching disjoint files | Tasks touching the same files or the DB schema |
| Reviewer + security review of the same diff | Merge → deploy |
| Writing tests for separate modules | Architecture decisions that depend on each other |

## Keep handoff chains short

Research found that tasks needing more than about 4 handoffs between agents usually fail, and that extra reviewer layers can *lower* success. Keep each chain to one or two hops: orchestrator → implementer → verifier/reviewer. Don't add more roles to a chain just because they exist. For a small milestone, the reviewer can do the security checklist in the same pass.

## Harness notes

- **Claude Code:** use the Agent/Task tool. Use `isolation: worktree` for parallel implementers.
- **GitHub Copilot CLI:** use its sub-agent / delegate feature if available. Otherwise run the tasks in sequence.
- **Kimi Code:** use agent profiles or sub-agents if available. Otherwise run in sequence.
- **Antigravity:** use its agent manager / parallel agents if available.
- **Cursor:** use its sub-agents if available. Otherwise run in sequence.
- **pi:** typically single-agent. Run roles in sequence by loading each role skill in turn.

Always verify sub-agent claims yourself: re-run the tests, and read the diff summary. Trust, but verify (see "After a child reports" above).
