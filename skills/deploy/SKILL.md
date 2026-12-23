---
name: deploy
description: >-
    Use when the user says "start a squadron" or "start a squad", runs /squadron:deploy,
    or asks the squadron leader to bring someone in — "deploy a helper", "bring in a
    skeptic", "add an infra specialist", "deploy a squadron member". Starts a
    color-named squadron led by this session (named <color>-leader) and deploys members
    as Claude Code agents in windows of the same tmux session. Not for deploying
    software, services or releases.
---

# Deploy

A squadron is a small team of Claude Code agents in one tmux session, one window per
member, named by a short color. This session is the leader. Generalists are numbered
(`red-1`, `red-2`) and run on Sonnet. Specialists, the skeptic included, carry their
specialty (`red-skeptic`, `red-infra`) and run on Opus. Members report in to the leader
by cross-session message.

Role briefs live in `roles/` next to this file (the skill's base directory).

## Start

Run when the user starts the squadron (`/squadron:deploy`, "start a squadron").

**1. Check this session's name.** Run this check by itself and read its result before
any other call. Until it passes, change nothing: no window renamed, no file written, no
member launched. Reads that ran alongside loading this skill are harmless.

```sh
p=$$; while [ "$p" -gt 1 ]; do
  [ "$(basename "$(ps -o comm= -p "$p")")" = claude ] && break
  p=$(ps -o ppid= -p "$p" | tr -d ' ')
done
jq -r '"NAME=\(.name // "")", "FOLDER=\(.cwd)"' "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/sessions/$p.json"
echo "TMUX=${TMUX:+yes}"
```

- If the name doesn't match `^[a-z]+-leader$` exactly (lowercase color, then `-leader`),
  stop. Tell the user: "Rename this session `<color>-leader` with `/rename` (for example
  `/rename red-leader`), then run `/squadron:deploy` again." Do nothing else: no window
  renamed, no role taken.
- If `TMUX` is not `yes`, stop. Tell the user: "squadron needs tmux: start Claude inside
  a tmux session."

The color is the name without `-leader`. `FOLDER` is the squadron's folder: use that
value for every member, even if your shell has since moved, for example into a worktree.

**2. Name the window.**

```sh
tmux rename-window -t "$TMUX_PANE" <color>-leader
```

**3. Take the role.** Read `roles/leader.md` and act on it from now on, replacing
`{{color}}` with the color.

**4. Report or deploy.** If the user's request already names members ("start a squadron
with a helper and a skeptic"), go straight to Deploy a member for them. Otherwise tell
the user the `<color>` squadron is up with no members yet, and how to deploy one. Deploy
nobody they haven't asked for.

## Deploy a member

Only when the user asks. If this session hasn't started a squadron yet, run Start first;
it carries the name check. For several members at once, settle every name in step 1,
then do steps 2 and 3 for each.

**1. Pick the roles and names.**

| The user asks for                            | Role file       | Name                                                      |
| -------------------------------------------- | --------------- | --------------------------------------------------------- |
| a helper, hand, generalist, another one      | `generalist.md` | `<color>-<n>`: the lowest n ≥ 1 not already a window name |
| a skeptic, inspector, devil's advocate       | `skeptic.md`    | `<color>-skeptic`                                         |
| any other specialty (infra, security, docs…) | `specialist.md` | `<color>-<specialty>`, lowercase, hyphenated              |

If the request doesn't say which members ("a full squad"), ask the user which roles they
want. Don't infer them from notes or an earlier squadron.

List the window names in this tmux session. Run this by itself and read the result
before you settle any name, write a brief or create anything:

```sh
tmux list-windows -t "$TMUX_PANE" -F '#{window_name}'
```

If a specialist's name is already a window, stop and ask the user what they want (a
second one, a different name, or the existing one) before creating anything.

**2. Write the details.** The role file goes to the member as it is; don't copy or edit
it. You write only what's particular to this member. Make one temp folder for the batch:

```sh
mktemp -d -t squadron-<color>
```

With the Write tool, write `<name>.md` there. Never inline the text into a shell
command: quotes, `$` and backticks would be mangled.

```markdown
- Name: <name>
- Squadron: <color>
- Leader: <color>-leader
- Folder: <the squadron's folder, from the name check>
- Focus: <specialist only>
- Flavor: <only if the user gave one>
```

- **Focus** is one paragraph, written by you from the user's request: what this
  specialty owns, what it watches for, what it leaves to others.
- **Flavor** is the user's flavor line ("flavor: …"), verbatim.

Leave out the lines that don't apply.

**3. Launch.** Open a window in this session, in the squadron's folder, and type the
command into its shell. Typing into the shell matters: it loads the folder's environment
first, and tmux sees `claude` as the pane's command. `CONFIG` then puts the member on
this session's Claude config, whatever the shell loaded: on any other, it can't message
you. The shell joins the role file and the details into one brief.

```sh
SESSION=$(tmux display -p -t "$TMUX_PANE" '#{session_id}')
NAME=<name>; MODEL=<sonnet for a generalist, opus for a skeptic or specialist>
ROLE=<role file, full path>; DETAILS=<details file, full path>
FOLDER='<the squadron folder, same as in the details file>'
if [ -n "$CLAUDE_CONFIG_DIR" ]; then CONFIG="CLAUDE_CONFIG_DIR='$CLAUDE_CONFIG_DIR'"; else CONFIG="-u CLAUDE_CONFIG_DIR"; fi
tmux new-window -d -t "$SESSION:" -n "$NAME" -c "$FOLDER"
tmux send-keys -t "$SESSION:=$NAME" "env $CONFIG claude -n $NAME --model $MODEL \"\$(cat '$ROLE' '$DETAILS')\"" Enter
```

Members use the user's default permission mode, whatever mode this session is in. If the
user asks for another, add `--permission-mode <mode>` after `--model $MODEL`
(`claude --help` lists the modes). Never choose one yourself, and use
`bypassPermissions` only when the user names it.

**4. Confirm.** After a few seconds, each new window's command should be `claude`:

```sh
tmux list-windows -t "$TMUX_PANE" -F '#{window_name} #{pane_current_command}'
```

That proves only that the process started. Then call ListAgents: a member is listed only
when messages between you will work. If a window shows `claude` but the member isn't
listed, look at the window as below. It may still be starting or waiting at a prompt. If
it's past both and still not listed, tell the user it can't be reached.

Tell the user who launched, and that a member in a prompting mode can stop and wait for
approval in its own window.

The member's check-in message is the sign it's ready for work. Run `sleep 300` in the
background, and stop it once everyone has checked in. If it ends first, look at the
window of anyone who hasn't. Look right away if a window shows a shell instead of
`claude`:

```sh
tmux capture-pane -p -t "$(tmux display -p -t "$TMUX_PANE" '#{session_id}'):=<name>"
```

Tell the user what it shows: a trust or permission prompt, an error, or still working.
Don't answer prompts for them, launch a replacement, or assign work to a member that
hasn't checked in.

## Recall

There's no command. To recall a member, the user closes its window.
