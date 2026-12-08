Fast handoff: write a short handoff file for a cold session and emit the pointer, with no verifier, no timers, and no questions.

**Why this exists:** long sessions drift after the first compaction and valuable state gets lost. Instead of one endless session, hand off to a fresh ("cold") one. Rather than pasting a huge prompt, this writes the state to a temp MD file and gives you a short pointer to paste.

**By design:** nothing is re-checked before handoff, so the file says so and the cold session verifies on arrival. When the next session will act on claims that must be right (money, prod data, deploys), list those claims under Traps & guardrails as "verify first".

---

## Step 1: Write the file (one Write call, no investigation)

- **Purpose:** use the argument if given; otherwise infer it from the conversation. Do not ask.
- **No tool calls before the Write.** Draft purely from context. No path checks, no git status, no reads.
- Filename: `temp/handoff-[topic-with-dashes]-YYYY-MM-DD-HHMM.md` at the workspace root (e.g. `<workspace-root>/temp/`). Never the project root.
- Bullets only. Write only what you have; an empty section gets one line ("None.").
- Never write a secret value (pointer only).

```markdown
# Handoff: [Topic, 3 to 7 words]
Generated: [Month DD, YYYY HH:MM] · quick handoff, NOT verified: confirm paths and state before acting.

## Purpose
[What the next session must accomplish.]

## First action
[The one concrete thing to do first, and how to tell it worked.]

## State
- **Done:** [...]
- **Not done:** [priority order]
- **In flight:** [half-finished work and where it stopped]

## Traps & guardrails
- [non-obvious gotchas]
- **Key files:** [absolute paths, one-line role each]
- **Do not:** [approval gates, off-limits items]
```

## Step 2: Emit the pointer (same turn)

Output exactly this, followed only by the Step 4 recap:

````
Open: [<workspace-root>/temp/handoff-[filename].md](temp/handoff-[filename].md)

```
[Topic]. Read temp/handoff-[filename].md and continue from "First action". This is a quick handoff: verify paths and state before acting on them.
```
````

- The topic phrase comes first in the code block (it becomes the cold session's title) and matches the file's H1 verbatim.
- Inside the code block use the plain relative path, not a markdown link (a link renders as raw syntax inside a code fence).
- Do not paste the file contents into chat.

## Step 3: The topic is closed here

From now on the handed-off topic is owned by the cold session. Never list it as open in any later summary in this session, and do not resume it here unless the user explicitly asks.

## Step 4: End with a short recap

Directly after the pointer block, add a brief recap of this session from context (no extra tool calls):

- **Done:** what landed, with the handed-off topic listed as "handed off to a cold session".
- **Still open:** a numbered list of anything else unfinished, never the handed-off topic. This list is the last thing in the message.
