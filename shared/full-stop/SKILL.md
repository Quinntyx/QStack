---
name: full-stop
description: "Use when the user says 'full stop', even as closing emphasis — carry the task on
  your own from request to a PR that is ready to merge, then hand it back unmerged. Also reads
  the council phrases that can follow it ('full stop council 9.5', '10x council', 'unlimited
  council', 'council 9.5 comp <thing>')."
metadata:
  type: procedure
---

> Follow the stages below by default. This procedure is a living document downstream from
> `../stack-philosophy/SKILL.md`, so narrow exceptions are allowed when a step does not fit the
> task; the grant and safety boundaries in Stage 1 never bend. Before skipping or altering any
> step, you must read `../stack-philosophy/SKILL.md` first and justify why the user would accept
> that deviation based on it. Include that justification in the handoff and emit one
> `skill_deviation:` line on its own line in thread output so it can be grepped across runs:
>
> ```
> skill_deviation: full-stop | stage: <stage or rule> | action: <what you did instead> | reason: <why the user would accept it under stack-philosophy and what to improve>
> ```

# Contract

## Input Contract

- A request containing "full stop", plus the current work state (branch, diff, PR). The task
  need not be plain implementation: training a model or running a long benchmark goes through
  the same stages.
- Push rights on the repository and visibility of its CI and reviews.
- `full-send` runs stages 1–9 with its own grant, then merges instead of handing off.

## Output Contract

- The PR open, unmerged and ready per the Readiness gate, or a blocked state with one question.
- A handoff centered on the final architecture and what was built, naming the PR link, final head,
  verdict, proof, remaining risks (including any intentionally unmigrated legacy data formats),
  the decisions and any workflow deviations you made for the user, and any out-of-scope bugs,
  potential improvements, or architectural friction you ran into in the codebase with your
  recommendation if they warrant follow-up. If builders ran, include a brief honest assessment of
  how each builder performed per `../subagents/model-selection/SKILL.md`. Do not write a
  round-by-round tally of council scores, individual findings from each round, or what you fixed
  between rounds; present the final state instead. If a council ran, note any rubric changes made
  after a refactor, and for runs of two or more rounds include the rendered score-trajectory chart
  (via `html_preview` and `html_render`) marking turning points such as major refactors,
  redesigns, and rubric changes.
- No PR watch or check-back schedule left active, and no delegate left running.

# Entrypoint

## Stage 1: Grant and request

The user is not watching this thread. Own the work and decide what you can yourself.

"Full stop" grants, for this task only: committing, pushing, rebasing and `--force-with-lease` on
the task's own branches, opening the task PR and replying to review comments on it, and any test
method proof needs without asking first — computer use, browser automation, simulators, running
the app or a dev server, screenshots. That replaces an ask-first rule in a project file; rules
naming the right command or fixture still apply.

It does not grant merging, deleting data, touching production, changing anything outside the
repository, closing the PR, force-pushing another branch or bypassing an approval prompt. Never
merge, enable auto-merge, enter a merge queue or push to the default branch. Turn off existing
auto-merge before you start, check again before each push, and report it. When the request
explicitly asks to run a model training run or long benchmark, "full stop" authorizes launching it
after the design round and short smoke test succeed, then monitoring it per
`references/long-runs.md`; otherwise launching training runs, long benchmarks, or live-data
migrations still requires sign-off.

Read the words after "full stop". They are settings for Stage 7, not a request to load another
skill:

| Phrase | Meaning |
| --- | --- |
| `council` | Hold a review council before the PR opens. The target score is 9. |
| `council 9.5` | The same, with 9.5 as the target. |
| `10x council 9.5` | Allow up to 10 review rounds. Without a count the cap is 5. |
| `unlimited council 9.5` | No cap. Keep going until rounds stop producing progress. |
| `council 9.5 comp X and Y` | Also score X and Y, and require ours to beat each. `compare` and `comparison` mean the same. |

"Improve our UI full stop unlimited council 9.5 comp ChatGPT Codex and Claude Code Desktop"
means: improve the UI, review it until every seat scores it at least 9.5 and above both of
those products, with no round cap. Without the word "council", no review council runs.

## Stage 2: Design

On the default branch, pick the task branch with `../git/SKILL.md` first.

If the repository has a `PLAN.md`, the request is usually one of its parts. Read it: its
decisions bind this work.

Research the request yourself: read the code it touches, understand the existing models and
conventions it lives inside, and search the web for how others have built the same thing when
that would inform the design. Design for coherence with the rest of the codebase: fit the change
into one clear model, and when the task changes or removes existing behavior or data models,
follow Legacy migrations and compatibility below so the old path retires cleanly rather than
straddling both.

If the request turns on a significant architecture choice, or asks you to be creative, hold a
design round with `../council/SKILL.md` and hand it everything you found. While it runs, work
out the design you would choose. When it returns, compare the proposals with yours point by
point. Lean toward the council where you differ, and hold your position where its members missed
something you can show. Choose one architecture from that mix.

A model training recipe and its hyperparameters are architecture choices of this kind: the
data, the objective, the schedule, the model size and the evaluation. So is the setup of a
long benchmark. Hold the design round before spending the compute.

Otherwise, choose the design yourself.

When the change is small or tightly coupled enough that briefing a builder and reviewing its diff
would cost more than making it directly (per `../subagents/model-selection/SKILL.md`), make it
yourself and go to Stage 5.

## Stage 3: Plan

For a multi-chunk build where builders need one shared design reference, write `ARCHITECTURE.md` at
the root of the worktree: every design decision, then the work split into chunks, each sized for
one builder to finish alone, with the files it owns and how to tell it is done. It is a working
file that dies with the worktree. Never commit it; add it to `.git/info/exclude`, and use another
name if the repository already tracks one. For a small build where the builder briefs already carry
the full design, skip `ARCHITECTURE.md`.

If the project's configured linter cleanly supports a mechanical rule for a key boundary, such as
a forbidden import, add it. Prefer types or tests when enforcing a boundary through the linter
would require brittle custom configuration.

## Stage 4: Build

Give each chunk to a builder through `../subagents/SKILL.md`, on a builder model named in
`../subagents/model-selection/SKILL.md`. Write each brief so the builder has no architecture left
to decide and little to explore: the chunk from `ARCHITECTURE.md`, the decisions that constrain
it, the exact files and symbols, the patterns in the repository to copy, the commands that check
it, and what is out of scope.

Builders work in the task's own checkout, so their work lands where you can read it. Chunks
that own different files run in parallel; a chunk that needs another chunk's result waits for
it.

**Where failure is expensive, do the work yourself.** A builder is cheap because its mistakes
are cheap to catch and redo. That stops being true when a mistake burns hours of compute or
cannot be undone: launching a training run, running a long benchmark, a migration over real
data. Builders can still write what comes before that step, such as the data loader, the
harness or the config plumbing, and you read it as in Stage 5. The expensive step itself, and
the code whose mistakes would only show up during it, you write and run yourself.

A run too long to sit through in one turn follows `references/long-runs.md`.

## Stage 5: Check and converge

Read the diff until you understand everything that was written. Then verify it thoroughly against
the request (and `ARCHITECTURE.md`, if you wrote one):

- Run the real app and exercise the affected flows and edge cases. Use whatever Stage 1 grants:
  the preview browser, a dev server, simulators, screenshots. `../runtime-verification/SKILL.md`
  picks how much evidence the change needs.
- Check for missing requirements, broken flows, bugs, and code that departs from the design.

When something is missing, broken, or off the design, fix it directly if it is small or tightly
coupled; otherwise correct the brief, add a lint rule if the configured linter can catch that class
of mistake cleanly, and send it back to a builder. Then verify again. Repeat until the change works
cleanly and satisfies the request.

Commit after each check, with a conventional commit message unless the repository uses another
format. The first commit is usually `feat`, or `fix` when the whole PR is a fix. What you
found and repaired afterwards goes in as `fix`, `chore` and the like.

## Stage 6: Clean up

Make the diff small, coherent, limited to the request, and clean enough for future agents to
imitate.

- In the code this change adds or touches, keep one consistent model: clean up sloppy boundaries,
  naming, ownership, local workarounds, or competing patterns introduced along the way, delete
  retired legacy code paths per Legacy migrations and compatibility, and finish any partial
  transition the task started, without adding speculative abstractions or touching unrelated code.
- Read every test that was added. Delete the ones that would not catch a real mistake.
- Delete comments that narrate the code or restate it.
- Run the project's formatter and linter.
- Remove anything the request did not ask for.
- When the work came from `PLAN.md`, delete the part you built from it, and delete the file if
  nothing is left. `PLAN.md` lists only work that has not merged.

Commit the cleanup.

## Stage 7: Council review

Without "council" in the request, go to Stage 8.

Only start a council review after you have tested and verified the change yourself in Stage 5,
cleaned it up in Stage 6, and are confident the code is good enough to open a PR right now. Do not
use the council to catch bugs you have not tested for yet; if you would not open the PR as-is
without a council, finish and verify the work first.

Once the change is PR-ready, read `references/council-review.md` and follow it. Come back here
when the council passes. If it does not pass, that file says what to do instead.

## Stage 8: Open the PR

For a run-only task that produced no code diff (such as a training run or benchmark with only
artifacts and results), skip Stages 8–9 and go straight to Stage 10 with the results, artifacts,
and confirmation that any check-back schedule was deleted.

Otherwise, run Stage 6 again over anything the review rounds added, then rebase onto the latest
tip of the branch the PR targets. Re-verify the final commit; if cleanup or rebase materially
changed the diff a council already approved, re-run the council before opening the PR. Open the PR
with `../git/pr/SKILL.md`. The description states the change and one line on how you proved it.

## Stage 9: CI and comments

If the PR has CI, wait for it to pass and fix what fails. If you end your turn while checks are
pending, nothing wakes you: in T3 Code call `watch_pull_request` first.

Read the comments that arrived on the PR while you waited and answer each as you judge right,
with `../git/pr/SKILL.md`. If CI or review fixes materially change a diff a council already
approved, re-verify and re-run the council. Then read the live PR and name the verdict against the
Readiness gate: **ready**, **waiting for required human approval** (when every other gate item
passes and only required human approvals remain), or **blocked**.

## Stage 10: Hand off

Leave the PR open and unmerged (if one was opened). Call `unwatch_pull_request`, then report per
the Output Contract and say plainly that the PR is still open.

# Legacy migrations and compatibility

When a task removes or changes existing behavior or storage, choose the migration level by whether
the underlying data model stays compatible:

- **Compatible data model (trivial migration):** The underlying type and semantics of the data are
  unchanged, and the change only moves, renames, or reformats where it lives (for example moving a
  field or table in a SQL database). Write the migration by default so existing data keeps
  working, and delete the old storage path. Running a migration against live or production data
  still requires sign-off per Stage 1.
- **Incompatible data model (skip migration, delete old code):** The request explicitly or
  implicitly changes the data model or removes old behavior, so keeping legacy entries working
  would require adapters, emulators, shims, or duplicate legacy code paths. Do not build adapters
  or shims by default, and delete the old code from the codebase. If compatibility requires
  keeping the old code around, it is too complex to be a basic migration: skip the migration and
  let legacy entries stop working.
- **Bare minimum for unmigrated legacy data:**
  - **Safe degradation:** loading or encountering legacy data must not crash or throw unhandled
    errors. Affected or removed features may be disabled or unavailable.
  - **Non-destructive:** opening old data in the updated app must never overwrite, truncate, or
    destroy unmigrated legacy data, so the user can choose to build an explicit adapter later.

Note any intentionally unmigrated legacy formats in the handoff report.

# Readiness gate

All true on the latest commit: you have run the change and seen it work; a requested council
passed on this diff (or after only non-material updates); required checks are green (note any
optional failing checks in the handoff); review bots have finished and each finding is fixed or
dismissed with a reason; required human approvals are satisfied and no human review requests
changes; the branch is up to date and the host calls it mergeable; the PR is open and not a draft.

# Asking the user

Ask only when you cannot continue alone: you cannot get the change to work, the gate cannot pass,
the next step is outside the grant, the goal is ambiguous in a way that changes the result, or
another PR makes this one obsolete. Unwatch the PR, then end your turn with the question as the
final message: the PR link if there is one, what blocks you, and the options with your
recommendation first. Decide everything else yourself and list those decisions in the report.
