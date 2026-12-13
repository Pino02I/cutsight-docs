# Changelog

## 1.0.1

Fixed: an existing edge selection no longer takes the cut over by itself.

`Ctrl+R` now always aims with the cursor. The old behaviour meant that anything
left selected by a previous operation decided where the cut went — and since
**Select Result** leaves the new loop selected, every cut armed the next one,
while a fresh file hands you a default cube with all of its edges selected. The
result was cuts landing far from the cursor, on every ring at once.

- The cut always starts in hover mode, whatever is selected
- `A` switches to the selected edges while the tool is open, and back
- Header, sidebar and preferences list `A` wherever a selection exists

Fixed: a ring now carries on through faces an earlier, partial cut split.

A reach that covers only part of a ring leaves a five-sided face at each end of
the cut. Those faces used to stop the ring walk, so the cut could never be
continued on the other side of the mesh — pointing there gave a short cut on
the wrong faces instead. A face like that is geometrically still a quad, with
an extra vertex in the middle of one side, so the walk now reads it as one and
crosses it.

- The new loop runs **straight** through those faces: its position is carried
  along the whole side, not restarted on each piece of it
- Where the side ahead is split, the loop takes the piece it actually runs
  through; `Tab` sends it through the next one instead, and the readout shows
  which path is in use (`path 1/2`)
- A loop that lands exactly on the vertex the earlier cut left is merged into
  it, so the faces close up as clean quads; with `Ctrl` held the cut snaps to
  those vertices
- Sliding after the click keeps every vertex on the piece of edge it was born
  on, so the slide never drags one past the old cut
- **Path** in the [redo panel](redo.md) replays the `Tab` choice
- Faces with a real extra corner still stop the walk as before

Reported by Alexander Lang.

Added: the live controls can follow the cursor instead of the header.

- **Preferences ▸ Behaviour ▸ Controls** — Header, or Next to the Cursor
- **Preferences ▸ Behaviour ▸ Text Size** — scales everything drawn at the
  cursor, from 0.8 to 3.0, for high resolution displays
- Next to the cursor the list sits under the readout, smaller and dimmer, and
  flips above the cursor when there is no room below
- With the cursor readout off the controls fall back to the header

Reported by Alexander Lang, with the screenshots that made it reproducible.

## 1.0.0

First release.

- Hover picking of edges, occlusion-aware, with no distance threshold, across
  every mesh in multi-object edit mode
- Live overlay preview, with one polyline per cut and a centre loop marking the
  middle
- Two-phase cutting: the first click applies, then it slides live on the real
  mesh until confirmed
- Reach adjustable one edge at a time, from the whole ring down to a single
  edge, with a choice of direction
- Proportional, Parallel A and Parallel B distribution
- Snapping with an increment ladder from 1% to 50%, adjustable while running
- Several cuts travelling together as a rigid group
- Selection mode for an existing edge selection
- Every setting editable afterwards in Adjust Last Operation (F9)
- Contextual header listing only the keys that are live
