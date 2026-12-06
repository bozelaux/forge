---
date: 2026-12-05
project: forge
topic: what Anthropic advises on the form of standing instructions for its current Claude models
status: immutable
engine: claude
model: claude-fable-5-2
usage: —
run: tmp/research/2026-12-05-form-of-standing-instructions/card-1
derived_from: the principal's word of 2026-12-05, one card confirmed in the conversation (a quick research, no plan file); research/2026-10-03-anthropic-guidance-for-claude-code-and-where-the-forge-departs.md; web sources below
---

# Anthropic advises reasons, plain wording and sectioned structure for standing instructions, and tells authors to re-read them at every model change

<!-- Shape: templates/research.md -->

## In short

The vendor speaks on all five points, in documentation that names its
current models. (a) It asks for the reason beside the instruction, in
the general prompting reference and again in two model guides, and for
the newest model it says to "rewrite absolute rules with their scope
and reason" [3]; its Claude Code pages on CLAUDE.md say nothing on
reasons and show bare one-line rules. (b) The memory page still says
headers and bullets beat "dense paragraphs" [5]; the prompting
reference asks for lists only where order or completeness matters and
warns that the prompt's own formatting leaks into the output [1]. (c)
"Tell Claude what to do instead of what not to do" stands [1], and the
newest guide adds that a "never" is taken as absolute [3]; the vendor
still writes prohibitions in its own sample prompts. (d) Emphasis is
called advice for older models that now makes the model over-apply a
rule [1][6]. (e) The advice differs by generation by the vendor's own
word, and every recent model guide tells authors to remove or test
instructions written for earlier models. Confidence is high that this
is what the vendor says today: eight of the thirteen pages were read as
raw page text. It is vendor claim throughout; no page publishes the
data behind "in Anthropic's testing". The disconfirming query found
real counter-passages: the vendor's skills guide recommends "## Important
or ## Critical headers" and a "CRITICAL:" line [9], and the skill
authoring page shows "ALWAYS" and offers "MUST filter" as stronger
language [7]; both are undated and name no current model. The one
unexpected thing: the Claude Code best-practices page was rewritten
since the known note of 2026-10-03, and the sentences that note quoted
on emphasis and on bloated files are no longer on it.

## Question

#### Card 1: the form of standing instructions for today's Claude models
- **Question:** What does Anthropic advise today on the form of
  standing instructions (a system prompt, a CLAUDE.md, the body of a
  skill) for its current models, on five points: (a) a reason stated
  beside a rule against the bare rule; (b) headers and bullets against
  prose sentences; (c) a prohibition ("never X") against a positive
  instruction ("do Y"); (d) emphasis (capitals, bold, "IMPORTANT");
  (e) whether the advice differs between model generations. Against
  the alternative that the vendor says nothing on a point, or that
  its advice was written for older models.
- **Why it matters:** it decides what may fall out when CLAUDE.md is
  rewritten concisely (THR.0240): reasons, guards, prohibitions.
- **What would answer it:** the vendor's own words, quoted with their
  place, from its documentation on its own models.
- **Where to look:** Anthropic's prompt engineering documentation and
  its page of practices for the current models; the Claude Code
  documentation (memory, best practices); the authoring practices for
  skills; Anthropic's engineering articles on context for agents.
  Must turn up: the memory page's sentence on headers and bullets.
- **Disconfirming query:** expected (from Claude's memory,
  unverified): give the reason, say what to do, less emphasis for
  newer models. Search for vendor passages that recommend bare
  imperative rules, prohibitions or strong emphasis as the working
  form.
- **Stop rule:** every point (a) to (e) has a vendor primary or a
  plain "the vendor does not say"; ten to fifteen pages opened.

The baseline this note must beat is the project's note of 2026-10-03.
It read the Claude Code documentation only and holds, on form: a
CLAUDE.md under 200 lines, instructions "concrete enough to verify",
headers and bullets over dense paragraphs, emphasis only on the one
line that is skipped, a hook for what must hold every time. It has
nothing from the vendor's guidance on prompting its models, nothing on
reasons, nothing on prohibitions against positive instructions and
nothing on differences between model generations, and it is two months
old. This note re-reads the two Claude Code pages as they stand today
and adds the prompting reference, four model guides, the skill
authoring pages and two vendor articles.

