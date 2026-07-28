---
id: TASK-3
title: Build and run the Open Design AppImage on Fedora
status: To Do
assignee: []
created_date: '2026-07-27 09:03'
labels: []
dependencies: []
ordinal: 3000
---

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 AppImage builds cleanly on Fedora
- [ ] #2 tools-pack linux install registers menu entry and ~/.local/bin AppImage
- [ ] #3 tools-pack linux start launches the desktop app and the daemon clears startup
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
On the Fedora box: git clone nexu-io/open-design; corepack enable; corepack pnpm install; corepack pnpm tools-pack linux build --to appimage; corepack pnpm tools-pack linux install; corepack pnpm tools-pack linux start. install drops AppImage at ~/.local/bin/Open-Design.<namespace>.AppImage plus .desktop menu entry + icon. start auto-passes --appimage-extract-and-run, bypassing the FUSE-mounted Node module load slowness (FUSE caveat in tools/pack/README.md). Fedora build prerequisites: Node 24, build-essentials (gcc-c++, python3, make) for any native module fallback, and Electron runtime libs.
<!-- SECTION:PLAN:END -->
