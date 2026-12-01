# MeshForgeGarmentToolset

Every released version of MeshForgeGarmentToolset, newest first. A release publishes **one** section of this
file — the one whose heading matches its tag — as its release notes; for an `open` plugin those
notes are posted to Discord `#releases` automatically. Write for someone who installs the plugin,
not for the commit log.

Headings are `## <x.y.z> — <date>`. Use `Added` / `Changed` / `Fixed` / `Compatibility` /
`Known issues`, only the ones that apply.

## 0.2.1 — 2026-12-01

### Compatibility
- Rebuilt for MeshForge 0.3.4, whose public headers changed. Needs MeshForge 0.3.4; update the two
  together.

## 0.2.0 — 2026-12-01

### Added
- An agent tool to fit a Garment Outfit (FitGarmentOutfit), and access to the Garment Studio's Test tab from the command route.

### Compatibility
- Needs MeshForgeGarment 0.3.0.

## 0.1.1 — 2026-10-04

### Changed
- Copyright and licence notices now name Bojan Andrejek / MetaWorx LLC. It is still Apache 2.0, and nothing about how you may use it changed.

## 0.1.0 — 2026-09-21

### Added
- The Garment Studio as agent tools: open it, capture it from named angles to a PNG, turn joints, place the
  garment, sculpt with drags across the last picture, wrap with fit settings and wait for it, save, finish and
  close.
- The **Fit a garment by sight** skill: the loop, what to look for in each picture, and when to hand over to a
  person.

### Compatibility
- Needs MeshForge 0.3.0 and MeshForgeGarment 0.2.0 or later. The Garment Studio it drives
  arrived in MeshForgeGarment 0.2.0.