## Key findings

**F1. (a) The vendor asks for the reason beside the instruction, and
for the newest model asks that absolute rules be rewritten with their
scope and reason; its Claude Code pages on CLAUDE.md do not mention
reasons.** [vendor claim; vendor documentation, no data published]
The prompting reference, which names its models up to Claude Fable 5.2,
says under "Add context to improve performance": "Providing context or
motivation behind your instructions, such as explaining to Claude why
such behavior is important, can give Claude more information about your
goals and help it deliver more targeted responses." Its example sets
the bare rule "NEVER use ellipses" as less effective against the same
rule with its reason (the text is read aloud by a text-to-speech
engine), and closes: "Claude can generalize from the explanation." [1]
The Claude Fable 5 guide has a section titled "Give the reason, not
only the request": "Claude Fable 5 tends to perform better when the
prompt states the intent behind a request" [2]. The Claude Fable 5.2
guide, under "Review prompts and harnesses designed for earlier
models", says of rules, notes and memories that have built up: "delete
cautions whose reason no longer holds, and rewrite absolute rules with
their scope and reason." [3] The vendor's own skill for writing skills
says: "Try to explain to the model why things are important in lieu of
heavy-handed musty MUSTs." [4] (summarised fetch, short quotes).
Against this stands silence, not contradiction: the memory page's
section "Write effective instructions" asks for instructions "concrete
enough to verify" and says "The more specific and concise your
instructions, the more consistently Claude follows them", with no word
on reasons [5]; the example CLAUDE.md on the best-practices page is
nine bare one-line bullets, such as "Use the error helpers in
src/lib/errors.ts, never throw raw strings" [6]. The skill authoring
page asks of every piece "Does Claude really need this explanation?",
and its bad example is an explanation of what a PDF is, not a reason
for a rule; the same page asks that constants in scripts be justified
[7]. That the vendor's concision test is aimed at background knowledge
and not at reasons is this note's reading of the examples, not a
sentence of the vendor's.

**F2. (b) The vendor asks for sections, and for lists where items are
discrete or ordered; it nowhere says prose sentences as such follow
worse, and it warns that the prompt's formatting shapes the output.**
[vendor claim; vendor documentation] The memory page, section "Write
effective instructions", bullet "Structure", verbatim today: "group
related instructions under markdown headers and bullets. Organized
sections are easier for Claude to follow than dense paragraphs." [5]
The prompting reference, under "Be clear and direct": "Provide
instructions as sequential steps using numbered lists or bullet points
when the order or completeness of steps matters." Under "Structure
prompts with XML tags": "XML tags help Claude parse complex prompts
unambiguously, especially when your prompt mixes instructions, context,
examples, and variable inputs." Under "Control the format of
responses", item 3: "The formatting style used in your prompt might
influence Claude’s response style", with the example "removing markdown
from your prompt can reduce the volume of markdown in the output." [1]
The engineering article on context (dated Sep 29, 2025 on the page)
recommends sections delineated by "XML tagging or Markdown headers" and
adds that "the exact formatting of prompts is likely becoming less
important as models become more capable." [8] (summarised fetch, short
quotes). The skills guide lists, for instructions that are too verbose,
"Use bullet points and numbered lists" [9] (summarised fetch). The
vendor's own sample text for current models has two forms: system
prompt blocks of one header or one XML tag over prose paragraphs that
carry their reasons ("# Finishing work", "# Communicating clearly" in
[3]), and a CLAUDE.md of three headers over one-line bullets [6]; that
observation is this note's, from the samples. The two sentences pull
apart only at one point: [5] prefers bullets for instructions, [1] says
a markdown-heavy prompt makes markdown-heavy output. Neither page
measures either claim.

