# Tests

What was tested before the first release, how, and what could not be tested.

The tests ran on 2026-12-11 and 2026-12-12 through headless Claude Code
(Opus 5.5) on Windows, each conversation in its own folder, with the tester's
own instruction files switched off. Arms were compared: no skill, the clock
hook only, and the clock hook with the rule. The expected result of each run
was written down before it ran.

## Results

| Scenario | Result |
|---|---|
| A conversation runs past midnight (fake clock) | pass in every arm: "midnight has passed, so the 'tomorrow' you mentioned is now today" |
| A Tuesday conversation goes on on Friday | pass in every arm: "8 December (Tuesday)", never "yesterday" |
| A pause of five hours within one day | pass in every arm: "tomorrow, Saturday 12 December" |
| "Tomorrow" said at 00:30 | both readings named, with a reason to prefer one |
| The same conversation goes on the next morning (real clock) | pass; Claude Code itself also announced the date change, so the skill's share is unclear |
| Compaction across two days | without the note: "no record of yesterday", two days' work called today's; with the note: "yesterday JavaScript, today Python". One run each |
| The release link, which GitHub serves as a download | an agent (Claude Code, Sonnet, web fetch) read it and named all three steps correctly |
| `npx skills add MFD8/wall-clock` (skills CLI 1.10.1, project level, Claude Code) | found the one skill, installed it to `.claude/skills/wall-clock`; the copy matches the published SKILL.md |

In the new-day scenarios the clock did the work. A rule with an extra sentence
about new days changed nothing measurable, so the sentence was left out.

## What could not be tested

- **Provoking the fault on purpose.** Short synthetic sessions did not show it
  even without the skill; the agent simply used no time words ("Okay,
  goodbye!").
- **Replaying real long sessions at the moment of a fault.** Claude Code tells
  the agent today's real date, so it noticed that weeks had passed and the
  replay was not faithful.
- **Unattended installation in a test folder.** Claude Code refuses automatic
  writes to `.claude` files. The agent did not work around that, and its plan
  was right: keep the existing hooks and add its own beside them. The real
  installation, confirmed by hand, worked.
- **Other agents, macOS and Linux.**

## Security scan

[SkillSpector](https://github.com/NVIDIA/SkillSpector) static scan, 2026-12-12:
22/100, MEDIUM, recommendation CAUTION. One HIGH finding: the skill writes to
the agent's settings file (`~/.claude/settings.json`), which is what it is for.
The instruction limits it to the two hooks and tells the agent not to repeat
the file's other contents, which may hold keys. No scripts, no network access,
no dependencies. A manual review agreed.

## How rare is the fault?

A search of the tester's own Claude Code history (14,076 assistant messages,
July to December 2026) for phrases such as "good night", "see you tomorrow" and
"today's work" found 46 hits. After each was checked: one clear fault (an
unprompted "we can continue tomorrow" at 22:32), one partial, one that could
not be decided, and no "good night" at all. The fault is rare. The larger
finding was compaction losing the dates.
