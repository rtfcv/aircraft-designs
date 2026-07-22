# aircraft-designs

Datcom stability & control models for a set of aircraft, generated and validated with the
[`datcom-input`](https://github.com/rtfcv/datcom-input-skill) Claude Code skill. The skill is
**pinned here as a git submodule**, so every deck records exactly which skill (and bundled
solver) version produced it — the work stays reproducible and independent of ongoing skill
development.

## Layout

```
designs/<aircraft>/
  description.md   the brief: dimensions / flight conditions (the source of truth)
  sketch.*         optional drawing / 3-view
  model.INP        generated Datcom input deck
  datcom.out       solver output (committed, so the actual result is captured)
  provenance.txt   skill version + solver SHA-256 that produced the deck
```

`designs/TEMPLATE/` is a starting point — copy it to `designs/<aircraft>/` and fill it in.

## Clone (has a submodule)

```bash
git clone --recurse-submodules https://github.com/rtfcv/aircraft-designs
# or, after a plain clone:
git submodule update --init
```

## Generate a design

Open this repo in Claude Code and describe — or point to a drawing of — the aircraft. The
`datcom-input` skill (discovered at `.claude/skills/datcom-input`) writes the deck into
`designs/<name>/`, validates it against the solver, and stamps a `provenance.txt`. Commit the
folder.

## Skill version

The skill is pinned at `.claude/skills/datcom-input` and stays fixed until you deliberately
bump it — so improvements to the skill never silently change your existing designs:

```bash
git -C .claude/skills/datcom-input fetch --tags
git -C .claude/skills/datcom-input checkout v0.1.0     # or origin/master for latest
git add .claude/skills/datcom-input
git commit -m "Bump datcom-input skill to v0.1.0"
```

That commit is the audit record of which skill version this repo now uses. To regenerate an
old design against its original skill version, check out that design's commit (the submodule
pointer moves with it).
