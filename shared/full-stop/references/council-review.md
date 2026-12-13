# Council review

Read from `full-stop` Stage 7, when the request asked for a council. `../../council/SKILL.md`
runs each round; this file is the loop around it.

## Before the first round

1. Confirm the change is ready to review: you have run and verified it yourself per
   `../../runtime-verification/SKILL.md`, cleaned it up in `full-stop` Stage 6, and are confident
   you would open the PR as-is right now without a council. If anything is still untested or
   unfinished, finish and verify it before spawning round 1.
2. Write the rubric as the list of categories to rate this change on, drawn from the request,
   the repository's conventions, how cleanly the change preserves codebase coherence (fitting one
   model rather than introducing competing patterns, partial migrations, or local workarounds),
   and whether a lint rule could catch recurring mistakes mechanically. Leave out numeric score
   anchors and blocking-defect thresholds; reviewers give one 1–10 rating per category with no
   overall score, and you compute each seat's score as the mean of its category ratings. When the
   change alters or removes existing behavior or data models, state `full-stop`'s legacy
   compatibility policy in the brief's fixed constraints so reviewers do not penalize deleting old
   code paths or skipping adapters on incompatible data models.
   - Every seat in a round receives the same rubric (and the same rubric applies to compared
     products).
   - Follow `../../council/SKILL.md`'s rubric-stability rule across rounds: keep the rubric
     unchanged unless a major refactor or redesign eliminates a category or replaces an
     architectural boundary (never to soften criteria, drop a user requirement, or remove a
     low-scoring category), and record every rubric edit and the refactor that caused it in the
     round's trajectory check and in the final handoff.
3. Take the settings from the request: the target score (9 if none was given), the round cap (5,
   or the count given, or none for "unlimited"), and the comparisons.

## Each round

1. Run one review round with the `council` skill, passing the rubric, the things to compare
   with, and the target's number of decimal places (one for 9 or 9.5, two for 9.75). The target
   itself stays out of the brief. If runtime errors leave fewer than two seats with answers or a
   seat omits a category rating, treat the round as **incomplete** and stop to report the
   unavailable seats or missing ratings to the user rather than treating missing evidence as a
   design failure. Never continue on a single seat or apply its findings to "make progress" while
   waiting on quota or retries; acting on one model alone warps the diff toward that seat's
   priorities and triggers tunnel vision before another model can counterbalance it.
2. **Passed** when every seat's mean score across categories is at or above the target, every
   material bug that held up is fixed (leaving aside only documented design tradeoffs where the
   cure would cost more complexity and failure surface than the risk warrants), and, with a
   comparison, every seat's mean for ours is above its mean for each thing compared. Go back to
   `full-stop` Stage 8.
3. Otherwise read each seat's review for its defects and its architectural read (shared root
   causes, components with large bug surface area, and suggested refactors). The goal is a clean,
   coherent, mergeable PR with solid long-term architecture and no compromises on the work the
   user requested. A favorable or uncritical review from one seat does not validate the current
   architecture or cancel out substantiated criticism from another. If even one seat flags serious
   defects or architectural flaws that hold up, step back and reassess the design on its merits
   rather than treating the lenient seat as validation.
   - **Check trajectory and size the move before editing.** Write a short trajectory note in
     thread output listing each seat's mean score (and weakest categories) across rounds so far,
     the change from the previous round, the gap from the lowest seat to the target, and the
     rounds left in the budget. Do not assume closing a short list of findings will jump the score
     to the target: expect normal fixes to add at most **1 point** per round, with larger leaps
     coming only from a cleaner architecture. Match the scope of your changes to the gap and
     trajectory:
     - Small gap (around 1 point or less, near the target): targeted fixes and polish without
       churning sound structure.
     - Medium gap (roughly 1 to 2 points): fix shared root causes and refactor leaky components
       rather than patching individual symptoms.
     - Large gap (more than 2 points), or a trajectory that will not converge before the round
       budget runs out: stop relying on incremental patches and reevaluate your approach now. Make
       a sweeping structural move, pursue a cleaner underlying model, even an unconventional one,
       that collapses complexity and bug surface area (without inventing speculative
       abstractions), or take the problem back to a design round.
     State the planned move (incremental fix, structural refactor, redesign, or escalate) and any
     rubric category retired or replaced by a refactor before editing.
   - **Fix structurally by simplifying.** When reviewers report bugs or technical problems, weigh
     their architectural diagnosis and suggested refactors alongside the defects. Suggested
     refactors are recommendations to evaluate on their merits, not mandatory orders. Identify
     shared root causes and adjacent bugs, determine why they exist, and step back to consider the
     big picture. Eliminate the condition that makes a bug class possible by removing unnecessary
     states, duplicate stores, independent owners, competing models, or partial transitions rather
     than wrapping the same complexity in extra locks, fences, ledgers, or defensive layers. Every
     mechanism added to guard one edge case brings its own failure surface; when repeated findings
     come from the same component or from hardening added in earlier rounds, simplify the boundary
     or delete that machinery instead of layering more guards on top.
   - **Push back on scope creep and disproportionate hardening.** Editing and refactoring code
     within the requested feature, and related existing code needed to reach a clean architecture
     for it, is in bounds. Adding new features, modifying unrelated components, expanding beyond
     the user's original request, or fixing pre-existing bugs in adjacent components unrelated to
     this change is strictly disallowed. Where you disagree with a finding, where a reviewer asks
     for unrequested features, configuration, or speculative abstractions, or where a technically
     real edge case carries too little practical risk to justify the complexity and failure surface
     of fixing it (including over-defensive handling for one-time migrations), decline it in a line.
     Carry declined items into the next round's brief for out-of-scope requests and explicit design
     tradeoffs (including accepted low-impact edge cases with the reason), never to wave away
     material defects or shut down architectural critique. When you find a real bug or potential
     improvement outside the PR's scope, leave it out of the PR and list it in the final response
     to the user so they can choose whether to address it later.
