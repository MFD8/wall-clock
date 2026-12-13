---
name: wall-clock
description: "Time awareness for AI agents: a one-time setup that ties the agent to the computer's clock with a three-point rule and two one-line hooks. For agents that guess the time, treat a session as a day, say good night unasked, or lose dates after compaction. Run only when the user asks for the wall-clock setup. Not a timer or scheduler."
license: MIT
compatibility: "Any agent that loads an instruction file in every session; the hooks need an agent with prompt hooks (tested with Claude Code). Uses the date command."
---

# Wall clock

An agent sees no clock, so it guesses: a long talk becomes "hours", "let's
wrap up" becomes "good night". Set up two things, once: a rule, and a hook
that shows the time. Change nothing else.

## 1. The rule

Add this to the instruction file you load in every session, at user level:
`~/.claude/CLAUDE.md`, an `AGENTS.md`, or your own equivalent. If it is already
there, update it. Follow the file's own conventions. Not sure which file? Ask.

```markdown
## Time

- You have no clock. The time, the date, the time of day and how long something
  took come from the `date` command or the newest time shown with a message,
  never from the length of the conversation, the work done or what was said.
  In a long task, run it again. How long something took is the difference of
  two readings — the time shown with the message that started it and `date`
  run just before saying it — never an estimate from the amount of work.
  Not checked means not known.
- A session is not a day. "Let's wrap up" ends the session and nothing more.
  Say "this session" and "next session", or give the date.
- No "good night", "it's late" or "get some rest", whatever the clock says,
  unless the user says it first.
```

## 2. The hooks

Two one-line hooks: `date` whenever the user sends a message, with its output
visible to you, and a note before the conversation is compacted, so that the
summary keeps the dates. In Claude Code, merge this into
`~/.claude/settings.json`, keeping the hooks already there. Change nothing else
in the file, and do not repeat its other contents: they may hold keys.

```json
{
  "hooks": {
    "UserPromptSubmit": [
      { "hooks": [{ "type": "command", "command": "date" }] }
    ],
    "PreCompact": [
      { "hooks": [{ "type": "command", "command": "echo 'Keep the date of every piece of work and every decision in the summary.'" }] }
    ]
  }
}
```

Another agent: the same commands in its own hook format, checked against its
documentation. No such hooks? Skip this step; the rule works alone.

## 3. Check

Run `date` once and make sure the settings file still parses. If the time is
not the user's local time, as on a remote machine set to UTC, ask for their
time zone and add it to the rule. Then tell the user which files changed and
that this skill's folder can be deleted.

To undo: remove the rule and the hooks.
