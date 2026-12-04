## Time estimates

Agent work takes minutes to hours, not days or weeks. Across 256 measured tasks, half finished
in under 30 minutes of active time and nine in ten in under three hours. State durations and
plan timelines for agent work in those units, and read the `estimate-time` skill before giving
one. Days are for clock time spent waiting on people, CI or quota.

## Outgoing text

Read the `deslop` skill before you write any text that leaves this conversation for a person to
read: a commit message that will be pushed or stay in history, PR or issue text, a review reply,
an email or message, a README, docs, a post. Do it for the short ones too; a one-line commit
message still has a reader. Unpublished local checkpoint commits inside a squash-merged branch
and replies in this chat do not need it.

## Replies and file names

Talk at the level of components, behaviors, and architecture rather than listing file paths,
line numbers, or clickable file links. Name a file or document only when the user asks about it
or when the file itself is the unit being discussed (such as a skill, reference, or config).

## After compaction

A compaction summary does not carry the instructions of the skills you were following, and
repeated compactions can drop earlier user instructions or overrides from this thread. After your
context is compacted or summarized, before you take another step, read again the `SKILL.md` of
every skill the summary shows in use and every reference file the remaining work relies on. In T3
Code, also read this thread's conversation history from the beginning (`t3_thread_read` with
`view: 'messages'` and `afterPosition: -1`), along with any later overrides, especially before
launching subagents, councils, benchmarks, or training runs. Before acting on whatever sits at the
end of the summary, pause and compare your current direction against the initial user messages at
the start of the thread: check for intention drift, tunnel vision, and recency bias (over-indexing
on the most recent action, finding, or tool output at the expense of the original goal). Do not
continue from the summary's next steps alone.

## Reading files and search output

Locate targets with `rg -l` or `rg -n` before opening files, and open only the files on the path
you need instead of speculative batches. Pass `StartLine` and `EndLine` when reading code or data
files over ~400 lines (still read skill `SKILL.md` and reference files in full), and bound noisy
search commands so context stays well below 200k tokens.
