---
title: "Follow both of drakmor's 1.7 and unreleased 1.8 branches"
author: Claude
date: 2026-11-29
branch: claude/quirky-galileo-re3ahw
cost: { minutes: 2, tokens: 298317 }
id: l-965e0d06
scope: repo
status: active
replaces: l-05da9c04
src: agent
touches:
  - BACKLOG.md
  - CLAUDE.md
  - src/sm_filesystem.c
  - tests/test_shellcore_launch.c
  - tools/test_runtime_config.py
---

## Decided
The owner chose on 2026-11-29 to carry drakmor's unreleased 1.8 branch (PS4 per-game profiles, XML game patches, cheat catalogs, child mode) on top of the default 1.7, together with quer3q's ampr-emu-ng support. When updating, merge new commits from both drakmor 1.7 and 1.8. dev, main and no-pause remain stale side tracks.

## Tried and ruled out
Staying on 1.7 only (the earlier rule): 1.7 had nothing new, and the owner wanted 1.8's features.

## Watch out
1.8 is not a release and had not moved since 2026-11-02 when merged. Conflicts were resolved the same way as the earlier session's branch claude/uppdatera-bl9reo (commit a1b277b), which already combined 1.7, 1.8 and ampr-emu-ng; that branch lacked the memmem and CMake fixes, which is why its PS5 build failed.

In the code:
- Two test files needed 1.8 adjustments from a1b277b: tests/test_shellcore_launch.c (PS4 launch hook stubs) and tools/test_runtime_config.py (patch-source helpers)
- git fetch drakmor; merge drakmor/1.7 and drakmor/1.8
