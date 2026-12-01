---
name: deslop
description: "Use before writing any English text that leaves the conversation for a person to
  read, however short: commit messages that will be pushed or stay in history, PR and issue text,
  review replies and comments, emails and direct messages, READMEs, docs, posts, reports saved to
  a file. Also when asked to de-slop, humanize or tighten text. Not for replies in the chat
  itself, unpublished local checkpoint commits inside a squash-merged branch, code, or rewording
  the user's own text unless they ask."
metadata:
  type: guideline
---

# Model the reader first

Before the first sentence, answer these in your head. If you cannot, find out or ask.

- **Who is reading?** Name one real kind of person, or the one person: a stranger who found
  the repository, a reviewer on your team, whoever reads this commit in the log next year, the
  colleague the email is addressed to.
- **What do they already know?** A stranger knows none of your project's names, history or
  setup, but they know the field: how they got here tells you. Someone who opens a repository
  of agent skills already knows what a skill is; someone reading a Rust crate's README knows
  what a crate is. A teammate knows the codebase but not what you did today. Someone you are
  replying to knows everything already said in the thread, so read all of it first and leave
  out what they said and what was settled.
- **Why are they here, and what will they do next?** Decide whether to use it, approve it, fix
  it, answer it, or just understand it.

Then write only for that person:

- Open with what they came for and stop when they have it. In a reply that is the answer, and
  each question they asked gets one. When you write first, it is what you want from them. A
  refusal goes first too, with its real reason given once and the alternative if there is one.
- Make an ask answerable in a line: what you need and, when the author has a date, by when.
  "Could you send the March invoice by Friday?" can be answered. "Let me know your thoughts"
  cannot.
- Put in what they need to act without writing back: the day and the time, the file, the link,
  the number.
- Sort what you know before you write. Whoever asked for the piece told you things so that you
  would understand the job: why they made it, how their machine is arranged, how they maintain
  it. That is background for you, even when it was the first thing they said. A fact moves
  into the piece only if this reader would do something differently for knowing it, and where
  the author keeps the thing among their own files is not such a fact.
- Test each sentence the same way: would this reader miss it? "I moved this out of our
  monorepo last spring" is true and mattered to the author, and a stranger can do nothing
  with it.
- How the thing is tested, linted and maintained is for contributors. Leave it to the
  contributor file, or put it last under a heading the main reader can skip.
- Use the reader's words. Define only the terms you made up for this project. Do not explain
  the field's own vocabulary to someone who came looking for it.
- Give each reader what they came for: a stranger wants to know what this is and whether it is
  for them, a teammate wants the change and the risk, the person who asked wants the answer.
- When one document has two readers, serve the more distant one first and put the rest under a
  heading the first reader can skip.

Say each thing once, in the place the reader will look for it.

# Specific kinds of writing

- **Emails, direct messages, support tickets, review replies, or any message that asks, presses,
  refuses, apologizes, or thanks someone:** read `references/interpersonal.md` before drafting. It
  covers speaker conditions, relationship calibration, pressure ladders, medium conventions, tone,
  and writing under someone else's name.
- **Commits, pull requests, and issues:** follow the repository's convention for titles and
  sections, and name what changed and why in full terms a stranger can search for months later.

## Presenting what you built to strangers

For a README, post or announcement, write as a person who wanted something the reader will
recognize in themselves. Personal housekeeping wants, such as where you keep files or how your
machine is arranged, rarely travel because the reader's machine is arranged differently. One want
the reader shares does more than three listed side by side, so pick the best one and let the
others go.

Make the person the one acting. "I wanted the linter's checks without the 40-second wait, so I
built this" has someone doing something. "The old linter takes 40 seconds. I couldn't live with
that" has someone things happen to. When your thing answers someone else's work, say what you
liked about theirs as plainly as what you wanted to be different. Say "I" when a person made the
thing, tell what bothered you, what you wanted instead and whose work you borrowed, show what it
does with numbers, and describe how you use it. Product copy does the opposite: it addresses
"you", promises an outcome and opens on a tagline. If a sentence sounds like a landing page, it is
slop even when every word is true. Plain and a little uneven beats polished.

# Make every sentence checkable

Machine prose reads as slop mostly because its sentences cannot be wrong. Removing the famous
words does not fix that; the sentence needs the fact.

- Replace a vague claim with the fact behind it: the number, the name, the command, the
  mechanism. "Much faster" becomes "builds in 4 seconds, down from 30".
- If you do not have the fact and cannot fairly infer it, cut the sentence. Do not invent a
  number, example, anecdote or quotation to make the prose livelier: an invented detail reads
  as a fact.
- A sentence that could sit unchanged in another project's documentation says nothing. Make it
  specific to this one or delete it.
- Describe what a thing does. Leave out what it means, how important it is and how the reader
  should feel about it.
- Name the source of a claim, or drop the claim.

# Build plain sentences

- Put the actor first and give it a verb. Use the passive when the actor is unknown or beside
  the point.
