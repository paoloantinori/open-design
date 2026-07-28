---
id: TASK-4
title: 'Open upstream PR: Linux AppImage gzip compression fix'
status: To Do
assignee: []
created_date: '2026-07-28 05:37'
labels: []
dependencies: []
ordinal: 4000
---

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 fix isolated on its own branch off upstream main (no backlog chore)
- [ ] #2 PR opened to nexu-io referencing #709 and #3759
- [ ] #3 red-spec test included and described in PR body
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Cherry-pick ONLY fix commit e0e1e4e0c onto a clean branch off origin/main (e.g. fix/linux-appimage-gzip-compression); exclude the backlog chore commit. Push to fork. Open PR to nexu-io/open-design targeting main, referencing #709 (Linux tracking) and noting it unblocks #3759. PR body must carry: root cause (xz drops V8 snapshots under --appimage-extract-and-run, exit 133), evidence (runtime effcebc: xz extracted 40272 files but dropped the two snapshot files; gzip extracts all and boots), rationale (maximum had no Linux-specific reason; copied from a mac.ts shape in #369 that mac.ts abandoned in #424; Linux has no blockmap/differential-update path benefiting from xz). Include the red-spec test.
<!-- SECTION:PLAN:END -->
