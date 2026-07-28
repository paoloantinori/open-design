---
id: DRAFT-1
title: >-
  Optional: teach tools-pack --containerized to fall back to podman when docker
  is absent
status: Draft
assignee: []
created_date: '2026-07-27 09:03'
labels: []
dependencies: []
---

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 commandExists check accepts podman when docker absent
- [ ] #2 containerized build runs under podman on macOS
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
linux.ts:755/774 hardcode docker. Replace with a runtime resolver that prefers docker, falls back to podman, and only errors if neither exists. Aligns with repo CLAUDE.md podman-first rule. Small, scoped, only if user chooses to contribute.
<!-- SECTION:PLAN:END -->