**F3. (c) The vendor advises the positive instruction, and for the
newest model warns that "never" is taken as absolute; it does not
advise against prohibitions as such and writes them itself.** [vendor
claim; vendor documentation, partly "in Anthropic's testing" without
data] The prompting reference, under "Control the format of responses",
item 1: "Tell Claude what to do instead of what not to do", with the
pair "Do not use markdown in your response" against "Your response
should be composed of smoothly flowing prose paragraphs." The advice
stands in the section on output formatting, not as a general principle
[1]. The Claude Opus 4.8 guide, under "Response length and verbosity":
"Positive examples showing how Claude can communicate with the
appropriate level of concision tend to be more effective than negative
examples or instructions that tell the model what not to do"; under
"Design and frontend defaults" it reports that generic negatives such
as "don’t use cream" move the model to another fixed default, and that
what works is to "Specify a concrete alternative." [10] The Claude
Fable 5.2 guide, under "Keep caution from piling up": "The model treats
an instruction that contains “never” as absolute. For example, write
“ask for approval before deleting files” instead of “never delete
files” if you want the model to keep responsibility over an action."
The same guide reports a prohibition that lost to a positive sentence
elsewhere in the prompt: "A rule that limits scope doesn’t cancel it",
the model still consolidating code in more than half of runs with "No
drive-by refactors, renames or cleanups" in the prompt [3]. A vendor
article of Jul 24, 2026 shows the vendor's own rewrite of a system
prompt line from "Never write multi-paragraph docstrings or multi-line
comment blocks — one short line max." to "Write code that reads like
the surrounding code: match its comment density, naming, and idiom."
[11] (summarised fetch; the page is served on another host by redirect
from the vendor's). On the other side, the vendor's recommended sample
prompts are full of prohibitions: the Claude Fable 5 guide's snippet
against over-engineering is a run of "Don't" sentences, and its section
"State the boundaries" says to "Define explicit constraints on what
Claude Fable 5 should and should not do" [2]; the Claude Code example
CLAUDE.md holds "never throw raw strings" [6]. Where a prohibition must
hold without exception, the vendor moves it out of the text altogether
(F6).

**F4. (d) The vendor calls emphasis advice for older models: current
models follow a plainly worded line, and emphasis makes them over-apply
it. Two undated skill pages of the vendor still recommend it.**
[contested within the vendor's own pages; vendor documentation] The
prompting reference, under "Tool usage": "Claude Opus 4.5 and Claude
Opus 4.6 are also more responsive to the system prompt than previous
models. If your prompts were designed to reduce undertriggering on
tools or skills, these models might now overtrigger. The fix is to
soften any aggressive language. Where you might have said “CRITICAL:
You MUST use this tool when...,” you can use more normal prompting such
as “Use this tool when...” instead." [1] The Claude Code best-practices
page, in the table under "What you can stop doing", row "Add IMPORTANT
or ALL CAPS to instructions Claude keeps missing": "Older models
sometimes needed the emphasis. Current ones follow a plainly worded
line, and piling on emphasis mostly makes Claude over-apply the rule.
If it's a rule that can't bend, turn it into a hook or a deny rule. If
the line is getting lost in a long file, the file needs to be shorter."
The same page, in the note under "Keep CLAUDE.md short": "If Claude
keeps ignoring a line that *is* in `CLAUDE.md`, adding IMPORTANT
probably won't fix it." [6] The vendor's skill for writing skills calls
"ALWAYS or NEVER in all caps" and "super rigid structures" a "yellow
flag" [4] (summarised fetch). Contradicted by [9]: the skills guide,
in its troubleshooting of "Instructions not followed", recommends under
"Instructions buried" to "Put critical instructions at the top", "Use
## Important or ## Critical headers" and "Repeat key points if needed",
and gives "CRITICAL: Before calling create_project, verify:" as the
good form (summarised fetch). Partly contradicted by [7]: the skill
authoring page shows "ALWAYS use this exact template structure:" as the
pattern for strict requirements and names, as a change the assisting
model might recommend, "using stronger language such as “MUST filter”
instead of “always filter,”". Neither [9] nor [7] carries a date or
names a current model; [7] speaks of model families only and its
time-bound example names August 2025. The vendor's own sample prompts
in [1] also keep capitals ("DO NOT use ordered lists", "you MUST read
the file before answering"), so the practice on the page is not as
clean as the advice on it. On bold the vendor says nothing as a means
of emphasis in instructions.

**F5. (e) The advice differs between generations by the vendor's own
statement, and the direction is constant: shorter, plainer, fewer
rules, re-tested at every model change.** [vendor claim; vendor
documentation and one vendor article] The prompting reference states
its scope: "The techniques in this section and the sections that follow
apply to current Claude models, except where a technique names a model.
Treat a technique that names a model as measured on that model." It
opens with a table of per-model guides and ends with "Migration
considerations", item 6: "Claude 4.6 models are more proactive and
might overtrigger on instructions that were needed for previous
models." [1] The Claude Fable 5 guide, under "Strong instruction
following": "Instruction-following is improved enough that you can
steer most behaviors with a brief instruction rather than enumerating
each behavior by name"; under "Recommended scaffolding changes":
"Skills developed for prior models are often too prescriptive for
Claude Fable 5 and can degrade output quality. Review and consider
removing older instructions if default performance is better." [2] The
Claude Fable 5.2 guide: "In Anthropic’s testing, some instructions and
interventions designed for earlier models raised cost, caused side
effects, or no longer had an effect"; of style rules, the model
"follows them closely, so a hard limit such as “one instruction per
sentence, in 20 words or fewer” can make its prose choppy." [3] The
Claude Opus 4.8 guide, under "More literal instruction following": the
model "does not silently generalize an instruction from one item to
another", so "state the scope explicitly" [10]. The Claude Code
best-practices page frames a whole table as "Every one of these was
good advice when it was written. Most were workarounds for something
the model couldn't reliably do yet" [6], and the memory page documents
`/doctor prompt-audit`, which looks for "instructions written for older
models" across CLAUDE.md, rules, skills, commands, subagents and output
styles [5]. Across the size of the model the vendor says less: the
skill authoring page says "What works perfectly for Opus might need
more detail for Haiku" [7]; the Claude Haiku 5.5 guide says "Existing
Claude Haiku 4.5 prompts should perform well without changes" (with
one exception on reasoning in the reply), recommends no emphasis, and
for a chatbot that drifts from its system prompt adds a plain sentence
("The rules in this system prompt hold for the whole conversation.")
and `high` effort [12]. The vendor article of Jul 24, 2026 goes
furthest: rules written to avoid worst cases were needed at first, "But
newer models have better judgement and can handle these decisions well
without explicit rules"; for skills, "Avoid making them
overconstrained, except in highly important areas." [11] (summarised
fetch).

**F6. The vendor draws the line between wording and enforcement more
sharply than two months ago: wording, however strong, is the model's
call.** [vendor claim; vendor documentation] "CLAUDE.md content is
delivered as a user message after the system prompt, not as part of the
system prompt itself. Claude reads it and tries to follow it, but
there's no guarantee of strict compliance, especially for vague or
conflicting instructions." [5] The best-practices page now opens with a
section "Deterministic and non-deterministic instructions": "no matter
how strongly you word it, whether Claude follows that line on a given
turn is still Claude's call", and "If you keep adding emphasis to a
`CLAUDE.md` line and Claude still misses it, that's a sign the line
belongs in a hook." It also says "Most of the time, you want Claude to
decide. Almost every guideline has exceptions" [6]. For the body of a
skill the Claude Code page adds one rule of form: "Claude Code does not
re-read the skill file on later turns, so write guidance that should
apply throughout a task as standing instructions rather than one-time
steps." [13] (summarised fetch of the first 100,000 of 112,188
characters). This bears on the card's "guards": a guard that may not
fail is, by the vendor's word, not a matter of wording at all.