- Write "is" and "has". "Serves as", "stands as", "boasts" and "features" are longer ways to say
  the same thing.
- Use the everyday word: "use", "help", "show", "about".
- Call each thing by one name and repeat it. A synonym makes the reader wonder whether you mean
  something else.
- State the point. Do not approach it by denying something nobody said ("not just X, but Y",
  "It isn't X. It's Y.").
- A list has as many items as there are things. Three is not a default.
- Hedge once, where you are unsure, and say why. Everywhere else, commit.
- End the sentence when the fact ends. A trailing "-ing" clause that comments on the sentence
  ("...ensuring a smooth experience") adds nothing.
- Use a metaphor only when it is shorter and clearer than the literal phrase.
- Ask a question only when you want an answer. Do not pose one in order to answer it.
- Reach for a period or a comma where you want a dash. Put a colon before a list or an example.

# Patterns with names

Each of these stages a point instead of making it. The fix is the same every time: write the
plain claim, or cut the sentence if there is none.

- **Colon reveal.** A statement, a colon, then a payoff that says what the thing really is: "I
  like Redis a lot: it is one idea, done simply." The first five words were the sentence. Keep
  colons for lists, examples and labels.
- **Saying that sounds deep.** "Symmetry is the language of trust." "X is the Y of Z." An
  ordinary point dressed as an aphorism, anywhere in the text and not only at a paragraph's end.
- **Balanced pair.** A phrase polished to mirror the one before it: "the same thing for how I
  work, at a price I can pay."
- **Staged run-up.** "Here's the thing", "Let's dive in", "Honestly", "The real question is",
  "What most people miss". These announce candor or insight before a routine claim. Inserted
  folksiness is not a voice.
- **Stock opener and closer.** "I hope this finds you well", "I wanted to reach out", "Just
  circling back", "Thank you for your patience", "Please don't hesitate to reach out", "Let me
  know if you have any questions". They are stock when the sender does not mean them, and then
  the message loses nothing without them. A thank-you or a good wish the sender does mean is
  content, and the greeting and sign-off a medium expects are part of its form.
- **Echo.** The reader's own message handed back before the answer: "Thanks for your question
  about the latency numbers." They know what they asked.
- **False agency.** A thing gets a human verb so nobody has to be named: "the data tells us",
  "the decision emerged", "a complaint becomes a fix". Say who did it.
- **Phantom objection.** "To be clear", "You might think", "This is not to say". The text
  answers a claim nobody made.
- **Weightless concession.** "Despite these challenges, X continues to", or two sides set out
  with no verdict. Say which side you take.
- **Empty range.** "From startups to enterprises", "from concept to launch". Name the things
  you mean.
- **Intensifiers and extremes.** "Really", "simply", "genuinely", "actually", "always",
  "everyone". They add stress without adding a fact.
- **One source made plural.** One review becomes "reviewers", two posts become "widespread
  coverage".

# Let structure follow content

- Sentence and paragraph lengths vary because the ideas do. A run of short fragments is as
  mechanical as a run of long sentences.
- A paragraph ends when its point is made. Do not add a last line that restates it or delivers a
  moral.
- If two paragraphs could swap places and nobody would notice, you have a list. Format it as a
  list, or write the reasoning that connects them.
- Headings label what the section contains, in sentence case. "Overview", "Introduction" and
  "Conclusion" label nothing.
- Use bullets for parallel items, a table to compare things across the same attributes, and
  prose for reasoning. Bold is for the one thing a skimmer must not miss.
- Start with the content, not with praise or an announcement of what you are about to say. End
  with the content, not with a summary or an offer.

# Words that signal an empty sentence

additionally, comprehensive, crucial, delve, elevate, enhance, foster, furthermore, landscape,
leverage, moreover, pivotal, powerful, robust, seamless, showcase, streamline, tapestry,
testament, underscore, vibrant; "it is worth noting", "in order to", "at its core", "when it
comes to", "in today's", "plays a key role".

Finding one means the sentence around it is probably missing its fact. Swapping in a synonym
leaves the same empty sentence.

# The editing pass

Read the finished draft once as its reader, against the sections above: is each sentence
something this reader came for or would recognize? If `references/interpersonal.md` applied,
check the four sides and every speaker condition too. Then read it again: fixing slop leaves
marks of its own, usually clipped fragments, a punchy line at the end of each paragraph, or one
construction repeated down the page.

When you edit someone else's text, keep its meaning, its terms and its voice, including quirks
you would not have chosen. Where a sentence had no fact in it, say so and suggest cutting it
rather than filling it with something you made up.

# Example

Before: "Our powerful caching layer seamlessly boosts performance across the board."

After: "The cache holds the last 500 query results, so a repeated dashboard load takes 40 ms
instead of 900."

The second version can be wrong, which is what makes it worth reading.

# Sources

Wikipedia's "Signs of AI writing"; blader/humanizer; hardikpandya/stop-slop; the unslop skills by
jlwin, asavvin-pixel and pstack; Google's developer documentation style guide. Interpersonal
references are listed in `references/interpersonal.md`.
