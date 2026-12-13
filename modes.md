# Modes

cutSIGHT has two modes. It always **starts in hover**, aiming with the cursor,
whatever happens to be selected. While the tool is open, `A` switches to the
current edge selection and back, and the header always says which mode you are
in.

| Mode | How you get there | Header reads |
|---|---|---|
| Hover | Always, on `Ctrl+R` | `cutSIGHT:` |
| Selected edges | `A`, while edges are selected | `cutSIGHT [selected edges]:` |

```{figure} _static/header-selection.png
:alt: The header in selected-edges mode

In selected-edges mode the header drops reach and direction: the selection
decides the extent.
```

The selection never takes the cut over on its own. After almost any operation
something is left selected — an extrude leaves the new face, and a cut of
cutSIGHT's own leaves the loop it just made, with
[Select Result](preferences.md#behaviour) on — and none of that means you want
the next cut somewhere other than where you are pointing. So `Ctrl+R` answers
the cursor every time, and the selection waits behind one key.

## Hover

The tool follows the cursor and cuts the edge ring running through whatever is
under it.

There is no distance threshold on picking: the nearest edge of the surface under
the cursor always wins, so hovering the middle of a face still targets a ring,
the way Loop Cut does. Candidate edges come from the face the ray actually hits
plus its neighbours, and edges that turn out to be hidden behind the surface are
discarded. It also works across every mesh in multi-object edit mode; the
nearest hit wins.

## Selected edges

Select the edges you want, press `Ctrl+R`, then press `A`. Every selected edge
gets a cut and the mouse slides them all together, from one end of the ring to
the other. `A` again hands the cut back to the cursor; the switch is available
until you place the cut with the first click, not during the slide.

```{figure} _static/selection.png
:alt: A cut running on three selected edges

With `A` pressed on an edge selection the cut runs on those edges, and the
readout says `Selection`.
```

The selection is first grouped into ordered chains by walking the ring *inside*
the selection, which keeps a consistent reference rail. Separate chains — two
parallel loops, or lone edges — are then compared against the first one and
flipped if they point the other way. Without that step the cuts would zig-zag,
because a factor measured from each edge's own first vertex means nothing when
the edges are not oriented the same way.

Faces are never read: selecting faces and running the tool treats their edges as
unselected, so `A` has nothing to switch to.
