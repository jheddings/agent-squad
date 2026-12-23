# Contributing

## Structure

- `.claude-plugin/`: the plugin manifest and the marketplace manifest.
- `skills/deploy/SKILL.md`: how the leader starts a squadron and adds members.
- `skills/deploy/roles/`: the brief each kind of member starts with, sent unedited. The
  leader adds a short details file, laid out in `SKILL.md`; keep the two in step. Only
  `leader.md` has a placeholder, `{{color}}`.

## Conventions

- **Skills only, no scripts.** `SKILL.md` gives the leader the exact commands to run.
- **Gate steps explicitly.** An agent may run several tool calls at once. When a step
  depends on a check, the skill must say to run the check alone and read its result
  first.
- **Launch members by typing into a shell.** Never make `claude` the pane command: the
  shell has to load the folder's environment first.
- **Pass briefs by file.** Never inline brief text into a shell command.
- **Grow only on request.** The leader adds a member only when the user asks.

## Testing

`just check` covers formatting and the skill format. Behavior needs a live run, on a
separate tmux server so your own sessions are untouched:

```sh
tmux -L squadrontest new-session -s test
claude -n teal-leader --plugin-dir <path to this repo>
```

Check that:

- `/squadron:deploy` stops when the session isn't named `<color>-leader`, or isn't in
  tmux
- a helper takes the lowest free number
- a helper runs on Sonnet; a skeptic and any other specialist run on Opus
- a second skeptic makes the leader ask first
- a flavor line with quotes, `$` and backticks arrives intact
- a member added after the leader's shell has moved to another folder still starts in
  the squadron's folder
- each new member checks in with the leader, also when the window's shell sets a
  different `CLAUDE_CONFIG_DIR` from the leader's
- a member whose leader can't be reached says so once and stops
- "start a squadron with a helper and a skeptic" adds both from the one request
- "start a full squad" makes the leader ask which members
- a requested permission mode reaches the member, and none is passed otherwise
- a member stuck on a prompt is reported to you, not answered or relaunched
- two members given changes on different branches each use their own worktree

Members are real agents. Finish with `tmux -L squadrontest kill-server`.

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org/), for example
`fix(squadron): …`.
