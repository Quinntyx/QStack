---
name: council
description: "Use when a skill or the user asks for a council — how to put one question in front
  of a panel of other models, each working blind, and bring their answers back: a design round,
  a scored review round, or any other question. It does not decide when to hold a council or
  what to do with the answers; the skill or request that called it does."
metadata:
  type: procedure
---

# Contract

## Input Contract

- The question, and what kind it is: a **design round** asks about something not yet built (how
  to build it, which approach, what a plan gets wrong), a **review round** judges a change, and
  anything else is an open question.
- The material the question needs. For a review round, the change, a rubric, optionally things
  to compare it with, and, when the caller needs a score, its number of decimal places (one if
  the caller does not say).
- T3 `delegate_task` to reach the panel's models; `harness-delegation` names the launch route.

## Output Contract

- Each seat's answer in its own words, with the claims you checked marked as holding up or not.
- When scores were asked for, each seat's per-category ratings, their mean (and, with a
  comparison, the same for every thing compared), and any rubric edit since an earlier round with
  the refactor that caused it.

One call is one round. The caller decides whether to run another.

# Entrypoint

## Stage 1: Seat the panel

Use the design panel for a design round and the review panel for any other question, from Panels
below. If the user named seats, use exactly those for this run.

Use the thread's `orchestrator_capabilities` listing (calling it once per thread, and again only
after an error or when the user names a different provider, per
`../subagents/model-selection/SKILL.md`) and route each model accordingly. A model that is not
listed is reported and left out, never replaced. With fewer than two seats, stop and say so.

## Stage 2: Brief

Every member gets the same brief, as an ordinary task of its own. The brief does not say that
this is a council, that anyone else is answering, which models are involved, or what score the
change needs. Members are read-only: no edits, commits, pushes, PR comments or subagents.

The brief is the material and the question. The kind of question decides the material. Gather
what comes from the web with `../web-search/SKILL.md`; its Context.dev route is fine to use here.

**Design round: everything you know.** The problem, the constraints, every relevant file and
finding from your research with paths, how others have built the same thing, the options you see
and what you have ruled out and why. Leave out the design you favor. These models are expensive;
pay for their judgment, not for them to rediscover the repository.

**Review round: as little as possible.** The repository path, the base revision, the one diff
command, the user's request, the rubric (the list of categories being rated), and any fixed
constraints or previously declined out-of-scope requests and explicit design tradeoffs with a line
of why for each.

- **User request:** For a single prompt or short thread, quote the user's message(s) verbatim
  rather than paraphrasing. After a longer design discussion before building, include the
  pre-build design or plan the user signed off on alongside verbatim quotes of the user messages
  that set requirements, constraints, or overrides (adding a short neutral note of what a reply
  like "that sounds good" referred to, where needed). Strip council, round-cap, and score
  directives (such as `full stop`, `council 9.5`, or `10x`) from quoted messages so blinding stays
  intact. If earlier turns were compacted, read the exact messages back from thread history
  (`t3_thread_read` with `view: 'messages'` and `afterPosition: -1`) rather than reconstructing
  them from a summary.

Leave out your exploration, your notes, rationalizations for implementation shortcuts, and your
belief that it works, and tell reviewers they are free to challenge implementation choices that
cause defects. Reviewers who explore on their own find what you missed, and reviewers handed your
assumptions inherit them.

Ask reviewers for both concrete defects and an architectural read of the change: whether the issues
they found share root causes or point to a broader design mismatch, whether any component carries a
large bug surface area that should be simplified or removed, and any suggested refactors within the
request's scope that could eliminate whole classes of bugs. Frame refactors as suggestions for the
parent to weigh rather than mandatory changes. Tell reviewers to judge the change as software that
will be used and maintained: simplicity, minimal state, and proportionality to real-world risk
(including for one-time migrations) count toward quality, while extra defensive machinery for
impractical edge cases lowers it.

When the caller needs scores, pass the rated categories and ask reviewers to rate each category
from 1 to 10 to the caller's number of decimal places (at least one), with no overall score,
matching each rating to the practical significance of the shortcomings they actually found.
Reviewers left to choose a precision answer in whole numbers, so a target of 9.5 is then out of
reach. Leave the target and numeric score anchors out of the brief.

