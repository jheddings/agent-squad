---
name: squad
description: Use when Jason says "start a squad", runs /squad, or asks the squad leader to bring someone in — "add a helper", "bring in a skeptic", "start an infra specialist", "add a squad member". Starts a color-named squad led by this session (named <color>-leader) and adds members as Claude Code agents in windows of the same tmux session.
---

# Squad

A squad is a small team of Claude Code agents in one tmux session, one window
per member, named by a short color. This session is the leader. Generalists
are numbered (`red-1`, `red-2`), specialists carry their specialty
(`red-skeptic`, `red-infra`), and every member runs on Sonnet. Members report
in to the leader by cross-session message.

Role briefs live in `roles/` next to this file (the skill's base directory).

## Start

Run when Jason starts the squad (`/squad`, "start a squad").

**1. Check this session's name.** Find this session's record and read its
name:

```sh
p=$$; while [ "$p" -gt 1 ]; do
  [ "$(basename "$(ps -o comm= -p "$p")")" = claude ] && break
  p=$(ps -o ppid= -p "$p" | tr -d ' ')
done
jq -r '.name // ""' "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/sessions/$p.json"
echo "TMUX=${TMUX:+yes}"
```

- If the name doesn't match `^[a-z]+-leader$` exactly (lowercase color, then
  `-leader`), stop. Tell Jason: "Rename this session `<color>-leader` with
  `/rename` (for example `/rename red-leader`), then run `/squad` again." Do
  nothing else: no window renamed, no role taken.
- If `TMUX` is not `yes`, stop. Tell Jason: "squad needs tmux: start Claude
  inside a tmux session."

The color is the name without `-leader`.

**2. Name the window.**

```sh
tmux rename-window -t "$TMUX_PANE" <color>-leader
```

**3. Take the role.** Read `roles/leader.md` and act on it from now on,
replacing `{{color}}` with the color.

**4. Report.** Tell Jason the `<color>` squad is up with no members yet, and
how to add one. Add nobody until he asks.

## Add a member

Only when Jason asks. If this session hasn't started a squad yet, run Start
first; it carries the name check.

**1. Pick the role and name.**

| Jason asks for | Role file | Name |
| --- | --- | --- |
| a helper, hand, generalist, another one | `generalist.md` | `<color>-<n>`: the lowest n ≥ 1 not already a window name |
| a skeptic, inspector, devil's advocate | `skeptic.md` | `<color>-skeptic` |
| any other specialty (infra, security, docs…) | `specialist.md` | `<color>-<specialty>`, lowercase, hyphenated |

List the window names in this tmux session:

```sh
tmux list-windows -t "$TMUX_PANE" -F '#{window_name}'
```

If a specialist's name is already a window, stop and ask Jason what he wants
(a second one, a different name, or the existing one) before creating
anything.

**2. Write the brief.** Copy the role file and replace:

| Placeholder | Value |
| --- | --- |
| `{{color}}` | the color |
| `{{name}}` | the new member's name |
| `{{leader}}` | `<color>-leader` |
| `{{folder}}` | this session's working folder |
| `{{focus}}` | specialist only: one paragraph, written by you from Jason's request — what this specialty owns, what it watches for, what it leaves to others |
| `{{flavor}}` | Jason's flavor line, verbatim, if he gave one ("flavor: …"); otherwise empty |

Write it to a temp file with the Write tool, never by inlining the text into a
shell command:

```sh
mktemp -t squad-<name>
```

**3. Launch.** Open a window in this session, in this folder, and type the
command into its shell. Typing into the shell matters: direnv sets the right
Claude config for the folder, and tmux sees `claude` as the pane's command.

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

Tell Jason who joined. The member reports in by message when it has oriented;
that check-in is the sign it's ready for work. If the window shows `zsh`
instead of `claude`, capture the pane (`tmux capture-pane -p -t
"$SESSION:=$NAME"`) and tell Jason what it says.

## Dismissing

There's no command. Jason closes a member's window himself.
