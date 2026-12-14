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

## Audio tool inputs

When feeding audio to the audio tool, write WAV to a file on disk first instead of piping `ffmpeg`
to stdout, and read it in chunks. Piping WAV to stdout leaves its duration fields unspecified, so
Codex can overestimate token cost and drop the audio as `[omitted 1 audio items ...]`. Large
base64 outputs also get truncated before reaching the audio tool. If you see
`[omitted 1 audio items ...]`, retry from a file on disk in smaller chunks instead of concluding
that audio input is broken or unsupported.
