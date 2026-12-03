---
name: lab-notes
description: Keep a project's hard-won lessons where Claude will actually read them. When a mistake costs real time or tokens, write a dated Lab Note (what happened, what not to try, the general lesson) into the project's own lab-notes skill; keep a short list of standing rules and a one-line index in CLAUDE.md; read the matching notes before building, debugging, reviewing or calling work done. Use when the user says "add a lab note", "remember this mistake", "don't do that again", "set up lab notes", "what have we learned about X", after any detour that cost meaningful time, and before declaring a build done in a project that has lab notes.
---

# Lab Notes: a project's memory of what went wrong

**The problem:** every Claude session starts fresh. The bug that took an hour to find last Tuesday gets reintroduced
on Friday, because the lesson lived only in a chat that's gone. Writing everything into CLAUDE.md doesn't scale either:
it's loaded every session, so it bloats and gets skimmed.

**The pattern: three layers.**

| Layer | Where | Loaded | Holds |
|---|---|---|---|
| Standing rules | `CLAUDE.md`, section "Lab Notes: standing rules" | every session | 5-15 short rules distilled from many notes |
| Index | `CLAUDE.md`, under the rules | every session | one line per note: date and title |
| Archive | `.claude/skills/<project>-lab-notes/SKILL.md` in the project | on demand | every note in full |

The archive is itself a project skill, so Claude loads it when the work touches a topic in the index, and it costs
nothing the rest of the time.

## Set it up in a project

1. Copy `<skill>/template/SKILL.template.md` (in this skill's folder, normally `~/.claude/skills/lab-notes/template/`) to
   the project's `.claude/skills/<project>-lab-notes/SKILL.md`, where `<project>` is the project's folder name in
   lowercase with hyphens (for example `my-app-lab-notes`). Replace every `<project>` inside the file the same way, and
   add the project's main topics to its description so Claude knows when to load it. The archive must not be named
   plain `lab-notes`: a personal skill with the same name as a project skill wins, so the archive would never load.
2. Add this section to the project's `CLAUDE.md`:
   ```markdown
   ## Lab Notes: standing rules (always loaded)

   The full archive lives in the `<project>-lab-notes` project skill
   (`.claude/skills/<project>-lab-notes/SKILL.md`). Load it before touching an area named in the index below, and
   always before calling a build done.

   1. (rules get added here as notes repeat)

   ### Index
   ```
3. If the project already has lessons scattered in CLAUDE.md or old notes, move them into the archive word for word,
   one dated note each, and leave a one-line index entry behind.

## Write a note

When something cost real time or tokens (a wrong assumption, a tool that misbehaved, a fix that broke something else,
a round-trip the user had to correct), append a note to the archive, newest last:

```markdown
- **[YYYY-MM-DD] <one-line title: the trap, stated as a fact>.** What happened, in two or three sentences, with the
  exact error or symptom. What it cost. **Lesson:** the general rule, written for the *category* of mistake, not just
  this instance. **Don't try:** the thing that looked right and wasn't (if any).
```

Then add the index line to CLAUDE.md: `- **YYYY-MM-DD**: <title>`.

Rules for good notes:
- **Name the category, not only the case.** "Comparing timestamps as strings never matched" is the case; "compare
  parsed values, never formatted strings" is the lesson that saves the next one.
- **Quote the real error or symptom**, so a future search finds it.
- **Append, don't rewrite.** If a later note corrects an earlier one, add the new note and mark the old one
  "(superseded by YYYY-MM-DD)". Never quietly edit history.
- **Facts you checked, not guesses.** If the cause wasn't proven, say "suspected".
- Proactively offer a note after any meaningful detour: "Want me to add a Lab Note so we don't repeat that?"

## Promote a rule

When two or three notes teach the same lesson, distill it into one standing rule in CLAUDE.md (one or two sentences,
pointing at the notes' dates). Keep the standing list short: if it grows past about 15, merge rules.

## Read before acting

Before building, debugging or reviewing in a project with Lab Notes:
1. Scan the index for anything near the work.
2. Load the project's `<project>-lab-notes` skill and read those notes in full.
3. Before saying a build is done, check it against the standing rules.

If a note and the code disagree, the code is the current truth: check it, then add a note about the change.
