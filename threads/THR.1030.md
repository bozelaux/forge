---
id: THR.1030
concerns: intent
origin: the principal
owner: PCHe
priority: high
blocks: every run of `/research`
status: open
---

The isolated agent that `/research` starts can run a shell, and on
2026-12-05 one asked to. The skill has its session agents started as
`general-purpose` (`.claude/skills/research/SKILL.md`, step 5), a type
with every tool, and the agent's brief says only that the agent
writes no file. In the quick research of that day
(`research/2026-12-05-vendor-guidance-on-the-form-of-standing-instructions.md`,
its Search record) the agent met a source in PDF and ran a command
that asked which PDF libraries the local Python had; the principal
saw the request as an attempt to install a library, denied it and
said that an agent does no such thing on its own. Claude then forbade
it by a message to the running agent; that nothing was installed is
the agent's own word, not verified. To be settled: with which tools a
research agent runs, and where that is held so that it does not rest
on a sentence. Proposed by Claude, shown to the principal on
2026-12-05 and not judged: an agent file
`.claude/agents/research-agent.md` with the tools Read, Glob, Grep,
WebSearch and WebFetch, on the session model, its body two sentences
that point at the packet; step 5 naming that agent in place of
`general-purpose`; and one sentence added to the agent's brief, which
the second engine reads too: "You run no command and install nothing;
a source your tools cannot read, a PDF among them, is listed as not
opened and looked for as a page of its first publisher." The name of
the agent is Claude's proposal. Seen beside it and not looked into:
`/render` starts `general-purpose` as well
(`.claude/skills/render/SKILL.md`), where the agent has to write, and
what the second engine may run under `--allow-all --sandbox` is the
script's. Closed when the intent says with what tools a research
agent runs and the agent file, the skill and the tests follow.
Neighbour: THR.0940, on what the research command lacks otherwise.
Until it is settled Claude starts no research agent. Opened
2026-12-05.

<!-- Shape: templates/thread.md -->
