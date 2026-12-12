# wall-clock

An AI agent sees no clock, so it guesses the time from the conversation: a long
session becomes "hours", "let's wrap up" becomes "good night, see you
tomorrow". wall-clock ties the agent's sense of time to the computer's clock
with a three-point rule and two one-line hooks.

## Install

Tell your agent:

> Read https://github.com/MFD8/wall-clock/releases/latest/download/SKILL.md and do what it says.

If your agent cannot open that download link, give it the plain file instead:
https://raw.githubusercontent.com/MFD8/wall-clock/main/SKILL.md

With the [skills CLI](https://skills.sh/mfd8/wall-clock/wall-clock):
`npx skills add MFD8/wall-clock`, then ask your agent to run the wall-clock
setup. In Claude Code you can also copy this folder to
`~/.claude/skills/wall-clock` and type `/wall-clock`. The setup runs once;
afterwards the folder can be deleted.

## What it sets up

1. **A rule** in the instruction file your agent loads in every session
   (`~/.claude/CLAUDE.md`, an `AGENTS.md`, or its own equivalent):
   - the time comes from the clock, never from the length of the conversation;
   - a session is not a day;
   - no "good night" or "get some rest" unless the user says it first.
2. **Two hooks**, where the agent supports them:
   - `date` with every user message, so each message carries the real time;
   - a note before the conversation is compacted, so the summary keeps the
     dates.

No scripts and no dependencies. The rule costs about 150 tokens per session,
the clock line about 20 tokens per message.

## Questions

### Why does my agent treat a session as a day?

It sees the date the session started and nothing after it. When you say
"let's wrap up", it assumes the day is over. With the clock on every message
and the rule, it says "this session" or gives the date.

### Does my agent notice when a new day starts?

With the clock line, yes. In tests it kept the dates right past midnight,
after a weekend and across a five-hour pause within one day.

### Why does my agent lose track of days in a long session?

Compaction. When the conversation is summarised, the dates go. In a test the
agent then said it had "no record of yesterday" and called two days' work
"today's"; with the one-line note before compaction it kept the two days
apart (one run each).

### Does it work with agents other than Claude Code?

The rule works with any agent that reads an instruction file. Hooks depend on
the agent: the setup checks its documentation and skips them if there are
none.

## Tested

**Tested** with Claude Code (Opus 5.5) on Windows: dates stay right across
midnight, a weekend and a long pause; after compaction the dates survive (one
run). **Not tested:** other agents, macOS and Linux. Security scan: no
scripts, no network; the one finding is the write to the agent's settings
file, which is the skill's purpose. Details, including what could not be
tested: [TESTS.md](TESTS.md).

## Undo

Remove the "Time" section from the instruction file and the two hooks from the
settings.

## Related

About 60 projects give agents a sense of time; most add a timestamp to every
prompt. This one adds the compaction note and the session rule, needs only the
`date` command, and says what was and was not tested. The nearest are
[semanticpixel/claude-time-context](https://github.com/semanticpixel/claude-time-context)
(Claude Code, with a wrap-up instruction in every prompt) and
[pro-vibe-coding/pvc-timestamp-hook](https://github.com/pro-vibe-coding/pvc-timestamp-hook)
(a skill that installs one timestamp hook).

## Licence

MIT, see [LICENSE](LICENSE). Made by [MFD8](https://mfd8.eu).
