# Shortcut conventions

The firmware provides the logical modifiers (see [architecture.md](architecture.md));
the shortcuts below work through plain modifier mapping. **None of these are firmware
macros.**

All four logical modifiers are **mirrored on both thumb clusters** (CTRL = outer
smalls 35/38, WM = inner smalls 36/37, APP = Home/PgUp spots 52/53, ALT = End/PgDn
spots 67/68), so every chord below can be made with either hand — including one-handed
with the left while the right hand is on the mouse (e.g. APP+C to copy). The displaced
nav keys are Fn+Left/Right = Home/End, Fn+Up/Down = PgUp/PgDn.

## Application shortcuts (APP = Home/PgUp thumb spots, both halves)

Same physical chord on both OSes:

| Action | Physical | macOS emits | Linux emits |
|---|---|---|---|
| Copy | APP + C | Cmd+C | Ctrl+C |
| Paste | APP + V | Cmd+V | Ctrl+V |
| Cut | APP + X | Cmd+X | Ctrl+X |
| Undo | APP + Z | Cmd+Z | Ctrl+Z |
| Save | APP + S | Cmd+S | Ctrl+S |
| Find | APP + F | Cmd+F | Ctrl+F |
| Select all | APP + A | Cmd+A | Ctrl+A |
| Close tab | APP + W | Cmd+W | Ctrl+W |
| New tab | APP + T | Cmd+T | Ctrl+T |

On Linux, APP and CTRL both emit native Control from different physical keys — that is
intentional.

## Terminal (CTRL = outer top smalls, both halves)

CTRL always emits native Control on both OSes, so standard shell/tmux/Neovim behavior
is untouched: Ctrl+C (interrupt), Ctrl+D (EOF), Ctrl+Z (suspend), Ctrl+R (history
search), Ctrl+A / Ctrl+E (line navigation), tmux prefix, etc.

Clipboard in Kitty uses CTRL+Shift+C / CTRL+Shift+V on both OSes.

## Window management (WM = inner top smalls, both halves)

Desired cross-platform conventions (firmware emits WM = Super on Linux, Option on macOS;
the window managers implement the actions):

| Action | Physical |
|---|---|
| Switch workspace | WM + 1–9 |
| Move window to workspace | WM + Shift + 1–9 |
| Focus left/down/up/right | WM + H / J / K / L |
| Move window left/down/up/right | WM + Shift + H / J / K / L |
| Open terminal | WM + Enter |
| App launcher | WM + Space |
| Toggle fullscreen | WM + F |
| Close window | WM + Q |
| Toggle floating | WM + V |

## Macro keys (inner-edge small keys)

| Key | Emits on Linux | Emits on macOS | Intended action |
|---|---|---|---|
| macro1 (pos 20) | Super+P | Ctrl+Cmd+Shift+4 | Screenshot (region to clipboard on macOS; Hyprland binds Super+P below) |
| macro3 (pos 21) | Super+Space | Cmd+Space | Launcher (Hyprland) / Spotlight (macOS) — same physical key, same chord |
| macro2 (pos 34) | Ctrl+B | Ctrl+B | **tmux prefix** as one tap: `34, f` sessionizer, `34, h/j/k/l` panes, `34, \|`/`-` splits |
| macro4 (pos 39) | Ctrl+Shift (held) | Ctrl+Shift (held) | **Kitty prefix** (`kitty_mod`): hold + C/V clipboard, T/W tabs, E URL hints, P path hints, etc. |

The prefix keys work identically in both OS modes (Kitty and tmux use the same chords
everywhere). Pos 39 is on the right half because most Kitty follow-up keys are on the
left half; the tmux prefix is tap-then-tap, so hand placement matters less.

---

# Recommended host configuration (OUT OF FIRMWARE SCOPE)

The firmware work does not modify any host configuration. To complete the unified
experience, align the hosts as follows — each change is made on the host, not here.

## Hyprland (Linux)

Use `SUPER` as `$mainMod` so WM (Super) drives the conventions above, e.g. in
`hyprland.conf`:

```conf
$mainMod = SUPER
bind = $mainMod, 1, workspace, 1            # … 2-9
bind = $mainMod SHIFT, 1, movetoworkspace, 1
bind = $mainMod, H, movefocus, l
bind = $mainMod, J, movefocus, d
bind = $mainMod, K, movefocus, u
bind = $mainMod, L, movefocus, r
bind = $mainMod SHIFT, H, movewindow, l     # … J/K/L
bind = $mainMod, RETURN, exec, kitty
bind = $mainMod, SPACE, exec, <launcher>
bind = $mainMod, F, fullscreen
bind = $mainMod, Q, killactive
bind = $mainMod, V, togglefloating
bind = $mainMod, P, exec, hyprshot -m region --clipboard-only   # macro1 key emits Super+P
```

## OmniWM (macOS)

Configure OmniWM to use **Option** as its primary modifier and mirror the same actions
(workspace switch on Option+1–9, focus on Option+H/J/K/L, move with Shift added,
Option+Enter → Kitty, Option+Space → launcher, Option+F/Q/V as above).

## Kitty (both OSes)

Ensure consistent clipboard bindings in `kitty.conf` (Linux default already matches;
set explicitly on macOS where Cmd+C/V are the defaults):

```conf
map ctrl+shift+c copy_to_clipboard
map ctrl+shift+v paste_from_clipboard
```

Note: on macOS, Kitty's default Cmd+C/Cmd+V also keep working — APP+C in a terminal
copies via Cmd+C there. On Linux, APP+C in a terminal emits Ctrl+C (interrupt), which
is standard Linux terminal behavior; use CTRL+Shift+C to copy, as usual.
