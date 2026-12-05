---
name: release-checklist
description: Release steps and the manual visual/3D test checklist for PCB THT Holder. Use when preparing a release or verifying UI or 3D changes by hand.
---

## Release

A release bumps the version in `package.json` (the service worker cache name
and the header version come from it), moves `[Unreleased]` in `CHANGELOG.md` to a dated version and refreshes the
README screenshots (`step*.png`, repo root) when the UI changed.

### Manual checklist (visual / 3D)

1. Upload PCB → verify transparency/flip
2. Place components → adjust depth/height/rotation
3. Test rotation → verify 2D/3D match
4. Test boundaries → rotated rectangles stay in panel
5. Add legs → verify positioning
6. Generate mesh → check wireframe/solid/positive mesh
7. Export STL → validate in slicer
