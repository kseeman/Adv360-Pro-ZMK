# Manual hardware testing checklist

A green CI build is **not** a release. Run this checklist on real hardware before
tagging a build known-good ([building.md](building.md)). Items marked ⚠ verify
behavior that cannot be confirmed from source alone.

## Flash & identity

- [ ] Both halves flashed from the same build; halves sync (right-half keys register).
- [ ] `Mod+V` types the expected `YYYYMMDD-<branch>-<commit>` string.

## Base layout (Linux mode, default)

- [ ] Alphanumerics, Shift, Tab, Esc, arrows, brackets as labeled.
- [ ] Thumbs, mirrored on both halves: CTRL (35/38) = Ctrl; WM (36/37) = Super;
      APP (52/53) = Ctrl; ALT (67/68) = Alt.
- [ ] One-handed left copy/paste: 52+C / 52+V while the right hand is off the keyboard.
- [ ] Fn+Left/Right = Home/End; Fn+Up/Down = PgUp/PgDn.
- [ ] APP+C/V/X/Z/S/F/A/W/T behave as Ctrl+… in a Linux app.
- [ ] WM+1–9 / WM+H/J/K/L drive Hyprland (with host config per [shortcuts.md](shortcuts.md)).
- [ ] Kitty: CTRL+Shift+C/V clipboard; CTRL+C interrupts; tmux/Neovim bindings normal.
- [ ] macro1 (pos 20) emits Super+P; macro3 (pos 21) emits Super+Space (launcher with
      host config).
- [ ] macro2 (pos 34) taps as Ctrl+B (tmux prefix: `34, c` opens a window); macro4
      (pos 39) held + C copies in Kitty, held + T opens a Kitty tab.

## macOS mode

- [ ] `Mod+1` switches to BT profile 0 and macOS layout; indicator LED turns red.
- [ ] Thumbs, mirrored: CTRL (35/38) = Ctrl; WM (36/37) = Option; APP (52/53) = Command.
- [ ] One-handed left copy/paste: 52+C / 52+V (emits Cmd+C/V).
- [ ] Fn+arrow nav keys still work in macOS mode (overlay is transparent at the arrows).
- [ ] APP+C/V/… behave as Cmd+… in a macOS app.
- [ ] WM+… drives OmniWM (with host config).
- [ ] Prefix keys unchanged in macOS mode: macro2 (pos 34) = Ctrl+B, macro4 (pos 39)
      = held Ctrl+Shift (both transparent on the Mac overlay).
- [ ] macro1 (pos 20) triggers the region screenshot (Ctrl+Cmd+Shift+4); macro3
      (pos 21) opens Spotlight (Cmd+Space).

## Switching & persistence

- [ ] `Mod+2` returns to Linux layout + profile 2; repeated Mod+1/Mod+2 toggling is
      consistent (no layer stacking, no stuck modifiers — test by holding APP/WM
      through a switch).
- [ ] `Mod+M` / `Mod+L` switch layout only (test over USB).
- [ ] ⚠ Power-cycle both halves: keyboard reconnects to the **last used BT profile**;
      layout wakes as **Linux base** (tap Mod+1 on the Mac machine to correct).
- [ ] ⚠ Sleep/wake and host reconnect: layout state survives (no unexpected layer reset).
- [ ] Other BT profiles (Mod+3/4/5 → profiles 2/3/4) still selectable.
- [ ] BT clear: Mod + left-thumb CTRL position (35) works in **both** OS modes; factory
      Mod + right inner small (37) works in Linux mode (shadowed in macOS mode —
      expected).

## Factory functionality

- [ ] Keypad toggle (`tog` key): numpad works, white LED; toggling off restores base.
      Note: Mod+1/Mod+2 pops the keypad layer (documented `&to` behavior).
- [ ] Fn keys (hold bottom-corner key): F1–F12.
- [ ] Mod layer: battery indicator (Mod + pos 39), backlight toggle/incr/decr,
      RGB toggle.
- [ ] Bootloader entry: Mod+macro1 (left, Linux mode), Mod+macro2 (left, works in
      both modes), Mod+macro3 (right) — then reset without flashing (paperclip or
      power cycle). In macOS mode Mod+macro1 triggers the screenshot instead
      (expected shadowing).
- [ ] Battery level reported / indicators plausible on both halves.

## Result

Record date, Mod+V string, commit, and any failures in the GitHub Release notes.
