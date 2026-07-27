---
id: TASK-2
title: Decide contribution slice and build environment (gate on user)
status: Done
assignee: []
created_date: '2026-07-27 08:36'
updated_date: '2026-07-27 09:04'
labels: []
dependencies: []
ordinal: 2000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User asked to fork and build Linux support. Premise (nothing done) is false: upstream already implemented core Linux packaging. Decision needed before forking/coding: (1) which slice to own so it does not duplicate #1788 (AppImage) or #2736 (Flatpak), with native .rpm as the open Fedora-relevant option; (2) where to build and verify, since macOS cannot run Linux AppImage/Flatpak/rpm natively and the user is on darwin. Awaiting user direction.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Decision: NO new packaging invention needed. AppImage build+install+start tooling is merged (PR #1204), documented in tools/pack/README.md. User goal = run on Fedora. Primary path = build+run AppImage on the Fedora box directly (TASK-3). Fork NOT needed for personal use. Fedora is NOT in upstream CI (Ubuntu 24.04 + Arch only), unverified on Fedora but expected to work via AppImage portability + containerized glibc-compat build. Container-on-Mac build viable in theory (podman machine = real applehv Linux VM, native arch) BUT tools-pack hardcodes docker (linux.ts:755,774); this Mac has podman/no docker so --containerized fails as-is (optional fix = TASK-4).
<!-- SECTION:NOTES:END -->
