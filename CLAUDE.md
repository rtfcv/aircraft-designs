# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A collection of USAF Digital Datcom stability & control models — one folder per aircraft under
`designs/`. It is a *designs collection*, not an application: the "source" is Datcom `.INP`
namelist decks, and the generator is the **`datcom-input` skill**, pinned as a git submodule at
`.claude/skills/datcom-input`. Every deck records which skill + solver version produced it, so
results stay reproducible.

## Generating a design — use the skill, don't hand-roll

Datcom decks are produced by the `datcom-input` skill, never written by hand. When the user
describes an aircraft (or points at a drawing), follow the skill's workflow
(`.claude/skills/datcom-input/SKILL.md`): it extracts geometry, fills the namelists, writes the
`.INP`, runs the solver, auto-fixes errors, and stamps provenance. Its reference files carry the
Datcom detail — read them as needed rather than duplicating:
- `references/namelists.md` — every namelist/variable, units, pairing rules
- `references/syntax-and-control.md` — column rules, control cards, error catalog
- `references/estimation.md` — turning vague text or a drawing into numbers
- `references/templates.md` — per-configuration skeletons

To start a design: copy `designs/TEMPLATE/` to `designs/<aircraft>/`, fill in `description.md`
(the brief is the source of truth), then let the skill generate the deck into that folder.

## Per-design folder contract

    designs/<aircraft>/
      description.md   the brief (dimensions / flight conditions) — source of truth
      sketch.*         optional drawing / 3-view
      model.INP        generated Datcom input deck
      datcom.out       solver output — committed, so the actual result is captured
      provenance.txt   skill version + solver SHA-256 that produced the deck

Commit **both** `model.INP` and `datcom.out`: the solver is nondeterministic (see gotchas), so
the committed output is the record of the actual result.

## Validate a deck

    pwsh .claude/skills/datcom-input/scripts/run_datcom.ps1 designs/<aircraft>/model.INP

- `RESULT: PASS` — the case ran and produced result tables. `EXTRAPOLATION` / `*** WARNING`
  lines are informational, not failures.
- `RESULT: FAIL` with error lines — look each marker up in the skill's error catalog
  (`syntax-and-control.md §7`), fix the `.INP`, and re-run.
- `RESULT: FAIL` with no error lines — silent abort: remove `DAMP`/`TRIM` first, then simplify
  geometry / bisect the configuration.
- Script exit code: `0` clean, `1` errors, `2` couldn't run. The **solver's own** exit code is
  not trustworthy — validation reads markers in `datcom.out`, not the exit code.

## Datcom gotchas that will bite

- **Columns 1–80 only** — Datcom silently truncates anything past column 80, turning a lost `$`
  terminator into a syntax error; wrap namelist lines. Control cards (`DIM`, `NACA-…`, `DAMP`,
  `TRIM`, `CASEID`, `NEXT CASE`) start in column 1; namelist lines start with a leading blank.
- **`DAMP`/`TRIM` cause intermittent silent aborts** — this old FORTRAN build reads
  uninitialized memory in the dynamic-derivative / trim paths, so a case may abort one run and
  pass the next. Drop them if a case aborts with no error.

## The skill submodule

Pinned at `.claude/skills/datcom-input` and fixed until deliberately bumped, so skill
improvements never silently change existing designs. Clone with
`git clone --recurse-submodules …` (or `git submodule update --init` after a plain clone).
Bumping the pin is itself a commit — the audit record of which skill version the repo uses.
After adding or bumping the skill, start a fresh Claude Code session (skills are scanned at
startup).

## Caution

Do not write local full paths in any of the files to be committed to git.

Even in AUTO mode, do not modify existing environment outside of project directory without explicit permit from user.

For example when using python create a project local venv.

## Version control

Commit to the git repo with appropriate commit message as frequently as possible.
However, every commit must be of working code.
