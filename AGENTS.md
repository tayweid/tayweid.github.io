# tayweid.github.io

Taylor's site: the home page, and `course-assets/`, the shared stylesheet,
renderer, checker and editor that every course site loads.

`CLAUDE.md` only imports this file, so Claude Code and Codex read the same
instructions.

## Where his decisions are

His decisions are archived in the Graphite repo, beside this one. If
`../Graphite` is not there, say so and carry on; do not recreate it.

- **The interface and the code** (look, layout, navigation, the course
  editor, the renderer and checker, how to work on them):
  `../Graphite/apps/`. Before changing any of it, read
  `../Graphite/apps/README.md`, then `preferences/workflow.md` and the other
  files in `preferences/`.
- **What a course page holds and how it is posted**:
  `../Graphite/materials/`, mainly `preferences/course-site.md`.
- **Values** (colors, type, layout constants): `../Graphite/tokens.json` and
  `../Graphite/docs/web.md`. `_Style_Guide.md` here points to that page and
  holds what is local to this repo.

## Recording a decision

When Taylor states, corrects or approves a preference, record it right then,
before carrying on, not at the end of the session: the log entry and the
matching file in `preferences/`, in the archive it belongs to. Each
archive's README gives the entry format. Quote him exactly.

- `../Graphite/apps/log/` is one file per day, `yyyy_mm_dd.md`, with a
  section per tool and machine. Write only in your own section.
- `../Graphite/materials/log/` is one file per month.

Commit the change in Graphite. Do not push; Taylor pushes.

## In this repo

- `course-assets/` is shared. Change it only if every course site that
  loads it is unaffected, and check the others.
- Commit only when Taylor says so, and only the files for the change in
  hand. Never push.
- Do not edit `_Style_Guide.md` to match an archive, or the reverse; record
  the disagreement in the archive.