Across follow-up review rounds on the same change, keep the rubric unchanged unless a major
refactor or redesign removes a category or replaces an architectural boundary. Never edit the
rubric to soften criteria, drop a user requirement, or remove a category that scored poorly. Record
any rubric edit and the refactor that caused it alongside the round's results so comparisons
across rounds stay honest.

**Comparison: matched pairs.** Compare like with like, one item at a time:

1. Go through what changed in ours and list what a reviewer needs to see of it. Cover every
   change and, for an interface, the states that only show on interaction or at the edges:
   hover tooltips, popups and menus, animations, empty, loading and error states. Capture each
   item from the running build into its own file named for what it shows, within what
   `../runtime-verification/SKILL.md` allows for browser work. An animation gets a short
   recording or a few frames.
2. For each item, find each compared product's own version of that feature in the same state,
   and save it beside ours. Run the product when you can; otherwise look in its docs, release
   notes, videos and published screenshots. A visual or UI comparison needs real visuals of the
   compared product (the running app, screenshots, or video frames), not text descriptions alone;
   when none can be obtained (for example behind a login wall or blocked page), stop and ask the
   user for captures or to drop that product from the comparison. When a product has no
   counterpart for an item, write that beside the item.
3. Give the reviewers the pairs, and ask for a 1 to 10 rating per category for each product (with
   no overall score) and what they liked better about each.

**Open question: what an outsider needs to answer it.** Leave out the answer you expect.

End the brief with the question. How to answer it, at what length and in what form, is each
member's choice.

## Stage 3: Run the round

1. Launch every member in parallel, each a fresh delegate. Do not edit the checkout while a
   member is reading it.
2. Wait for every member to finish unless failed seats already make a valid round impossible. If a
   seat fails with a transient runtime error (timeout, network error, 5xx, or proxy restart), retry
   that seat once (waiting about a minute for **GPT 6.1 Sol** on `cliproxyapi`) before marking it
   failed. As soon as non-transient failures (such as quota, 429 cooldown, auth, or
   unavailable-model errors) or an exhausted retry leave fewer than two seats capable of
   answering, cancel every still-running seat immediately with `task_cancel`, then stop and report
   the failed seats and their errors to the caller. Never continue on a single seat or act on its
   findings to "make progress" while waiting on the missing seat. Acting on one model alone warps
   the code and PR direction toward that model's priorities and tics, and recency bias then traps
   you in tunnel vision on the components it emphasized. A council works because different models
   pull in different directions and counterbalance each other's blind spots, keeping the
   big-picture direction stable.

## Stage 4: Read the answers

Read each answer whole, and check what it claims about the code or other facts you can verify.
Return each seat's answer to the caller in its own words: whole when it is short, quoted where
shortening would lose why a point mattered to that member, with the claims you checked marked
as holding up or not. Then say where the seats agree and where they differ.

Seat disagreement is asymmetric when judging an implementation. One seat liking the current
implementation or giving an uncritical approval does not cancel out or outweigh another seat's
verified defects or architectural criticism, because a lenient seat can miss flaws. Do not average
the seats or use a favorable seat to defend the current approach. Treat any single seat's
substantiated technical or architectural concern as strong signal to step back and reassess the
architecture on its merits, with the final judgment left to the caller.

When scores were asked for, report each seat's per-category ratings and compute that seat's score
as the arithmetic mean of its category ratings (for comparisons, compute the mean per product per
seat). Never average across seats; each seat keeps its own mean. If a seat's answer does not
account for a category rated below 10, report the gap as unexplained. Never invent a score.

# Panels

Edit these in plain words. Each line is one seat.

## Review panel

- **GPT 6.1 Sol** at xhigh.
- **Claude Opus 5.5** at high.

Claude Fable 5.2 and GPT 6.2 Astra do not sit on reviews. They cost too much for that work.

## Design panel

- **Claude Fable 5.2** at high.
- **GPT 6.2 Astra** at high. Its best effort is not settled, so say which one you used.