4. When a reviewer proposes a lint rule, add it only when the repository's existing linter or test
   framework can enforce an in-scope invariant cleanly and distinguish the violating case from a
   valid neighbor without brittle custom config. A reviewer suggestion alone is not a reason to
   add a rule; leave it out, or take it back out, when it adds noise or gets in the way.
5. With a comparison, read what the reviewers preferred about the other products. Those reasons
   say what to improve next better than the scores do.
6. Size the fixes. Small or tightly coupled fixes you make yourself. Larger, cleanly separable
   fixes go to a builder, briefed as in `full-stop` Stage 4: every piece of context it needs, and
   exactly what you want, so it has no design to invent.
7. Check the fixes the way `full-stop` Stage 5 does, then commit. Commits made between rounds
   should be `fix` or `chore`. If you are about to write `feat`, stop and ask whether the
   council has talked you into a feature nobody requested.
8. Run the next round.

## When it will not pass

Stop when you reach the round cap, or sooner when rounds have stopped moving the scores and you
are only trading one finding for another. Running out of rounds is not a pass. If the user later
grants more rounds after a stop, treat that grant as a new explicit cap ("another round" means one
round, not `unlimited`). Stopping and asking the user is expensive, so first work out why the
rounds stalled: if the findings that will not close come from the approach itself, a different
approach is usually worth trying before you hand the change back. Then choose:

- **Redesign.** Take the findings that would not close back to a design round, as `full-stop`
  Stage 2 does, adding the approach you tried and what kept going wrong with it. Rebuild from
  Stage 3 and resume the review rounds within the requested round budget (do not silently double
  an explicit round cap; with `unlimited`, keep going until progress stalls).
- **Redesign only the contested part**, when the reviewers accept most of the change and split on
  one piece. Keep both versions as stacked PRs:
  1. Put the part nobody disputes on its own branch, verify it, and open it as the base PR.
  2. Put the current version of the contested part on a branch cut from that base, and open it
     as a PR against the base, clearly marked as a comparison candidate (not ready to merge).
  3. Hold a design round on the contested part alone.
  4. Launch a new top-level thread with `t3_thread_launch`, on the same model as this thread,
     with `workspaceStrategy` set to a new worktree whose `baseRef` is the base branch and
     `startFromOrigin: false`. Its message is the new design for the contested part and the
     request to build it full stop, as a competing PR against the base marked as a comparison
     candidate.
  5. Link every PR you opened to its thread with `link_pull_requests`. When the base branch
     changes, `t3_worktree_restack` rebases the branches stacked on it.

  The result is one base PR with two competing PRs on top. Hand all three to the user to pick;
  do not merge either competitor.
- **Hand it back** when the stall is not about the approach (the request is unclear, the
  reviewers want something it never asked for, or what is left is a choice only the user can
  make), or when a redesign has also failed to pass. Present the current architecture and what was
  built, render the score-trajectory chart below if two or more rounds ran, note any rubric
  changes, summarize each remaining open disagreement from both sides (without a round-by-round
  tally of resolved findings), and ask the user. `full-send` does not merge a change whose council
  did not pass.

## Handoff chart

Whenever a council ran for two or more rounds (whether it passed or was handed back), include a
score-over-time chart in the final handoff using `html_preview` followed by `html_render`. Plot
each seat's mean score per round alongside the target line, and annotate turning points: major
refactors, redesigns, and any round where the rubric changed. Let the chart carry the
round-by-round trajectory visually; keep the written handoff focused on the final architecture and
what was built rather than a tally of review rounds, scores, and per-round fixes.
