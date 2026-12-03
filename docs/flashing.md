# Flashing, migration and recovery

## Entering the bootloader

Each half exposes a UF2 mass-storage drive in bootloader mode:

- **Left half:** hold `Mod` and tap the `macro1` key (upper inner-edge small key,
  position 20 — bound to `&bootloader`), with the left half connected via USB.
  In **macOS mode** position 20 is shadowed by the screenshot binding — use
  `Mod+macro2` (position 34, the lower left small key) instead, which works in every
  mode, or switch to Linux mode first (Mod+L).
- **Right half:** hold `Mod` and tap `macro3` (position 21) with the right half
  connected via USB (works in every mode).
- **Fallback:** the physical reset button on each module (paperclip; see User Manual
  §2.7 for location, §5.9 for use) — double-press to enter the bootloader. This works
  even when the firmware is broken.

## Standard flash procedure (both halves)

1. Connect the **left** module via USB, enter its bootloader, copy the **left** UF2 to
   the drive. It unmounts itself when done (some OSes show a spurious eject error —
   harmless).
2. Power off both halves, then switch the left half back on.
3. Connect the **right** module via USB, enter its bootloader, copy the **right** UF2.
4. Unplug, power the right half on, verify the halves sync (right-half keys work).
5. Verify the version: `Mod+V` into a text editor types `YYYYMMDD-<branch>-<commit>`.

Always flash **matching** left/right UF2s from the same build.

## One-time migration from Clique (performed 2026-12)

Clique stores its layouts in the keyboard's settings flash (it is ZMK Studio based), and
a stored layout **overrides whatever keymap is compiled into flashed firmware**. The
migration therefore requires a settings reset.

What is lost: all Clique customizations (intended) and all Bluetooth pairings.
What survives: nothing relevant — the repo-built firmware defines everything afterward.

1. Flash `settings-reset.uf2` (repo root) to the **left** half. The drive won't
   reappear automatically — use the paperclip reset button if you need the drive again.
2. Flash `settings-reset.uf2` to the **right** half the same way.
3. Flash the repo-built firmware to both halves (procedure above) — use the
   `firmware-no-clique` artifacts.
4. On **both** computers: remove/forget the old keyboard Bluetooth device.
5. Re-pair: `Mod+1` on the Mac machine (BT profile 0 + macOS layout), `Mod+2` on the
   Linux machine (BT profile 1 + Linux layout). Clear a stuck profile first if needed:
   hold Mod and tap the left-thumb CTRL-position key (BT clear, works in both OS modes).
6. Run the [testing.md](testing.md) checklist.

## Recovery

| Situation | Remedy |
|---|---|
| Bad keymap flashed, keys unusable | Enter bootloader via **physical reset button**, flash last known-good release UF2s ([building.md](building.md)) |
| Halves out of sync / BT weirdness | Flash `settings-reset.uf2` to both halves, re-flash firmware, re-pair |
| Layout seems wrong after power-on | Tap `Mod+1` (Mac) or `Mod+2` (Linux) — layer state intentionally resets to Linux base on power cycle |
| Want factory firmware back | Download "Adv360 Pro Factory Default" from <https://kinesis-ergo.com/support/kb360pro/>, flash both halves (settings reset first if coming from Studio/Clique-touched state) |
| Drives don't mount at all | Kinesis support ticket |

The settings-reset file erases Bluetooth bonds and stored layouts, so re-pairing is
always required after it.
