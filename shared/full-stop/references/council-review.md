# Council review

Read from `full-stop` Stage 7, when the request asked for a council. `../../council/SKILL.md`
runs each round; this file is the loop around it.

## Before the first round

1. Confirm the change is ready to review: you have run and verified it yourself per
   `../../runtime-verification/SKILL.md`, cleaned it up in `full-stop` Stage 6, and are confident
   you would open the PR as-is right now without a council. If anything is still untested or
   unfinished, finish and verify it before spawning round 1.
2. Write the rubric: what a good version of this change looks like in this repository, from what
   you have learned about its conventions, its users and the request, how cleanly it preserves
   codebase coherence (fitting one model rather than introducing competing patterns, partial
   migrations, or local workarounds), and whether a lint rule could catch any of its mistakes
   mechanically. Describe the quality criteria and what counts as a defect; leave the 1–10 score
   anchors to `council`. Keep the same rubric for every round.
3. Take the settings from the request: the target score (9 if none was given), the round cap (5,
   or the count given, or none for "unlimited"), and the comparisons.

## Each round

1. Run one review round with the `council` skill, passing the rubric, the things to compare
   with, and the target's number of decimal places (one for 9 or 9.5, two for 9.75). The target
   itself stays out of the brief. If runtime errors leave fewer than two seats with answers or a
   seat omits a requested score, treat the round as **incomplete** and stop to report the
   unavailable seats or missing scores to the user rather than treating missing evidence as a
   design failure.
2. **Passed** when every seat scores at or above the target, every bug found that held up
   is fixed, and, with a comparison, every seat scores ours above each thing compared. Go
   back to `full-stop` Stage 8.
3. Otherwise read each seat's review for what kept its score down. The goal is a clean, coherent,
   mergeable PR with solid long-term architecture and no compromises on the work the user
   requested. A favorable or uncritical review from one seat does not validate the current
   architecture or cancel out substantiated criticism from another. If even one seat flags serious
   defects or architectural flaws that hold up, step back and reassess the design on its merits
   rather than treating the lenient seat as validation.
   - **Fix structurally.** When reviewers report bugs or technical problems, especially major
     blockers, identify the root cause and adjacent bugs, determine why they exist, and step back
     to consider the big picture. Where possible, refactor the code so the entire class of issue
     becomes structurally impossible instead of patching individual cases, and unify competing
     patterns or partial transitions the change introduced. If findings expose many edge cases or
     bugs coming from the same component, treat that as signal that the component is architected
     wrong and refactor as much of it as needed for a better architecture.
   - **Push back on feature-level scope creep.** Editing and refactoring code within the requested
     feature, and related existing code needed to reach a clean architecture for it, is in bounds.
     Adding new features, modifying unrelated components, expanding beyond the user's original
     request, or fixing pre-existing bugs in adjacent components unrelated to this change is
     strictly disallowed. Where you disagree with a finding, or where a reviewer asks for
     unrequested features, configuration, or speculative abstractions, decline it in a line. Carry
     declined items into the next round's brief only for out-of-scope requests and explicit design
     tradeoffs, not to wave away verified bugs or shut down architectural critique. When you find a
     real bug or potential improvement outside the PR's scope, leave it out of the PR and list it
     in the final response to the user so they can choose whether to address it later.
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
are only trading one finding for another. Running out of rounds is not a pass. Stopping and
asking the user is expensive, so first work out why the rounds stalled: if the findings that
will not close come from the approach itself, a different approach is usually worth trying
before you hand the change back. Then choose:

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
  make), or when a redesign has also failed to pass. Report the scores per round and each open
  disagreement from both sides, and ask the user. `full-send` does not merge a change whose
  council did not pass.
