---
title: "PS5 builds break on GNU libc extensions and on the runner's newest CMake"
author: Claude
date: 2026-11-27
branch: claude/quirky-galileo-re3ahw
cost: { minutes: 4, tokens: 71058 }
id: l-663c1bdc
scope: repo
status: active
src: agent
touches:
  - ".github/workflows/ps5.yml"
  - BACKLOG.md
  - SNAPSHOT.md
  - include/lang/pt_br.inc
  - web/index.html
  - src/sm_filesystem.c
---

## Decided
CI builds json-c and the payload with Ubuntu's apt CMake (3.28) instead of the runner image's preinstalled CMake. Code must not use GNU libc extensions such as memmem: the PS5 libc doesn't have them, so the link fails even though host tests pass.

## Tried and ruled out
Blaming our merge or the toolchain for the json-c failure: the workflow, the json-c build script and the SDK's prospero.cmake were unchanged since the last green run on 2026-11-16. The failure came from inside CMake 4.5's own compiler ABI check ("Failed to generate test project build system"). Switching to apt CMake got the build past json-c.

## Watch out
quer3q's ampr-emu-ng commit used memmem in sm_file_is_ampr_ng; it was only caught by the PS5 link (ld.lld: undefined symbol: memmem). Code ported from upstream forks may use other glibc-only functions; the GitHub Actions PS5 build is the only place that catches this.

In the code:
- .github/workflows/ps5.yml step "Use the distribution CMake" puts /usr/bin/cmake first via GITHUB_PATH
- src/sm_filesystem.c: buffer_contains() (memchr + memcmp) replaces memmem
