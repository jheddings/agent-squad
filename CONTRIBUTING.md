# Contributing

## Structure

- `.claude-plugin/`: the plugin manifest and the marketplace manifest.
- `skills/squad/SKILL.md`: how the leader starts a squad and adds members.
- `skills/squad/roles/`: the brief each kind of member starts with. `{{placeholders}}`
  are listed in `SKILL.md`; keep the two in step.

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
tmux -L squadtest new-session -s test
claude -n teal-leader --plugin-dir <path to this repo>
```

Check that:

- `/squad:squad` stops when the session isn't named `<color>-leader`, or isn't in tmux
- a helper takes the lowest free number
- a second skeptic makes the leader ask first
- a flavor line with quotes, `$` and backticks arrives intact
- each new member checks in with the leader

Members are real agents. Finish with `tmux -L squadtest kill-server`.

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org/), for example
`fix(squad): …`.
