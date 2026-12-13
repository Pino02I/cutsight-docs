# Preferences

**Edit ▸ Preferences ▸ Add-ons ▸ cutSIGHT**

```{figure} _static/preferences.png
:alt: The cutSIGHT preferences panel in Blender

Everything the add-on exposes, on one panel: behaviour, overlay colours, the
shortcut, and the in-place list of controls.
```

## Behaviour

**Snap Increment** — the starting value for `Ctrl` snapping, from 1% to 50%.
Default 10%. Changeable while the tool runs with `Ctrl` + Wheel.

**Distribution** — whether a cut starts out Proportional, Parallel A or
Parallel B. Default Proportional. Cycled with `E`.

**Max Cuts** — upper limit for the wheel. Default 10.

**Propagation On by Default** — whether the cut starts covering the whole edge
ring or a single edge. Default on, since the tool takes the place of Loop Cut and
that is the behaviour muscle memory expects. `Shift` + Wheel changes it while the
tool runs.

**Select Result** — select the new vertices and make the last one active, so you
can move them straight away. Default on.

**Show Cursor Readout** — the text next to the cursor. Default on.

**Show Distance** — the measured distance under that text, in scene units.
Default on. Turning it off keeps the status line and drops the number.

**Text Size** — how large everything drawn next to the cursor is: the readout,
the distance under it and, when they are there, the keys. Default 1.0, from
0.8 to 3.0. The sizes keep their relationship to each other, so the readout
stays the thing you read first whatever you set. It does not touch the header,
which follows Blender's own interface scale.

**Controls** — where the list of live keys is shown while the tool runs.

| | |
|---|---|
| **Header** | Along the top of the viewport. The default, and the one that leaves the mesh clear. |
| **Next to the Cursor** | Under the readout, following the mouse, so the keys are where your eyes already are. |

The list is the same in both places and holds only the keys that do something
at that moment. Next to the cursor it is drawn smaller and dimmer than the
readout — the numbers are what you read, the keys are what you glance at — and
it flips above the cursor when there is no room below. With **Show Cursor
Readout** off the controls go back to the header, so they are never nowhere.

## Appearance

| Setting | Default | What it colours |
|---|---|---|
| Target | amber | the edge or ring being aimed at |
| New Geometry | green | the cuts that will be created |
| New Vertices | green | the new vertex positions |
| Centre Marks | light grey | the midpoint guide, when the cut passes through it |
| Readout | white | the text beside the cursor |
| Distance | pale blue | the measured distance under it |
| Line Width | 2.5 | overlay lines |
| Point Size | 6.0 | overlay points |

## Keymap

The shortcut is editable in place, in the **Keymap** box. It defaults to `Ctrl+R`
in the Mesh keymap, which shadows Loop Cut.

Because cutSIGHT's entry lives in the add-on keyconfig rather than replacing
Blender's, rebinding it to something else brings Loop Cut straight back — there
is nothing to restore.
