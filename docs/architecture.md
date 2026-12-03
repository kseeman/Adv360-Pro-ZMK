# Firmware architecture

This fork customizes the factory Kinesis Advantage360 Pro ZMK configuration to provide a
single physical layout that behaves consistently on macOS and Linux. This repository is
the **single source of truth** for the keyboard — Kinesis Clique / ZMK Studio are not
used to manage the layout (see [flashing.md](flashing.md) for the migration notes).

## Separation of responsibilities

| Concern | Owner |
|---|---|
| Physical key assignments, modifiers, layers, macros, Bluetooth switching | This firmware |
| Workspace/window management, app launching | Hyprland (Linux), OmniWM (macOS) |
| Terminal clipboard and shortcuts | Kitty configuration |
| Application shortcuts | The applications themselves |

The firmware only emits modifier+key combinations. It contains **no** app detection,
terminal layers, clipboard macros, or per-shortcut macros.

## Logical modifiers

Four *logical* modifiers are **mirrored on both thumb clusters, like Shift**: each role
occupies the same relative position on each half, so any chord can be made with either
hand (and one-handed on either hand, e.g. while the other hand is on the mouse). The OS
layers map them to the native modifier each OS expects:

| Logical | Purpose | Mirrored pair (L/R) | Linux emits | macOS emits |
|---|---|---|---|---|
| **CTRL** | Terminal / native control | Outer top smalls (35 / 38) | Ctrl | Ctrl |
| **WM** | Window & workspace management | Inner top smalls (36 / 37) | Super (LGUI) | Option (LALT) |
| **APP** | Application shortcuts (copy/paste/…) | Home/PgUp spots (52 / 53) | Ctrl | Command (LGUI) |
| **ALT** | Native Alt/Option | End/PgDn spots (67 / 68) | Alt (LALT) | Option (LALT) |

All native modifiers remain reachable on both OSes, on both halves:

- **Linux:** Ctrl (35/38, and 52/53), Super (36/37), Alt (67/68), Shift (row-4 edges).
- **macOS:** Ctrl (35/38), Option (36/37, and 67/68), Command (52/53), Shift (row-4 edges).

The displaced navigation keys live on the **Fn layer at the arrow positions** —
Fn+Left/Right = Home/End, Fn+Up/Down = PgUp/PgDn — deliberately bound there (not at
their old thumb positions) so they work in both OS modes (the Mac overlay owns the old
positions and would shadow the Fn layer at them).

Position numbers refer to [`assets/key-positions.md`](../assets/key-positions.md).

## Layer architecture

