---
id: TASK-1
title: Investigate Linux support state across forks and upstream
status: Done
assignee: []
created_date: '2026-07-27 08:36'
labels: []
dependencies: []
ordinal: 1000
---

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Verified no fork carries substantive Linux work: 9,460 forks exist but recent pushes are noise, and zero open fork PRs mention linux/flatpak/fedora/appimage. Upstream already shipped the core: PR #1204 (merged 2026-05-15) added Linux headless + AppImage smoke parity and closed #709. Two open follow-ups: #1788 (DRAFT, AppImage release-followup plan, stale since 2026-06-03) and #2736 (open, Flatpak desktop metadata, updated 2026-07-18). #3759 is a confirmed duplicate of closed #709, labeled needs-product-direction. Latest release 0.16.1 ships ZERO Linux assets. In-repo plan docs/superpowers/plans/2026-05-10-linux-client-parity.md explicitly lists .deb and .rpm as Out Of Scope / not started. Unowned Fedora-relevant white space = native .rpm packaging. AppImage exists but is not shipped; Flatpak being added; .rpm/.deb not started. Stable Linux is gated behind vars.ENABLE_STABLE_LINUX (still false).
<!-- SECTION:FINAL_SUMMARY:END -->
