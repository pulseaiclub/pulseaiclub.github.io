---
title: Interactive mode (TUI)
description: The terminal UI — editor features, keyboard shortcuts, slash commands, CLI commands, and themes.
group: Using phi
order: 3
---

`phi` starts the TUI: a chat transcript on top, an editor at
the bottom, and a footer with the current activity. When a newer release is
available, the footer shows a hint like `0.2.0 available · phi update`.

![phi TUI](/assets/img/image.png)

Assistant output is rendered as Markdown (CommonMark/GFM): headings, emphasis,
strikethrough, links, blockquotes, lists, task checkboxes, and tables are
styled with the active theme; fenced code blocks get a muted language caption
and per-language syntax highlighting. Structural markers (`#`, backticks,
`*`) are stripped.

## Editor

- `@` — fuzzy file mention picker (type `@` and start typing a path)
- `/` — slash command picker (`/sessions`, `/new`, `/fork`, `/compact`,
  `/branch`, `/diff`, `/code`, `/skill`, `/shot`), plus any registered by
  extensions
- `?` — shortcut help picker (lists `/`, `!`, `@`, and key bindings; `Esc` closes)
- `!command` — run a shell command locally and stream its output into the
  transcript (see [Commands](#commands))
- `Ctrl+K` — command palette: settings → model / theme / agents (incl.
  per-role models) / thinking / debug, plus extension management
  (`extensions`); use `/skill` to select a skill

## Keyboard shortcuts

| Key | Action |
| -------------- | ------------------------------- |
| `Ctrl+C` | Quit phi |
| `Esc` | Cancel the running agent / close pickers |
| `Ctrl+K` | Toggle the command palette |
| `Ctrl+A` | Jump to the start of the line |
| `Ctrl+E` | Jump to the end of the line |
| `Ctrl+U` | Clear the composer input, images, and skills |
| `Ctrl+V` | Paste text, or attach an image from the clipboard |
| `Shift+Enter` | Insert a newline in the composer (`Alt+Enter` works too) |
| `Ctrl+Shift+C` | Copy the selected transcript text |

Themes: `Dark` (default), `Darcula`, `Pink`, and `Terminal`, switchable from
the palette under settings → theme.

## Commands

Commands typed inside the TUI:

| Command | Description |
| ------------------ | --------------------------------------------- |
| `/sessions` | Browse and resume sessions for this directory |
| `/new` | Start a fresh empty session |
| `/fork` | Copy this session at its current point into a new one |
| `/compact` | Compact the context now instead of waiting for the threshold |
| `/branch` | Switch the working branch (picker, or `/branch <name>`) |
| `/diff` | Full-screen git review — see [Diff review](#diff-review) |
| `/code` | Full-screen source viewer — see [Code viewer](#code-viewer) |
| `/skill` | Attach a skill to the next turn |
| `/shot` | Insert a saved prompt draft |
| `!command` | Run a shell command locally, stream output into the transcript; `Esc` cancels it |

Extensions can register additional slash commands; built-in names win on a
collision.

`/shot` reads named prompt drafts from `~/.phi/shots.md` and, optionally,
`<project>/.phi/shots.md`; both files are reloaded on every invocation.

`!!command` works like `!command` but also adds the output to the model
context for the next turn (the transcript row is marked `· ctx`).

In the TUI, `!command` runs locally via `bash -c` — outside the agent loop. It
doesn't count toward agent busy state, and the running command can be cancelled
with `Esc` without touching an in-flight agent turn.

## CLI commands

Run these from your shell:

| Command | Description |
| ------------------ | --------------------------------------------- |
| `phi` | Start the interactive TUI |
| `phi run -p "…"` | Run one agent loop headlessly |
| `phi update` | Download and install the latest GitHub release |
| `phi update --check` | Query the latest release without installing |
| `phi sessions` | List persisted sessions for this directory |
| `phi sessions fork <id>` | Copy a session at its current point, print the new id |
| `phi sessions remove <id>` | Delete a session (alias `rm`; id prefix ok) |
| `phi config` | Edit `~/.phi/config.yaml` in a terminal UI — see [Configuration](/docs/configuration/) |
| `phi mcp …` | Manage MCP servers (`list`, `add`, `remove`, `call`, `doctor`) — see [MCP](/docs/mcp/) |
| `phi plugin …` | Install, list, update, or remove extensions — see [Extensions](/docs/extensions/) |

## Diff review

`/diff` opens a full-screen git review inside the TUI — read the change, leave
line notes, then hand them to the agent without leaving the terminal.

![phi diff review](/assets/img/diff-new.png)

The grammar is one optional mode plus zero or more `@path` filters:

```
/diff [local|staged|last] [@path ...]
```

| Command | What opens |
| --- | --- |
| `/diff` | A searchable picker of changed files |
| `/diff local` | Every uncommitted change — staged, unstaged, and untracked |
| `/diff staged` | Staged changes |
| `/diff last` | The most recent commit |
| `/diff local @path` | Only that file; `@` comes from file completion |
| `/diff staged @a.go @b.go` | Staged changes in two files |

Paths are literal pathspecs, so a file named like a branch stays a file. Any
other argument is rejected with a short message that names the accepted modes.
Custom revisions and raw git commands are not part of `/diff`; run them through
`!git ...` instead.

The slash picker inserts `/diff` plus a trailing space into the composer;
submit to open. Inside the overlay: `j` / `k` move, `s` toggles side-by-side,
`/` searches (hits wash inside the rows, `n`/`N` step hit-wise with a `2/5`
counter, smartcase), `i` adds or edits a note, `x` deletes, `a` sends the notes
to the agent, `?` shows help, `q` / `Esc` close. Notes are scoped to one file
in one repository and live in the overlay's memory only — nothing is written to
disk.

## Code viewer

![phi code viewer](/assets/img/code.png)

`/code` opens a searchable file picker; selecting a file opens a full-screen
source viewer. Explicit `/code <path>[:line]` and `/code @path` skip the
picker. The viewer has syntax highlighting, a CJK-aware caret (`j`/`k`,
`h`/`l`, `gg`/`G`, and Vim word motions `w`/`W`/`b`/`B`), in-file search
(`/` washes every hit, `n`/`N` step hits, smartcase), and `:line` to jump
to a line. Press `v` for lines or `p` for the paragraph under the caret, then
`a` to hand the selection to the chat input as a `path:12-18` reference the
model reads. The pane reads files itself and refuses sensitive paths
(`~/.ssh`, `.env`, …), binaries, and files over 8 MiB with a toast.

Mermaid sources (`*.mmd`, `*.mermaid`, `*.flow`) draw instead of showing text:
the pane renders them full-screen as Unicode art fitted to the terminal and
painted with the theme's colors. `s` swaps the drawing for the Mermaid source,
`c` copies the source, `h`/`l` pan a drawing wider than the terminal. A file
that cannot be read or drawn opens on its reason instead of closing.

`Esc` closes, or cancels a search back to where `/` was pressed; `q` also
closes. The status row shows the path, caret and line count while reading, the
selection size while `v` is active, and the match counter (`2/5`) while a
search is live.

## Branch switching

![phi branch picker](/assets/img/branch.png)

`/branch` opens the branch picker for the working directory: branch name plus
its most recent commit, `●` marks the branch HEAD is on. Rows run current,
recent (reflog), other local, then remote-tracking. Enter runs `git switch`
off the UI goroutine; a remote row checks out its tracking local branch.
`/branch <name>` skips the picker — switches to that branch, or creates it
from HEAD when no branch carries the name yet. `/branch <name> <base>`
creates the branch off `<base>` (local or remote-tracking) instead.

Uncommitted work is never touched: git refuses rather than lose it, and its
reason is toasted verbatim. Switching is blocked while a reply or command is
running, and while a merge, rebase, cherry-pick, revert, or bisect is
unfinished. In the picker, `Ctrl+X` then `Y` deletes a local branch, merged or
not, and refreshes in place; the checked-out branch and branches used by
another worktree are refused.

## Shots

Shots are named prompt drafts for `/shot`. They live in `~/.phi/shots.md` and,
optionally, `<project>/.phi/shots.md`. Project shots are listed first and
replace global shots with the same name. Both files are reloaded each time
`/shot` runs.

```markdown
# Shots

## Simplify

Read this diff and look for simplification opportunities.

## Review

Review this change for correctness and focused tests.
```

A level-two heading names a shot; its body, up to the next level-two heading,
is the complete prompt. Lower-level headings and `##` lines inside fenced code
blocks remain part of the prompt. Text before the first shot is documentation
only. Names must be unique within each file, and every shot needs a non-empty
body. The picker previews the prompt itself — there is no separate description.
Picking a shot appends its prompt to the current composer draft without
submitting it.

## Skills picker

![phi skills picker](/assets/img/skills.png)

`/skill` opens a filterable list of skills; accepting a row attaches the skill
to the next turn. Skills live outside the Ctrl+K palette now.