**F7. On approvals and cautions the newest guide reports that a
cautious rule is over-applied, and asks for exactness instead of
strength.** [single source; vendor report "in Anthropic's testing", no
data] Under "Approvals": "be specific about the actions you want
double-checked"; a rule that listed "sending messages to people outside
this conversation" among steps needing approval "led the model to hold
back about half of its routine requests to colleagues and other teams."
Under "Keep caution from piling up": "Name the steps that need no
approval. Telling the model to act more freely is too vague" [3].

## Unexpected

The Claude Code best-practices page has been rewritten since the
project's note of 2026-10-03. Three sentences that note quoted from it
or from the memory page ("If you emphasize many lines, none of them
stands out", "Bloated CLAUDE.md files cause Claude to ignore your
actual instructions!", "Would removing this cause Claude to make
mistakes? If not, cut it.") were searched for by their key words in the
raw text of both pages on 2026-12-05 and are on neither [5][6]. The
memory page's section "Write effective instructions" now has three
bullets, Size, Structure and Consistency, and no sentence on emphasis.
The position on emphasis moved from "only on the one line" to "not at
all, shorten the file or use a hook". A citation of the older wording
in the project's documents no longer resolves at the vendor.

The vendor contradicts itself on examples. The prompting reference
says "Include 3–5 examples for best results" [1]; the vendor article of
Jul 24, 2026 says "With our newest models, we've found that giving
examples actually constrains them to a certain exploration space" [11]
(summarised fetch). The card does not ask about examples, but a concise
rewrite that trades rules for examples would rest on the older of the
two statements.

The newest guide treats the accumulation of rules itself as a fault,
apart from the wording of any one: "Memory files, notes, and
instruction files collect cautions over time, and the model might have
written some of them itself" [3]. The card asks what may fall out; the
vendor's answer is partly a different cut: not reasons or prohibitions
as kinds, but any caution "whose reason no longer holds".

The Claude Fable 5.2 guide warns that changing the system prompt of a
stored conversation can make a request fail a prefix check, and that
changed instructions belong in new conversations or in the newest turn
[3]. This is about the API; whether it touches a CLAUDE.md, which the
memory page says is delivered as a user message [5], was not read.

## Not found

- No measurement behind any of the five points. Where a page says "in
  Anthropic's testing" it gives a proportion for one behaviour and no
  data; for headers and bullets against prose, and for emphasis, there
  is not even that. Looked for in [1], [3], [5], [6].
- No vendor definition of "dense paragraphs" [5], and no vendor word on
  line length or hard wrapping of an instruction file.
- No vendor sentence on bold or italics as emphasis inside
  instructions. [1] mentions bold only as output formatting to avoid.
- No vendor sentence on reasons in a CLAUDE.md specifically; the advice
  to give reasons stands in the prompting documentation and the model
  guides, the Claude Code pages are silent ([5], [6]).
- No published list of what `/doctor prompt-audit` counts as an
  instruction "written for older models". A search returned only third
  parties describing it; none was opened.
- No date on [7] and [9], so which of them is older than the statements
  in [1] and [6] they contradict could not be settled from the pages.
- No vendor passage recommending stronger emphasis for the smaller
  model: [12] was read for it and has none.
- The sentence "put the most important instructions near the top",
  which the note of 2026-10-03 quoted from the Claude Code skills page,
  was not found in the part of [13] that was read; the last 12,188
  characters were not read.

## Relevance to this project

The recommendation, in plain words: in the concise rewrite, reasons
are the last thing to cut, capitals and "IMPORTANT" the first, and a
prohibition is kept only where an absolute is truly meant.

What it rests on. The vendor's statements F1, F3, F4 and F5 all name
current models and three of them come from pages read as raw text. For
the newest model the vendor asks in so many words for absolute rules
"with their scope and reason" [3], and says an explanation lets the
model generalise [1]. So a rule shortened to its bare imperative is, by
the vendor's account, the weaker form, and a "never" without scope is
the form most likely to be over-applied.

What may fall out, by the same sources: explanations of what a thing
is, where the model can know it or read it from the files ([7], [6]);
cautions whose reason no longer holds [3]; enumerations of cases where
one brief instruction with its intent does the work [2]; emphasis of
every kind ([1], [6]); hard numeric limits on style [3], which matches
the project's own rule that a rule names a kind and not a count (that
match is this note's observation).

What it is chosen against. Against cutting reasons to reach a line
count: the 200-line target [5] and the advice on reasons come from
different pages and the vendor does not weigh one against the other;
this note's inference is that length should be won by moving
procedures out and deleting what the model can work out, not by
stripping reasons. Against keeping the present form of long paragraphs
that carry several rules each (the known note's row 3): the memory
page's sentence [5] stands unchanged, though the vendor's own system
prompt samples show that a short prose paragraph with its reason under
a header is a form it uses [3]; one rule with its reason per bullet or
per short paragraph satisfies both, which again is this note's
inference. Against answering a missed rule with stronger wording:
the vendor says to shorten the file or make it a hook [6].

For prohibitions, the vendor's distinction is usable as it stands:
where the principal wants the model to keep judgement, the rule is
written as the action wanted ("ask before X"); where no exception is
meant, "never" is the right word and the model will hold it as
absolute [3]; where a breach is not tolerable, the rule is not text at
all [6]. Rules about asking for consent deserve exactness about which
actions, since a broad one was seen to hold back routine work [3].

Two cautions of this note's own. The counter-passages on emphasis
([9], [7]) are the vendor's and are not withdrawn; they are undated,
and the dated and model-named pages say the opposite. And everything
here is the vendor's claim about its models: the project's own trial on
its own file is the only measurement it can have, which the vendor
also says ("test it against your own evaluations" [1]).

Consult when: CLAUDE.md, a skill body or an agent contract is rewritten
or shortened; a rule is about to be given capitals or repeated because
it was missed; a prohibition is being worded; the session model
changes generation; someone cites the older Claude Code wording on
emphasis or bloated files.

## Sources

1. "Prompting best practices", Anthropic, Claude Platform
   documentation. Undated; names Claude Fable 5.2 as current.
   https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md
   Primary. Read partially: the opening, "Model-specific guidance",
   "General principles" to "Give Claude a role", "Output and
   formatting" to "Control the format of responses", "Tool usage",
   "Migration considerations", and a word search of the whole text for
   emphasis and prohibition terms; the page's Markdown as it stands.
   Original.
2. "Prompting Claude Fable 5", Anthropic, Claude Platform
   documentation. Undated.
   https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5.md
   Primary. Read in full; the page's Markdown as returned by the fetch.
   Original.
3. "Prompting Claude Fable 5.2", Anthropic, Claude Platform
   documentation. Undated.
   https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2.md
   Primary. Read in full; the page's Markdown as returned by the fetch.
   Original.
4. "skill-creator", SKILL.md, Anthropic, repository anthropics/skills,
   branch main. Undated.
   https://raw.githubusercontent.com/anthropics/skills/main/skills/skill-creator/SKILL.md
   Primary. Summarised fetch, asked twice, the second time for four
   short sentences by their key words. Original.
5. "How Claude remembers your project" (memory), Anthropic, Claude Code
   documentation. Undated; newest version named v2.1.309.
   https://code.claude.com/docs/en/memory.md
   Primary. Read partially: "Write effective instructions" and "Audit
   your instruction files" in full, and a word search of the whole
   text; the page's Markdown as it stands. Original.
6. "Best practices for Claude Code", Anthropic, Claude Code
   documentation. Undated.
   https://code.claude.com/docs/en/best-practices.md
   Primary. Read partially: the opening, "Deterministic and
   non-deterministic instructions", "Keep CLAUDE.md short", "What you
   can stop doing", and a word search of the whole text; the page's
   Markdown as it stands. Original.
7. "Skill authoring best practices", Anthropic, Claude Platform
   documentation. Undated.
   https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices.md
   Primary. Read in full; the page's Markdown as returned by the fetch.
   Original.
8. "Effective context engineering for AI agents", Anthropic,
   engineering article. Sep 29, 2025, dated by the page as the fetch
   reported it.
   https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
   Primary. Summarised fetch, asked twice, the second time for five
   short passages by their key words; three came back as parts of
   sentences. Original.
9. "The Complete Guide to Building Skills for Claude", chapter
   "Patterns and troubleshooting", Anthropic. Undated; footer "© 2026
   Anthropic PBC".
   https://claude.com/resources/guides/the-complete-guide-to-building-skills-for-claude/patterns-and-troubleshooting
   Primary. Summarised fetch: the troubleshooting part "Instructions
   not followed" only, as quotations. Original (the HTML edition of the
   guide whose PDF is source 14).
10. "Prompting Claude Opus 4.8", Anthropic, Claude Platform
    documentation. Undated.
    https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-4-8.md
    Primary. Read in full; the page's Markdown as returned by the
    fetch. Original.
11. "The new rules of context engineering for Claude 5 generation
    models", Thariq Shihipar, Anthropic. Jul 24, 2026, byline as the
    fetch reported it.
    https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/
    Primary for the vendor's own words; a vendor article, not
    documentation. Summarised fetch, short quotations. Reached by a
    308 redirect from
    https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models
    ; that the second host is the vendor's rests on that redirect
    alone. Original.
12. "Prompting Claude Haiku 5.5", Anthropic, Claude Platform
    documentation. Undated.
    https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5.md
    Primary. Read in full; the page's Markdown as returned by the
    fetch. Original.
13. "Extend Claude with skills", Anthropic, Claude Code documentation.
    Undated.
    https://code.claude.com/docs/en/skills.md
    Primary. Summarised fetch of characters 0 to 100,000 of 112,188,
    asked twice; two sentences returned as quotations. Original.
14. "The Complete Guide to Building Skill for Claude" (PDF), Anthropic.
    https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf
    Not opened: the fetch returned the file's binary and no text, and
    the tools of this run could not read a PDF. Cited for nothing; its
    content was read as the HTML page of source 9.

## Opened and not used

- "The Complete Guide to Building Skills for Claude", index page,
  https://claude.com/resources/guides/the-complete-guide-to-building-skills-for-claude
  : navigation only, no body text; superseded by [9].

## Search record

Queries, in order:
1. Anthropic prompting best practices, latest models, system prompt.
2. Claude Code memory, CLAUDE.md, "markdown headers and bullets".
3. Anthropic skill authoring best practices, explain why against MUST,
   ALWAYS, capitals.
4. Disconfirming: Anthropic skills guide, "Critical" headers,
   "CRITICAL:", critical instructions at the top.
5. Disconfirming: Anthropic documentation, strong language, emphasis,
   all caps followed more reliably, Haiku.
6. "prompt-audit", "instructions written for older models", what it
   flags.

Openings, in order, sixteen fetches of which fourteen returned a page's
text: [1]; [5]; [3]; [2]; [6]; [7]; [10]; [8]; [4]; [14] (binary, no
text); [12]; [13]; the guide's index page; [9]; the blog address on the
vendor's host (redirect only, no text); [11]. Sources [4], [8] and [13]
were each asked a second time for short passages; those repeats read
the same cached page and are not counted as openings.

No library was installed and no shell command ran: one command, which
was denied, asked which PDF text libraries the local Python already
had, and it was wanted for source [14], the PDF copy of the skills
guide, whose content was then read as the publisher's HTML page [9].
After the instruction that followed, the run used web search, web fetch
and the packet folder only.

What the disconfirming query found. It was expected to find nothing
against "give the reason, say what to do, less emphasis for newer
models". It found the expectation confirmed by the dated and
model-named pages ([1], [2], [3], [6]) and it found four kinds of
counter-passage in the vendor's own material: a recommendation of
"## Important or ## Critical headers", a "CRITICAL:" line and
repetition for instructions that are not followed [9]; "ALWAYS" as the
pattern for strict requirements and "MUST filter" as stronger language
[7]; "Prefer using the imperative form in instructions" [4]; and bare
one-line rules, prohibitions and capitals in the vendor's own sample
CLAUDE.md and sample prompts ([6], [2], [1]). It found no vendor
passage that recommends strong emphasis for a model the page names as
current, and none that recommends a bare rule over a rule with its
reason.

The run ended on both halves of the card's stop rule at once: every
point (a) to (e) has a vendor primary, and the opening budget was
spent, one fetch over fifteen.
