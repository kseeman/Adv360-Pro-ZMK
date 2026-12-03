# Syncing with upstream Kinesis firmware

Remotes: `origin` → `kseeman/Adv360-Pro-ZMK` (this fork), `upstream` →
`KinesisCorporation/Adv360-Pro-ZMK`. Stable branch: `V3.0`.

This fork deliberately keeps its diff against upstream small: customizations live in
`config/adv360.keymap`, `docs/`, `CLAUDE.md` and a short README note. Everything else
(`config/boards/`, `west.yml`, Makefile, Dockerfile, CI workflow, `macros.dtsi`,
`keymap.json`, `settings-reset.uf2`) stays upstream-owned — do not modify those files
for local features.

## Procedure

```sh
git fetch upstream
git log --oneline V3.0..upstream/V3.0        # review what changed
git checkout -b sync/upstream-$(date +%Y-%m) V3.0
git merge upstream/V3.0
```

1. **Review before merging.** Pay attention to:
   - `config/west.yml` revision changes (new ZMK fork branch = new firmware base —
     check the upstream CHANGELOG.md and the ReFil/zmk branch).
   - `config/adv360.keymap` changes — the only file where conflicts with our
     customizations are expected.
   - `settings-reset.uf2` updates and any "reset required" notes in upstream docs —
     these imply a settings reset when flashing the new build.
2. **Resolve keymap conflicts** by re-applying our three customization groups
   (summarized in the keymap's file-header comment):
   - Base + keypad thumb modifiers (positions 35–38).
   - The `mac` layer replacing reserved `extra1`.
   - The `os_mac`/`os_lin` macros and the Mod-layer bindings (Mod+1/2/M/L).
3. **Rebuild both halves** — CI runs on push; also run `make` and `make clean_image`
   first if `west.yml` changed (the Docker image caches dependencies).
4. **Physically test** per [testing.md](testing.md).
5. Open a PR from the sync branch into `V3.0`; merge only after testing; tag a release
   if flashed ([building.md](building.md)).

## Breaking-change signals

- `west.yml` branch bump (e.g. `adv360-z3.5-2` → something newer): treat as a major
  update — full checklist, expect a settings reset, verify Studio/Clique behavior
  assumptions still hold.
- Upstream changes to layer structure or indices in `adv360.keymap`: our raw-index
  references (`&to 4`, `&mo 3`, …) must be re-checked, not just merged textually.
- defconfig changes in `config/boards/arm/adv360/`: review for BT/power behavior
  changes; take upstream's side unless it conflicts with a documented need.
