# BACKLOG.md

Found bugs, stubs, ideas and multi-session work. Keep `> RESUME HERE` current.

> **RESUME HERE**
> - 2026-12-06: merged drakmor/1.7 `9655b9d` (DevKit/TestKit ShellCore offsets, json-c CMake 4.5
>   fix). Our CI CMake workaround is now redundant for json-c but kept; could be removed later.
> - 2026-11-30: `1.7` fast-forwarded to the work branch (user asked); Payload Manager now serves
>   `1.8.0-dev.12.1` (commit 7a86f82). It had been stuck on `1.7.0-dev.1.1` (only `1.7` publishes).
> - 2026-11-29: merged drakmor `1.8` (unreleased: PS4 profiles, XML patches, cheats, child mode)
>   on top of 1.7 + ampr-emu-ng, conflicts resolved like `claude/uppdatera-bl9reo` (a1b277b),
>   plus our memmem/CMake fixes. Host tests and PS5 CI pass (run 8, `b7210d8`); test on console.
> - Last done: Trail-code wired into Claude Code (`trail init --agents claude`): SessionStart
>   hook in `.claude/settings.json`, `.trail/` committed (learnings go to `.trail/learnings/`).
> - 2026-11-27: CI fixed: workflow uses apt CMake 3.28 (runner CMake 4.5 broke json-c configure);
>   `sm_file_is_ampr_ng` no longer uses memmem (missing in PS5 libc, link error). PS5 CI green (run 7, `6fe26e5`).
> - 2026-11-27: merged drakmor/1.7 up to `0b56a1c` (pt-BR translation fix); host tests pass.
> - Daily drakmor sync routine `trig_0111Hk6SaZPNxxerHwwTd5mw` was disabled on 2026-11-24 at
>   the user's request (kept stored, can be re-enabled). Check drakmor `1.7` manually.
> - Next: build on PS5 with the SDK and test a zstd game with ampr-emu-ng in `fakelib/`
>   (and the auto-updater with `<emulators_path>/ampr-emu-ng/libSceAmpr.sprx`).

## Open / to verify
- [ ] Cloud sessions need `trail` installed each time (environment setup script:
  `npm install -g @trailhq/trail-code`); the hook is a silent no-op without it.
- [ ] On-console test of the ampr-emu-ng merge (PS5 build passes in CI; download the artifact from the run).
- [ ] Web UI / API don't expose `ampr_update_url` / `ampr_ng_update_url`; only `auto_update_ampr`.
  Consider adding to settings API (`docs/api.md`, `docs/openapi.yaml`, `web/index.html`).
- [ ] `docs/openapi.yaml` `auto_update_ampr` description doesn't mention ampr-emu-ng.


- [ ] `tools/verify_l10n.py` fails upstream too: `SM_L10N_RECURSIVE_SCAN_DEPRECATED` is in
  every `include/lang/*.inc` but no longer used by the code (drakmor's, not ours).

## Ideas
- Keep in sync with upstream `drakmor/ShadowMountPlus` `1.7` and quer3q's `ampr-emu-ng` branch.
- Show the detected AMPR runtime (upstream / ng, version) per game in the web UI.

## Done
- 2026-12-06: Merged drakmor/1.7 `9655b9d` (DevKit/TestKit offsets + json-c CMake 4.5 fix).
- 2026-11-29: Merged drakmor/1.8 (77c88f1) into this branch.
- 2026-11-27: CI: distro CMake in `.github/workflows/ps5.yml`; replaced memmem in `src/sm_filesystem.c`.
- 2026-11-27: Merged drakmor/1.7 `0b56a1c` (Brazilian Portuguese translation fix).
- 2026-11-10: `trail init --agents claude` run; `.claude/settings.json` + `.trail/` committed.
- 2026-11-10: Trail-code v0.29.0 code map built (136 files, 2414 symbols, 3266 edges);
  `graft/` git-ignored, `.ignore` keeps it searchable.
- 2026-11-09: Merged quer3q/ShadowMountPlus `ampr-emu-ng` (3663a32); mapped
  `[emulators] ampr_ng_update_url` in `sm_config_keys[]`; host test covers it.
