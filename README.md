# lab-notes: stop Claude from repeating last week's mistakes

Every Claude Code session starts fresh. The bug that cost you an hour on Tuesday comes right back on Friday, because
the lesson lived in a chat that's gone. Stuffing every lesson into `CLAUDE.md` doesn't scale either: it loads every
session, bloats, and gets skimmed.

This skill sets up a project memory in three layers:

| Layer | Where | Loaded | Holds |
|---|---|---|---|
| Standing rules | `CLAUDE.md` | every session | a short list of rules distilled from many notes |
| Index | `CLAUDE.md` | every session | one line per note: date and title |
| Archive | the project's own `<project>-lab-notes` skill | only when relevant | every note in full |

When something costs real time, Claude writes a dated note: what happened, the exact symptom, and the lesson for the
whole category of mistake, not just the one instance. When notes repeat a lesson, it becomes a standing rule. Before
building, debugging or calling work done, Claude reads the notes that match.

Built by Jason Cumbers.

## Install

Requires [Claude Code](https://claude.com/claude-code). macOS or Linux.

```bash
git clone https://github.com/jasoncumbers/claude-lab-notes.git
cd claude-lab-notes
./install.sh
```

This copies one folder: `~/.claude/skills/lab-notes/` (or into `$CLAUDE_CONFIG_DIR` if you set it).

## Use

In a project, in a new Claude Code session:

```
set up lab notes for this project
add a lab note about what just happened
what have we learned about the payments code?
```

Setup copies the archive template into the project's `.claude/skills/<project>-lab-notes/` and adds a short section to its
`CLAUDE.md`. Both are plain markdown you can read and edit, and they live in your repo, so they're versioned with
the code.

## Uninstall

```bash
./uninstall.sh
```

Lab Notes already written into your projects stay there.

## License

MIT. See [LICENSE](LICENSE).
