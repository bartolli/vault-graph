# Labels and edges

**Status** as-built · extracted from the README on 2026-08-22

> Which notes get a label, and how edges are curved so chords do not cross the hub.

## Labels


**Nothing is permanently labelled.** Notes are named on hover, on click, and in
search results, and that is the whole of it. A *Labels (hubs)* slider used to add
the N most-linked notes; it was removed along with *Min. links* — see the changelog.

Labels are never left to Sigma to thin. Sigma thins them on a viewport grid, which
assumes nodes are spread out — false by construction here, where every hub is packed
into the centre and they all compete for one grid cell. The result was arbitrary:
rank 1 (142 links) went unlabelled while rank 16 showed. So `nodeStyle` clears
`label` outright for anything that is not hovered, selected or a search hit, and
nothing reaches the grid to be thinned.

There are no group labels on the canvas either. Groups are identified by the sidebar
legend (name, colour, count) and by hovering a note. The rim-label ring that used to
sit outside the disc is gone, which is also why `fit()` now frames tighter — nothing
extends past the outermost notes.

`hubRank` survived both removals and is still load-bearing: it orders notes
best-connected-first *within* a cell (which is what puts hubs near the centre of the
disc) and orders the unlinked notes packed into the hub hole. It is no longer read by
anything to do with labels.

## Edges


Links are curved **by default**; the **Curve away from hub** switch turns them back
into straight lines. The default follows the single most consequential number in the
diagnostics: **only 8.9% of links stay inside one PARA folder.** The other 91% join
notes in different wedges, and two rim notes on opposite sides of the disc are joined
by a line straight through the middle. At 1419 links that is a flat grey wash over
the hub — which is exactly where the inner ring lives. Straight is the case that
needs the excuse, so it is the one behind the switch.

Curved, the dead centre clears completely and the density reorganises into a swirl
just outside it. It is **not a strict win**, which is why the switch exists at all
rather than the curves simply replacing the lines: the inner ring still sits inside
that swirl, so the haze moved rather than vanished. Which reads better depends on
whether you are looking at the hub or at one folder's wedge.

The switch is deliberately **not** reset by Refresh. It changes how the canvas is
drawn rather than what it shows, so it behaves as a preference that persists, unlike
every filter around it.

Three things make it work:

- **The bow is scaled by how close the chord would have passed to the centre**, not
  applied uniformly. Distance from the origin to the chord's *line* gives ~0 for a
  link aimed through the hub and ~R for one hugging the rim; the ramp is squared, so
  most links stay near `CURVE_MIN` (0.05) and only the genuine hub crossings reach
  `CURVE_MAX` (0.55). Uniform curvature was tried first and reads worse — it bends
  the short intra-wedge links, and their straightness is what carries "these two
  notes are near each other".
- **The sign is chosen per edge so the bow always points outward.** Sigma bows to
  the +90° side of source→target, which is an arbitrary side relative to the disc, so
  the normal is tested against the chord's midpoint and negated when it disagrees.
  Measured on this vault, 63% of edges come out negative — that is the sign doing its
  job, not a bug.
- **The toggle is a per-edge `type` in the edge reducer**, so both programs are
  registered up front and switching costs a `refresh()` rather than a renderer
  rebuild.

One trap, and it cost the page's whole init: **the programs hang off the UMD
namespace object, not off the Sigma class.** The bundle sets `Sigma.Sigma` and
`Sigma.rendering` on the same export, so `SigmaCls`, which resolves to
`Sigma.Sigma`, has no `.rendering` at all. Reaching through it throws inside the
init `setTimeout`, which presents as a page stuck forever on "Laying out graph..."
with an empty console. The existing warning in this note about `Sigma.rendering` vs
`Sigma` meant the namespace; this is the same trap one level down.

## The focus web sits above the dim notes

Sigma paints every edge on its bottom layer and every node above that, so the edges lit
by a hover or a click ran **under** the notes they crossed, and each dim disc cut a grey
gap out of a blue line. The hovers canvas sits above the nodes layer -- so `drawFocusWeb`
strokes every edge with both ends in the focus set there once more (the
neighbour-to-neighbour ones included -- the reducer lights those too; the curve program's
own geometry: control point = chord midpoint + curvature x chord normal; thickness
`max(minEdgeThickness, scaleSize(size))`), then re-draws the focus neighbours' discs over
the web on the same canvas, and `drawHover` paints the label pill last. Stacking becomes
dim notes < web < lit notes < pill. Not by marking the neighbours `highlighted`: that lifts
them onto `hoverNodes`, which is above the pill as well, and in the plugin the lit discs
covered the focus note's name. Halo-typed notes are left as they are (their ring would be
flattened), so a highlighted neighbour stays under the web. Alpha follows the hover ramp,
so the web arrives with the dim rather than popping in over it.

Measured on both synthetic vault shapes (`scripts/make-test-vault.mjs --notes 700` and
`--notes 10000`) with the best-connected note selected, sampling every lit curve at 1%
steps and keeping the samples that fall geometrically inside a non-focus disc. 700 notes,
an 83-link hub, 200 lit edges, 1,306 samples inside dim discs: **before 141 read blue and
1,118 read `--dim`; after 1,306 blue, 0 dim.** 10,000 notes, a 313-link hub, 467 lit
edges, 18,660 inside dim discs: **before 1,814 blue and 13,221 dim; after 16,619 blue,
0 dim**, the remaining 2,041 under the focus note's own label pill or a lit neighbour's
disc, both of which sit above the web on purpose. `__vg.checkFocusWeb()` in the console does exactly that -- composite
`renderer.getCanvases()` onto a 2D canvas, sample the curves inside every non-focus
`scaleSize(size)` radius and report `{ blueAtGaps, dimAtGaps, underLabel, otherAtGaps,
webOK }`. Two details of the sampling are load-bearing: the web is 1.7px wide and sampled
at one device pixel, so a sample looks one pixel around before calling a miss; and a
sample the hovers canvas itself has painted opaque and not blue is under the pill or a
lit disc, told apart by that alpha rather than by colour (the dark pill background is within
colour distance of `--dim`, and the first cut of this check miscounted 470 pill pixels
as gaps at 10,000 notes).
