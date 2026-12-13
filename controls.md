# Controls

While the tool runs it lists only the keys that do something at that moment —
along the viewport header, or next to the cursor if you prefer, which is
[Preferences ▸ Behaviour ▸ Controls](preferences.md#behaviour). The table below
is the full set.

## Aiming and cutting

| Input | Action |
|---|---|
| Move mouse | Aim at an edge, or position the cut |
| Wheel | Number of cuts |
| Type a number | Exact offset in scene units |
| `Shift` + Wheel | Reach: from the whole ring down to a single edge |
| `D` | Propagation direction: both sides / one side / the other |
| `E` | Distribution: proportional / parallel A / parallel B |
| `A` | Cut the selected edges instead of the aimed one, and back |
| `Tab` | Next path, where an earlier cut split a face ahead (shown only then) |
| `Ctrl` (hold) | Snap the cut along the edge, and to vertices an earlier cut left ahead |
| `Ctrl` + Wheel | Change the snap increment |
| `LMB`, `RMB`, `Enter` | Confirm |
| `Esc` | Cancel, restoring the mesh |
| `MMB` | Passes through, so you can orbit while the tool is open |

## After cutting

`F9`, or the Adjust Last Operation panel in the bottom left, reopens the
settings. See [Adjusting after the cut](redo.md).

## Not bound

Every other key does nothing. The tool will not commit because you pressed
something unmapped; only `LMB`, `RMB` and `Enter` confirm, and only `Esc`
cancels.
