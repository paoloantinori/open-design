---
id: TASK-3
title: Build and run the Open Design AppImage on Fedora
status: Done
assignee: []
created_date: '2026-07-27 09:03'
updated_date: '2026-07-28 05:37'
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

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
DONE on Fedora. AppImage built, installed, and booted end-to-end after fixing the xz/gzip V8-snapshot extraction bug (commit e0e1e4e0c, tag v0.16.1-linux-appimage-fix). Root cause: compression maximum maps to xz SquashFS; AppImage type-2 --appimage-extract-and-run extracts most entries but silently drops snapshot_blob.bin and v8_context_snapshot.bin, so Electron dies with exit 133 before main() and tools-pack linux start times out at 60s. Switching Linux to gzip makes every entry extract and the app boots through start/stop. Regression test tools/pack/tests/linux.test.ts added; documented red-when-reverted, green-when-applied on Fedora.
<!-- SECTION:NOTES:END -->
