---
name: squad
description: >-
    Use when the user says "start a squad", runs /squad, or asks the squad leader to
    bring someone in — "add a helper", "bring in a skeptic", "start an infra
    specialist", "add a squad member". Starts a color-named squad led by this session
    (named <color>-leader) and adds members as Claude Code agents in windows of the same
    tmux session.
---

# Squad

A squad is a small team of Claude Code agents in one tmux session, one window per
member, named by a short color. This session is the leader. Generalists are numbered
(`red-1`, `red-2`), specialists carry their specialty (`red-skeptic`, `red-infra`), and
every member runs on Sonnet. Members report in to the leader by cross-session message.

Role briefs live in `roles/` next to this file (the skill's base directory).

## Start

Run when the user starts the squad (`/squad`, "start a squad").

**1. Check this session's name.** Make this check your only tool call, and read its
result before you do anything else. Don't batch it with other calls: not the role file,
not project files. If the check fails, nothing after it may have run.

```sh
p=$$; while [ "$p" -gt 1 ]; do
  [ "$(basename "$(ps -o comm= -p "$p")")" = claude ] && break
  p=$(ps -o ppid= -p "$p" | tr -d ' ')
done
jq -r '.name // ""' "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/sessions/$p.json"
echo "TMUX=${TMUX:+yes}"
```

- If the name doesn't match `^[a-z]+-leader$` exactly (lowercase color, then `-leader`),
  stop. Tell the user: "Rename this session `<color>-leader` with `/rename` (for example
  `/rename red-leader`), then run `/squad:squad` again." Do nothing else: no window
  renamed, no role taken.
- If `TMUX` is not `yes`, stop. Tell the user: "squad needs tmux: start Claude inside a
  tmux session."

The color is the name without `-leader`.

**2. Name the window.**

```sh
tmux rename-window -t "$TMUX_PANE" <color>-leader
```

**3. Take the role.** Read `roles/leader.md` and act on it from now on, replacing
`{{color}}` with the color.

**4. Report.** Tell the user the `<color>` squad is up with no members yet, and how to
add one. Add nobody until they ask.

## Add a member

Only when the user asks. If this session hasn't started a squad yet, run Start first; it
carries the name check.

**1. Pick the role and name.**

| The user asks for                            | Role file       | Name                                                      |
| -------------------------------------------- | --------------- | --------------------------------------------------------- |
| a helper, hand, generalist, another one      | `generalist.md` | `<color>-<n>`: the lowest n ≥ 1 not already a window name |
| a skeptic, inspector, devil's advocate       | `skeptic.md`    | `<color>-skeptic`                                         |
| any other specialty (infra, security, docs…) | `specialist.md` | `<color>-<specialty>`, lowercase, hyphenated              |

List the window names in this tmux session. Run this by itself and read the result
before you settle the name, read a role file or create anything:

```sh
tmux list-windows -t "$TMUX_PANE" -F '#{window_name}'
```

If a specialist's name is already a window, stop and ask the user what they want (a
second one, a different name, or the existing one) before creating anything.

**2. Write the brief.** Copy the role file and replace:

| Placeholder  | Value                                                                                                                                            |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `{{color}}`  | the color                                                                                                                                        |
| `{{name}}`   | the new member's name                                                                                                                            |
| `{{leader}}` | `<color>-leader`                                                                                                                                 |
| `{{folder}}` | this session's working folder                                                                                                                    |
| `{{focus}}`  | specialist only: one paragraph, written by you from the user's request — what this specialty owns, what it watches for, what it leaves to others |
| `{{flavor}}` | the user's flavor line, verbatim, if they gave one ("flavor: …"); otherwise empty                                                                |

Make a temp folder for it:

```sh
mktemp -d -t squad-<name>
```

Then write the brief to `brief.md` in that folder with the Write tool. Never inline the
text into a shell command: quotes, `$` and backticks would be mangled.

**3. Launch.** Open a window in this session, in this folder, and type the command into
its shell. Typing into the shell matters: direnv sets the right Claude config for the
folder, and tmux sees `claude` as the pane's command.

```sh
SESSION=$(tmux display -p -t "$TMUX_PANE" '#{session_id}')
NAME=<name>; BRIEF=<brief file>
tmux new-window -d -t "$SESSION:" -n "$NAME" -c "$PWD"
tmux send-keys -t "$SESSION:=$NAME" "claude -n $NAME --model sonnet \"\$(cat $BRIEF)\"" Enter
```

**4. Confirm.** After a few seconds, the window's command should be `claude`:

```sh
tmux list-windows -t "$TMUX_PANE" -F '#{window_name} #{pane_current_command}'
```

Tell the user who joined. The member reports in by message when it has oriented; that
check-in is the sign it's ready for work. If the window shows `zsh` instead of `claude`,
capture the pane (`tmux capture-pane -p -t "$SESSION:=$NAME"`) and tell the user what it
says.

## Dismissing

There's no command. The user closes a member's window.
