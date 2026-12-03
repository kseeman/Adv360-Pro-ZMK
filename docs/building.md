# Building, releases and rollback

## Local build (Docker/Podman)

```sh
make        # builds left + right UF2s
make left   # left half only
make clean_firmware
```

Artifacts land in `firmware/` as `<timestamp>-<commit>-{left,right}[-clique].uf2`.

Notes:

- The Makefile prefers `podman`, falls back to `docker`. The container image bakes in
  the west workspace (`west update` runs during `docker build`), so the first build is
  slow and later builds reuse the image. `make clean_image` forces a dependency refresh.
- `make` regenerates `config/version.dtsi` (the `&macro_ver` Mod+V string) and restores
  it with `git checkout` afterward. The committed file is intentionally empty — never
  hand-edit it.
- The local left-half build is always Studio-enabled (upstream behavior); see the
  Clique/Studio stance in [architecture.md](architecture.md).
- The `docker run` uses `-it`; from a non-interactive shell (CI, agents), run the
  underlying `docker build` / `docker run` commands without `-it` instead.

## GitHub Actions

`.github/workflows/build.yml` (upstream, unmodified) runs on every push and PR:

- **`firmware-no-clique`** — plain left + right UF2s. **This is the canonical firmware
  to flash.**
- **`firmware-clique`** — left half built with ZMK Studio support (not used here).

Download artifacts from the run page, or:

```sh
gh run list -R kseeman/Adv360-Pro-ZMK
gh run download <run-id> -R kseeman/Adv360-Pro-ZMK -n firmware-no-clique
```

## What validation covers

Automated (the build itself):

- Invalid bindings, unknown behaviors, bad layer references, malformed macros, missing
  includes — all fail devicetree compilation.
- Both halves compile for every push.

**Not** automatically validated — requires physical testing per [testing.md](testing.md):

- That bindings do what you intended (e.g. a wrong-but-valid keycode).
- Bluetooth pairing/switching behavior, persistence across power cycles.
- Split-half sync, LEDs, battery reporting, sleep/wake.

A green build is **not** a known-good release until the hardware checklist passes.

## Releases (known-good firmware)

After a build has passed physical testing:

1. Tag the tested commit: `git tag fw-YYYY.MM.DD && git push origin fw-YYYY.MM.DD`.
2. Create a GitHub Release on the tag and attach the exact left/right UF2 files that
   were flashed and tested.
3. In the release notes record:
   - Git commit hash and branch.
   - Mod+V version string reported by the keyboard.
   - `config/west.yml` revision **and the resolved ZMK commit** (from the build log's
     `west update` output — the pin is a floating branch).
   - Summary of keymap changes since the previous release.
   - Whether a settings reset is required when coming from the previous release.
   - Hardware testing status (which checklist items passed).

## Rollback

No rebuild needed: download the UF2 assets from the last known-good GitHub Release and
flash both halves ([flashing.md](flashing.md)). Keep at least the most recent tested
UF2 pair downloaded locally so rollback never depends on network access.

## Branch strategy

- `V3.0` — stable branch (fork default). Only merge branches whose firmware passed
  physical testing.
- `feat/*` — feature branches for keymap/doc changes; CI builds every push.
- `sync/upstream-YYYY-MM` — upstream integration branches ([upstream-updates.md](upstream-updates.md)).
