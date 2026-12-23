# squadron

A Claude Code plugin for running a small team of agents in one tmux session.

A **squadron** is named by a short color — `red`, `gold`, `blue`, `green`. It starts
with its leader, the agent you work with, and grows only when you ask:

| Member     | Name                                     | Model                          |
| ---------- | ---------------------------------------- | ------------------------------ |
| Leader     | `red-leader`                             | whatever you set with `/model` |
| Generalist | `red-1`, `red-2`, … (lowest free number) | Sonnet                         |
| Specialist | `red-skeptic`, `red-infra`, …            | Opus                           |

Each member is a window in the leader's tmux session, named after the member. New
members report in to the leader by cross-session message.

## Requirements

- [tmux](https://github.com/tmux/tmux): each member runs in its own window.
- [jq](https://jqlang.org/): the skill uses it to check the session's name.

## Starting a squadron

1. In tmux, open Claude in the project folder and pick the leader's model with `/model`.
2. Rename the session to `<color>-leader`, e.g. `/rename red-leader`.
3. Run `/squadron:deploy`.

The skill refuses to start unless the session is named `<color>-leader` and is running
inside tmux.

Then ask the leader in plain words: "deploy a helper", "bring in a skeptic", "add an
infra specialist". Add "flavor: …" to give members a voice, e.g. "flavor: talk like the
stokers of a steam boiler".

You can also do it in one go: "start a squadron with two helpers and a skeptic".

In a git repo, members make their changes in their own worktrees, so they can work on
different branches at once.

Members start in your default permission mode. If that mode prompts, a member can sit
waiting for approval in its own window. To choose another, say so when you add one: "add
a helper in acceptEdits mode".

To recall a member, close its window.

## Install

```sh
/plugin marketplace add jheddings/squadron
/plugin install squadron@squadron
```

If you use more than one Claude config folder, install it in each.
