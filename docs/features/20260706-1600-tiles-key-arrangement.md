# Keyboard-driven tile rearranging

## What was implemented
A new `secondaryMod` (`SUPER + SHIFT`) modifier was added alongside the existing `mainMod` (`SUPER`) in [keybinds.lua](/keybinds.lua), paired with the arrow keys to move/swap the focused tiled window with its neighbor in a given direction:

```lua
-- Move/swap the focused window with its neighbor in a direction; dwindle
-- reflows sizes automatically, same as SUPER + drag onto another tile.
hl.bind(secondaryMod .. " + left",  hl.dsp.window.move({ direction = "left" }))
hl.bind(secondaryMod .. " + right", hl.dsp.window.move({ direction = "right" }))
hl.bind(secondaryMod .. " + up",    hl.dsp.window.move({ direction = "up" }))
hl.bind(secondaryMod .. " + down",  hl.dsp.window.move({ direction = "down" }))
```

This mirrors the existing focus-movement binds (`mainMod + arrow` → `hl.dsp.focus({ direction = ... })`), following the common Hyprland/i3-style convention: `mod+arrow` moves focus, `mod+shift+arrow` moves the window itself.

`hl.dsp.window.move({ direction = ... })` is Hyprland's native tiling move — it swaps the active window with whichever neighbor sits in that direction within the dwindle tree, and the layout automatically recalculates/resizes both windows to fit their new slots. No custom geometry math or window-state tracking was needed; the dispatcher already handles the "grab a tile, drop it on another, everything reflows" behavior on its own.

At a screen edge with no neighbor to swap with, the same native dispatcher falls through to moving the window onto the adjacent monitor's workspace (relevant here since [monitors.lua](/monitors.lua) defines two side-by-side monitors) — this comes for free from Hyprland, not something built for this feature.

No conflicts were introduced: `SUPER + SHIFT + <arrow>` was unused before this change (only `SUPER + SHIFT + [0-9]` and `SUPER + SHIFT + S` existed), and the existing `SUPER + <arrow>` focus binds are untouched.

## In a nutshell
Windows-style Snap Assist doesn't translate cleanly to Hyprland because floating and tiled windows are separate subsystems there — so instead of faking snapping with floating windows, this feature adds a keyboard shortcut (`SUPER+SHIFT+arrow`) that does what dragging a tile onto another tile with the mouse already does: jump the focused window into a neighboring tile, swap places, and let the layout auto-resize both to fit.