Factory layer order and indices are preserved. Layers are referenced by raw index in
`config/adv360.keymap` (factory idiom; also keeps the
[nickcoutsos keymap editor](https://nickcoutsos.github.io/keymap-editor/) parsing happy).

| Idx | Layer | Activation | Contents |
|---|---|---|---|
| 0 | `default_layer` (Base) | always on | Full layout with **Linux** modifier mapping |
| 1 | `keypad` (Kp) | `&tog 1` (left "mod1" key) | Right-hand numpad; same modifiers as base |
| 2 | `fn` (Fn) | `&mo 2` (bottom corner keys) | F1–F12 row, rest transparent |
| 3 | `mod` (Mod) | `&mo 3` (right "mod2" key) | Hardware controls: BT, bootloader, version, backlight, OS switching |
| 4 | `mac` (Mac) | `&to 4` via Mod+1 or Mod+M | **macOS overlay**: rebinds thumb positions 36/37 (WM→Option) and 52/53 (APP→Command) and macro key 20; everything else transparent |
| 5–7 | `extra2`–`extra4` | reserved | Empty factory placeholder slots for future layers (nav, symbols, gaming, …) |

Design rules:

- **Higher index wins** in ZMK. The Mac overlay (4) sits above Mod (3) and binds only
  a handful of keys, so nearly all Mod-layer controls show through in either OS mode —
  but at its bound positions (20, 36/37, 52/53) the overlay shadows Mod *and Fn* while
  it is active. Any Mod-layer control that must work in macOS mode is therefore
  dual-bound at an overlay-transparent position: BT clear at thumb positions **35**
  (all modes) and 37 (factory position, Linux mode only), and the left-half bootloader
  at macro keys **34** (all modes) and 20 (factory position, Linux mode only). The same
  rule is why the Fn-layer nav keys sit at the arrow positions, not the old thumb spots.
- The Mac overlay must keep every position except 20, 36/37 and 52/53 as `&trans` so
  Base, Keypad, Fn and Mod continue to show through.
- New layers should use the reserved slots (5–7) or be appended; inserting/reordering
  layers requires updating every raw `&tog`/`&mo`/`&to` index in the keymap.
- Keypad duplicates the base bindings explicitly (factory idiom), so any base-layer
  modifier change must be mirrored in the keypad layer.

### Layer indicator LEDs

The indicator LED shows the color of the **highest active layer**
(0 off, 1 white, 2 blue, 3 green, 4 red — see the README color table). Consequences:

- **Linux mode:** factory LED behavior (off at rest; white when keypad on; etc.).
- **macOS mode:** steady **red** (layer 4 active), which also masks the keypad/fn
  indicators while active. Useful side effect: the red light tells you the keyboard
  is in macOS mode.

## Macro keys

The four small inner-edge keys (positions 20/34 left, 21/39 right) are `&none` in the
factory layout. Current assignments:

| Pos | Base (Linux) | Mac overlay | Purpose |
|---|---|---|---|
| 20 (macro1) | `LG(P)` (Super+P) | `&Mac_Snip_Tool` (Ctrl+Cmd+Shift+4) | Screenshot — Hyprland binds Super+P ([shortcuts.md](shortcuts.md)); macOS region-snip to clipboard |
| 21 (macro3) | `LG(SPACE)` | transparent (= Cmd+Space) | Launcher/Spotlight — same chord on both OSes |
| 34 (macro2) | `LC(B)` (Ctrl+B) | transparent (= Ctrl+B) | **tmux prefix** as a single tap. On the **Mod** layer: left-half bootloader (dual-bind, see above) |
| 39 (macro4) | `LC(LSHIFT)` (held Ctrl+Shift) | transparent (= Ctrl+Shift) | **Kitty prefix** (`kitty_mod`): hold + letter covers the whole Ctrl+Shift family. On the **Mod** layer: battery indicator (factory) |

The prefix keys are plain modifier/chord bindings (same mechanism as the thumb keys),
not macros, and are deliberately OS-invariant: Kitty and tmux use Ctrl+Shift / Ctrl+B
on both OSes. Pos 39 sits on the right half because most Kitty follow-up keys
(C/V/T/W/E, arrows) are on the left — opposite-hand chording.

`&Mac_Snip_Tool` comes from upstream `config/macros.dtsi`, which ships many unbound
chord macros — prefer reusing those before defining new ones.

## Bluetooth and OS switching

Held `Mod` (right "mod2" key) plus:

Profile numbering is ZMK's 0-based scheme throughout these docs: keys 1–5 map to
profiles 0–4, matching factory.

| Keys | Action |
|---|---|
| Mod+1 | `&os_mac` macro: select **BT profile 0** (Mac machine) *and* activate macOS layout |
| Mod+2 | `&os_lin` macro: select **BT profile 1** (Linux machine) *and* activate Linux layout |
| Mod+3/4/5 | Select BT profile 2/3/4 (no layout change) |
| Mod+M | macOS layout only (`&to 4`) — for USB or manual override |
| Mod+L | Linux layout only (`&to 0`) — for USB or manual override |
| Mod+CTRL-position (pos 35) | `&bt BT_CLR` — clear current profile's pairing (works in both OS modes) |
| Mod+right-inner-small (pos 37) | `&bt BT_CLR` — factory position; Linux mode only (shadowed by the Mac overlay) |

The macros use `&to`, which activates the target layer and deactivates all other layers
except the default — so the OS layouts are **mutually exclusive by construction**,
switching is idempotent (safe to press repeatedly), and no modifier can get stuck.
Note `&to` also pops any toggled Keypad layer; re-toggle it after switching if needed.

### Persistence model

- The **selected Bluetooth profile persists** across power cycles (stored in ZMK
  settings flash).
- The **active layer does not persist**: after any power cycle the keyboard boots into
  the Linux base layout, regardless of which BT profile reconnects.
- **Recovery rule (predictable, always safe):** after powering the keyboard on — or
  whenever the layout seems wrong — tap `Mod+1` (Mac machine) or `Mod+2` (Linux
  machine) once.
- Sleep/wake and reconnects do not reset layer state (only full power cycles do);
  physical testing status is tracked in [testing.md](testing.md).

## Clique / ZMK Studio stance

Clique is powered by ZMK Studio, which stores edited keymaps in the keyboard's settings
flash. **A Studio-saved keymap silently overrides the compiled keymap** — so using
Clique/Studio even once would break this repository's source-of-truth guarantee.

- The canonical firmware is the **non-Studio** build: the `firmware-no-clique` CI
  artifact. (CI also builds a Studio-enabled variant; the upstream workflow is untouched.)
- Local `make` builds the **left** half Studio-enabled (upstream Makefile behavior).
  That is acceptable as long as Clique/Studio is never used to *save* a layout.
- If a Studio layout ever gets saved by accident, flash `settings-reset.uf2` to both
  halves to clear it (see [flashing.md](flashing.md)).

## Dependencies

`config/west.yml` pins ZMK to the Kinesis-maintained fork
[`refil/zmk`](https://github.com/refil/zmk), branch `adv360-z3.5-2` (Zephyr 3.5 line).
This is a **floating branch**, not a commit SHA — the exact revision is resolved at
build time, which is why each release records the resolved ZMK commit
(see [building.md](building.md)). Do not assume upstream zmk.dev features exist in this
fork without verifying.

The board definition (matrix, pins, LEDs, flash partitions) lives in
`config/boards/arm/adv360/` and is upstream-owned — avoid modifying it.
