# Petal drawing API

`from petal import ...` everything below. A drawing is sheets of views of parts, with dimensions and
notes on them. Every size is measured from the model: you say what to dimension and how to write it,
never the value. Views, notes and tables go where `at=` puts them, and overlaps and anything past the
border are reported, not moved; a dimension without `at=` is placed by rule. Sheet positions are mm
from the sheet's bottom left.

Examples draw this part:

```python
base = sketch_on(XY)
outline = base.rectangle(corner=(0, 0), width=100, height=50)
holes = [base.circle(center=c, radius=2.5) for c in ((32, 25), (68, 25), (50, 7), (50, 43))]
plate = base.extrude(length=8).fillet([edge(outline.left, outline.bottom), edge(outline.left, outline.top)], radius=5)
cutter = sketch_on(XZ)
slope = cutter.polygon([(78, 10), (102, 10), (102, 3)])[2]
plate = plate.cut(cutter, through=True)
top = sketch_on(face(base.end).of(plate))
boss = top.circle(center=(50, 25), radius=10)
part = (plate + top.extrude(length=12)).chamfer(edge(boss, top.end), distance=1)
drill = sketch_on(face(top.end).of(part))
bore = drill.circle(center=(50, 25), radius=5)
part = part.cut(drill, through=True)
```

## Sheets

```python
sheet = drawing(size="A3", title="Plate", number="PL-100", material="6061-T6")
```
A sheet: `size` is "A4" to "A0", "ANSI A" to "ANSI E", or (width, height) mm; `portrait=True` stands it up.

```python
drawing(scale="1:2")
```
The scale of every view without its own: a number or a ratio.

```python
drawing(scale_text="<view>/<model>", scale_names={"1:1": "FULL SIZE", "1:2": "HALF SIZE"})
```
How scales are written in captions and the title block: `scale_text` lays out the view's and the model's sides, `<view>:<model>` (2:1) unless given; a scale in `scale_names` is written as its name instead.

```python
drawing(projection="first")
```
First- or third-angle projection; third unless given.

```python
drawing(units="in", decimals=3, leading_zero=False, signed_zero=True)
```
Dimensions in inches, every length to 3 places unless a dimension says otherwise, written `.250` rather than `0.250`, and a zero deviation with its sign (`+.000`), as ASME's inch practice writes them. Without `decimals=`, each number takes the places it needs, up to six: a model measures no finer, so a size such as an angle of 26.5650512° is written 26.565051. A size those places can't write exactly is reported, never rounded, unless `rounding=` says how: see Dimension options.

```python
drawing(angles="minutes")
```
Angles in degrees and minutes, `53°48'`, or `"seconds"`, `53°48'30"`, every angle a dimension or callout writes; `"degrees"` (`53.8°`) unless given. An angle that isn't a whole number of them is reported, never rounded.

```python
drawing(units="mm", dual="in", dual_decimals=4, dual_rounding="half up")
```
Inches after each dimension in brackets, its tolerance converted too, every number in them (size, tolerance, limits) to `dual_decimals` places, rounded as `dual_rounding` says: `Ø12 ±0.05 [0.4724 ±0.0020]`. A conversion rarely ends, so `dual=` needs both. `"down"` rounds toward zero, so a ± or +/- tolerance in the brackets is never wider than the size's; limits are each rounded the same way, so the lower one rounds down too.

```python
drawing(aligned_text=True)
```
Dimension text along its dimension line, above it, read from the bottom or the right (ISO 129-1), instead of level in a break in the line.

```python
drawing(callouts={"diameter": "<> DIA", "radius": "<> R", "count": "<> <n> PLACES", "basic": "<>\nBSC", "reference": "<> REF"})
```
What callouts write, each a template, `<>` standing for what it wraps. Petal writes these unless told otherwise:

| Callout | Writes | Wraps |
|---|---|---|
| `count` | `<n>X <>` | a callout of several alike features: `4X Ø5` |
| `spaces` | `<n>X <pitch> = <>` | equal spaces, `spaced=True`: `8X 12.5 = 100` |
| `diameter`, `radius` | `Ø<>`, `R<>` | a size with its tolerance |
| `spherical diameter`, `spherical radius` | `SØ<>`, `SR<>` | |
| `arc length` | `⌒<>` | |
| `basic`, `reference`, `inspection` | `box`, `(<>)`, `oval` | the first line of a dimension of that `kind=`: boxed, in an oval, or words |
| `through` | `<> THRU` | a through hole's size |
| `depth` | `<> ↧<depth>` | a blind hole's size, or a thread's |
| `counterbore` | `⌴Ø<entry> ↧<entry_depth>` | |
| `countersink` | `⌵Ø<entry> X <entry_angle>` | |
| `chamfer` | `<size> X <angle>` | `<second>` for its other setback |
| `zone` | `Ø<>` | a frame's round tolerance zone |
| `frame` | `<symbol>\|<tolerance>\|<datums>` | a frame's cells, `\|` between them: `"<symbol> <datums> <tolerance>"` is one undivided box |
| `datum` | `<>` | a datum symbol's letter: `"-<>-"` writes `-A-` |

ISO 129-1 writes `{"count": "<n>× <>", "chamfer": "<size> × <angle>", "through": "<>"}`. A 1960s drawing (MIL-STD-8) writes the symbol after the size in words: `{"diameter": "<> DIA", "radius": "<> R", "count": "<> <n> PLACES", "basic": "<> BSC", "reference": "<> REF", "depth": "<> <depth> DEEP", "zone": "<> DIA", "frame": "<symbol>|<datums>|<tolerance>", "datum": "-<>-"}`.

```python
drawing(captions={"section": "<letter>-<letter>", "detail": "<letter>", "auxiliary": "<letter>", "scale": " (<scale>)"})
```
What views write under them, as ISO 128 does: `A-A`, `B (2:1)`. Unless told otherwise: `elsewhere` `SHEET <sheet> ZONE <zone>` (or `<row>` and `<column>`) under a view on another sheet than its parent, saying where it is cut, and by the parent's mark, saying where it is; `section` `SECTION <letter>-<letter>`, `detail` `DETAIL <letter>`, `auxiliary` `VIEW <letter>`, `projected` `VIEW <letter>` (a projected view given a letter); `scale` `\nSCALE <scale>` after the caption of a view at a scale other than the sheet's, and `rotated` `\nROTATED <angle> <direction>` (CCW or CW; `<turn>` is ↺ or ↻) after one turned by `rotate=`, each on a line of its own where it starts with a newline.

```python
drawing(finish_symbol="check")
```
Surface finish marks as the old check mark, its text in its V, instead of ASME Y14.36's symbol with its text under a bar.

```python
drawing(threads="asme")
```
A thread seen end on as a full dashed circle, as ASME Y14.6's simplified representation draws it, instead of ISO 6410's thin three-quarter circle.

An extension line from a hole's center or a cylinder's axis is its centerline drawn on, in the `center_extension` line style (the centerline's look unless `lines=` says), and runs to the dimension line from whichever side it is on.

```python
drawing(datum_triangle=False, separate_letters=True)
```
Datum symbols' stems straight on their features, with no triangle, as on 1960s drawings; and datums and lettered views each lettered from A, so datum A and SECTION A-A can both be.

```python
drawing(sizes={"text": 3})
```
The dimensions', notes' and tables' text height (mm).

```python
drawing(zones=(8, 6))
```
8 columns and 6 rows of zones labelled on the border; none unless given. Past Z, rows go AA, BB, ...

```python
drawing(centering="arrows", sizes={"centering": 5})
```
A mark at the middle of each side of the border: `"arrows"` that long in the margin, pointing at the border, or `"lines"` from the sheet's edge to that far past it (ISO 5457); none unless given.

```python
drawing(underline_captions=True)
```
Views' captions underlined, each line.

```python
drawing(cutting_line="ends", sizes={"cutting_end": 8})
```
Cutting-plane lines drawn only at their ends and turns, that long, not across the view; `"full"` unless given.

```python
drawing(hatch=Hatch((45, 2.5), (135, 2.5)))
```
How sections and break-outs line what they cut, unless a view says otherwise; `False` for none.

```python
drawing(hatch={base: Hatch((45, 2.5)), jaw: Hatch((135, 2.5)), pin: Hatch((45, 1))})
```
For an assembly, each part's own, by the part or any copy of it, so adjacent parts are told apart and a part is lined alike in every view. A view that cuts a part the dict leaves out is reported and left out.

```python
drawing(lines={"visible": 0.7, "hidden": (0.35, (4, 2)), "mating": (0.35, (6, 2))})
```
A line style's width (mm), or width and dashes (drawn, gap, ...). A new name adds a style for `style=`.

```python
drawing(sizes={"arrow": 2.5, "first": 12, "border": 15})
```
Sizes in sheet mm. They are:
- `arrow` and `arrow_width`: the arrowheads
- `extension_gap` and `extension_past`: extension lines' gap from what they extend and overshoot past the dimension line
- `first` and `clearance`: from the view to the first dimension, and between dimensions
- `shoulder`: a leader's level end
- `center_mark` and `center_past`: center marks and how far they reach past the circle
- `tolerance`: stacked tolerance text, per text height
- `label`: view letters and captions
- `zone_label`: the border's zone labels
- `centering`: centering marks' reach past the border, or their arrows' length
- `cutting_end`: a cutting-plane line's ends and turns: thick chain over it, or alone with `cutting_line="ends"`
- `border`: the border's margin

```python
drawing(arrowhead="open")
```
How dimensions and leaders end: "filled", "closed", "open", "dot", "tick" or "none".

```python
drawing(slant=15)
```
All lettering leans right that many degrees, as ISO 3098 type B slanted lettering does.

```python
return {"part": part, "drawing": [sheet, second]}
```
A list of sheets is one drawing: "SHEET 1 OF 2", "2 OF 2". Its sheets agree on number, units and projection; share settings with `common = dict(...)` and `drawing(**common)`.

## Title block

```python
drawing(revision="B", finish="ANODIZE", drawn_by="J. SMITH", date="2026-11-22", company="ACME", checked_by="A. LEE")
```
The title block's fields: any keyword that isn't a setting fills the `{field}` of that name, and `linear_tolerance=`, `angular_tolerance=` and `gdt_standard=` (ASME Y14.5-2018) change those. A field no cell shows, or a `{field}` nothing gives, is reported.

```python
drawing(title_block=[Cell((0, 0, 120, 12), "TITLE", "{title}", height=4, bold=True), Cell((120, 0, 180, 12), "SHEET", "{sheet}")])
```
Your own title block: cells with a box (x0, y0, x1, y1) mm from the block's bottom left, a caption, and text with `{field}`s `height=` mm high (text a cell can't hold is reported, never shrunk); `align="start"|"middle"|"end"`. `ASME_TITLE_BLOCK` unless given, `ISO_TITLE_BLOCK` after ISO 7200, or `title_block=False` for none.

```python
Cell((0, 0, 40, 12), image="logo.png")
```
A cell holding a PNG or JPEG, such as a logo, its path from the model file's folder.

Fields: `{title}` `{number}` `{revision}` `{material}` `{finish}` `{drawn_by}` `{date}` `{company}`, and on
every sheet `{scale}` `{size}` `{sheet}` ("2 OF 3") `{sheet_number}` `{sheets}` `{units}` `{projection}`
`{linear_tolerance}` `{angular_tolerance}` `{gdt_standard}` `{projection_symbol}`.

```python
drawing(sheet_number="1.10")
```
The sheet's number as written, in `{sheet_number}`, `{sheet}` ("1.10 OF 4") and `captions["elsewhere"]`'s `<sheet>`; its place in the drawing unless given.

## Placing

```python
at=(120, 150)
```
A point on the sheet, mm from its bottom left. Views, notes, tables, images and annotations all take `at=`.

```python
at="C6"
```
The middle of a zone of those `zones=` gives, A1 in the corner `drawing(zone_start=)` names: "bottom right" unless given, rows lettered up and columns numbered leftward (ASME Y14.1); "top left" letters them down and numbers them rightward (ISO 5457).

```python
at="top right"
```
A place inside the border: "top left", "top", "top right", "left", "center", "right", "bottom left", "bottom" or "bottom right". The item's matching place goes there.

```python
anchor="bottom left"
```
Which place on the item's box goes at `at=`; its center unless given.

```python
sheet.view(part, FRONT, at=(120, 150), anchor=(0, 0, 0))
```
A view's anchor can also be a model point or reference: here the part's origin goes at (120, 150).

## Views

```python
front = sheet.view(part, FRONT, at=(120, 150))
```
A view of a part: `FRONT`, `BACK`, `TOP`, `BOTTOM`, `LEFT`, `RIGHT` or `ISO`.

```python
sheet.view(part, Orientation(look=(1, 1, -1), up=Z), at=(330, 230))
```
A view from any direction: looking along `look`, with `up` pointing up the page.

```python
plan = front.projected("top", gap=30)
```
The part seen from a side of its parent, "top", "bottom", "left" or "right", lined up with it `gap` mm clear (20 unless given). Third angle puts the top view above, first angle below. The sides are the parent's own, so a section or auxiliary view has them too.

```python
front.projected("right", at=(330, 150))
```
Placed apart with `at=` instead of lined up.

```python
front.projected("right", at=(330, 150), letter="B")
```
A projected view with a letter: the parent gets an arrow and the letter on the side it is seen from, and the view the caption `captions["projected"]` writes, `VIEW B` unless told otherwise. A projected view has no letter unless given; `letter=True` takes the next one left.

```python
front.projected("right", at=(330, 150), letter="D", through=face(holes[1]))
```
Or a viewing-plane line through a reference or point, drawn as a cutting-plane line is, with an arrow and the letter at each end looking the way the view does: `captions={"projected": "VIEW <letter>-<letter>"}` writes "VIEW D-D".

```python
front.projected(45)
```
An auxiliary view, seen from degrees counterclockwise from the parent's right. It is lined up on the side it looks from, and the parent gets an arrow and letter.

```python
front.projected(face(slope))
```
An auxiliary view square onto a flat face its parent sees edge on, showing the face's true shape.

```python
cut = front.section(through=face(bore), along=Z)
```
A section, cut by a plane its parent sees edge on through a reference's axis or center (or a point), running `along` any direction in the parent's plane. The parent gets the cutting-plane line, arrows and letter: the line in the `cutting` style, thick throughout unless `lines={"cutting": ...}` says, with its ends and turns `sizes={"cutting_end": 6}` mm long in thick chain where ISO 128-44's thin chain wants them.

```python
plan.section(through=face(bore), along=X, side="top")
```
The side of the cut it is seen from: "top", "bottom", "left", "right", or degrees counterclockwise from the parent's own right, which turns with it. It goes where a projected view from there would; below the cut, or right of an upright one, unless given.

```python
plan.section(through=face(bore), along=(1, 1, 0))
```
A cut at an angle: the section lines up square to it, turned to match.

```python
plan.section(through=[face(holes[0]), face(holes[2])], along=X)
```
An offset section: the cut steps through each reference, jogging halfway between them.

```python
plan.section(through=face(bore), toward=[face(holes[1]), face(holes[3])])
```
An aligned section: from `through` toward two references or directions, the second leg turned into the first's plane.

```python
end.section(through=face(bore), toward=[(0, 0, -1), (0, -1, 0)], half="visible")
```
A half section: square legs take away only the quarter between them, seen from the second leg's side, so one half is cut and the other drawn whole, divided by a `"visible"` line or a `"center"` line as `half=` says. The parent's cutting-plane line turns at `through`, an arrow at each end pointing away from the quarter taken.

```python
end.section(through=face(bore), along=Y, letter=False, label=False)
```
A section with no letter on its cutting-plane line and no caption, as an old drawing's half sections have.

```python
plan.section(through=(22, 30, 5), along=Y, also=[(60, 30, 5), (98, 30, 5)])
```
The same cut taken at more places, alike: a cutting-plane line with the same letter at each; captions write `<n>`, how many places: `captions={"section": "SECTION <letter>-<letter>\nTYP <n> PLACES"}`.

```python
plan.section(through=face(bore), along=X, depth=10)
```
Keeps only what lies within 10 mm behind the cut.

```python
plan.section(through=face(bore), along=X, reach=40)
```
Ends the cutting-plane line 40 mm past the bore's axis each way, instead of out past the view: for a section cropped to one feature.

```python
front.section(through=face(clearance).of(jaw), along=Z, uncut=screws)
```
A section of an assembly cuts each part on its own, so parts that touch or overlap keep their own outlines and hatching. `uncut=` lists parts (a copy, or the part for all its copies) drawn whole where the plane runs through them, as shafts, pins, bolts, keys and rivets are; one wholly in front of the plane is still taken away. Break-outs take `uncut=` too; an aligned section doesn't.

```python
detail = front.detail(around=(60, 25, 20), radius=6, scale="2:1", at=(330, 60))
```
A detail of what lies within `radius` (model mm) of a point or reference, or within a box `size=(w, h)`, at its `scale`, bounded by a thin circle or box. `edge="freehand"` draws that edge as a thin freehand line, `edge=False` leaves it off. The parent gets the outline and letter.

```python
second = drawing(title="Plate", number="PL-100")
front.detail(around=(60, 25, 20), radius=6, scale="2:1", sheet=second, at=(200, 150))
```
A view made on another sheet of the drawing takes `sheet=` and `at=`. Both views say where the other is, as `captions["elsewhere"]` writes it: "SHEET 2 ZONE C4".

## View options

Every view takes these. A view made from another, a section too, takes its parent's scale (a detail gives its own), hidden, tangent, centers, hatch and shaded unless it gives its own.

```python
sheet.view(part, ISO, at=(330, 230), scale="1:2")
```
The view's scale.

```python
front.projected("right", hidden=True)
```
Hidden lines, dashed; none unless given.

```python
side.projected("right", hidden=[face(hole)])
```
Only these faces' and edges' hidden lines, as for a hole a note or datum points at.

```python
front.projected("left", tangent=False)
```
Edges between tangent faces: `True` (thin), `False` (left out), or a number: how much (sheet mm) to leave off each end.

```python
front.projected("bottom", centers=False)
```
Leaves out the center marks and axes of holes and bosses.

```python
front.projected("bottom", centers=[face(bore), face(holes[0])])
```
Marks only these: the center marks and axes of the holes and bosses they are faces of.

```python
plan.section(through=face(bore), along=Y, hatch=Hatch((45, 3), (45, 3, 0.8)))
```
How a section lines what it cuts: families of lines (angle, spacing), (angle, spacing, offset) or (angle, spacing, offset, dashes), angles in degrees counterclockwise from the sheet's right and lengths in sheet mm; `False` for none.

```python
sheet.view(part, ISO, at=(330, 230), shaded=True)
```
The part shaded under its lines.

```python
sheet.view(part, FRONT, at=(200, 60), rotate=90)
```
Turns a view placed with `at=` counterclockwise; its caption says so. Views lined up with it turn with it.

```python
plan.projected("top", label="VIEW FROM REAR")
```
The caption under the view; `False` for none. A section's is "SECTION A-A" unless given.

```python
plan.section(through=face(bore), along=Y, letter="D")
```
A section's, detail's or auxiliary view's letter, any text without spaces or "-". Otherwise the next one left: datums take theirs first, then A to Z without I, O and Q, then AA, BB, ...

## Changing a view

Each returns the view.

```python
front.broken(along=X, start=72, end=82)
```
Leaves out what lies between `start` and `end` along any direction in the view's plane (model mm from the origin, or references or points) and closes up to `gap=8` sheet mm. `shape="zigzag"`, `"straight"` or `"curve"`.

```python
plan.crop(around=face(bore), radius=20)
```
Keeps only what lies within `radius` of a point or reference, or within a box `size=(w, h)`. Its edge is left off unless `edge="thin"` or `"freehand"` (a partial view's break line) draws it.

```python
front.break_out(around=face(holes[0]), radius=8)
```
Cuts the view open within `radius` (or `size=`) of a point or reference, down to the plane through it, or through `to=`. The cut is hatched and its edge drawn thin.

```python
front.break_out(around=face(bore), half=X)
```
A half section: opens the half on the +X side of the axis, its edge the centerline.

```python
front.revolved(through=(100, 0, 10), along=X)
```
A revolved section: the part cut square to `along` (the way the member runs, in the view's plane) through a reference or point, its cut face turned a quarter turn into the view's plane there, outlined and hatched, the view's lines inside it left out.

```python
plan.line(face(holes[0]), face(holes[1]), style="center")
```
A line in the view through model points, `sketched()` corners or references as the view shows them: centerlines, a mating part (`"phantom"`), construction lines, bend lines; `closed=True` closes it.

```python
plan.circle(face(bore), 18, style="phantom")
```
A circle around a model point or reference, `radius` model mm; `start=` and `end=` (degrees counterclockwise from the view's right) for an arc.

```python
plan.marking("INTERFACE MODULE A19", at=(0.44 * IN, 0.22 * IN, 0.1 * IN), height=0.12 * IN)
plan.region((3.2 * IN, 0.9 * IN, 0.1 * IN), size=(0.8 * IN, 0.3 * IN), crossed=True)
plan.region((3.2 * IN, 0.4 * IN, 0.1 * IN), size=(0.6 * IN, 0.25 * IN), hatched=True, style="phantom")
```
Text marked on the part, to scale: letters `height` model mm high, the baseline starting at (`align=` centered on or ending at) a model point or reference, turned `rotate=` degrees; dimensions locate it from that point. A region on the part, `size` model mm around a point, turned `rotate=`: `crossed=True` for the ⊠ a part number is stamped in, `hatched=True` hatched as the view hatches, in any `style=`.

```python
plan.circle(circle_through([face(h) for h in holes]), style="center")
```
The circle through some centers, its radius measured: a bolt circle's centerline.

```python
plan.line(face(holes[0]), face(bore), style=(0.35, (6, 2)))
```
`style=` is a named style or a width (mm), or (width, dashes). The named ones are "visible", "hidden", "tangent", "hatch", "cutting", "center", "phantom", "chain", "thin", "frame", "border", "arrow", and any `lines=` adds.

## Dimensions

Each is on a view, measured from the model as that view shows it, and returns an `Annotation`. References are faces, edges, vertices, drawn segments, model points `(x, y, z)`, or the [special references](#special-references).

```python
plan.distance(face(outline.left), face(outline.right))
```
The distance between two references: square to a flat face seen edge on, or across or up the view between points. A cylinder counts by its axis.

```python
plan.distance(face(outline.left), face(holes[0]), along=X)
```
Measured along a direction, any in the view's plane.

```python
plan.distance(face(holes[0]), face(holes[2]), aligned=True)
```
Straight between two points.

```python
front.distance(face(slope))
```
The length of one straight edge or flat face seen edge on, or of an arc along it, written with ⌒.

```python
plan.distance(face(outline.left), [face(holes[0]), face(bore), face(holes[1])])
```
A baseline: from the first to each.

```python
plan.distance([face(outline.left), face(holes[0]), face(bore), face(holes[1])])
```
A chain: each to the next.

```python
plan.distance([face(h) for h in row], spaced=True)
```
Equal spaces: one dimension from the first to the last, written as `callouts["spaces"]` says, `8X 12.5 = 100`; `<n>` is how many spaces, `<pitch>` each one with the dimension's tolerance, and the total takes it too. Spaces that differ are reported.

```python
plan.distance(face(outline.bottom), [face(holes[2]), face(bore), face(holes[3])], ordinate=True)
```
Ordinate dimensions: a baseline with each value at the end of its own extension line.

```python
front.diameter(face(boss))
```
A diameter: across a cylinder seen from the side; seen end on, a line across the circle through its center, an arrowhead inside at each side, on out to its value, or a leader to the circle where both arrowheads don't fit inside.

```python
plan.diameter(face(bore), along=Y)
```
Seen end on, but as a distance across the circle that way.

```python
front.diameter(face(boss), thread="M20x1.5 - 6g")
```
A threaded shaft: the thread is written instead of the size, and drawn in every view that sees it end on or from the side, not in a pictorial one; a tapped hole's thread stops at a line across it, thick where a section cuts it open, dashed where hidden. A thread that doesn't fit what it is on (a shaft at its major diameter, a tapped hole between its tap drill and its major) is reported.

```python
plan.radius(face(edge(outline.left, outline.bottom)))
```
The radius of an arc seen end on, such as a round. The faces a fillet made take it in any view: its size is the fillet's, written once their surface is checked to have it (a blend the kernel could only approximate is reported, not written). A face no fillet made is reported with what made it.

```python
front.angle(face(slope), face(base.end))
```
The angle between two straight edges or flat faces seen edge on, on the side where most of each is drawn; with `at=`, on the side `at=` is, so a point across one line gives 180° less it. One cone seen from the side gives its taper.

```python
plan.angle(face(holes[1]), face(holes[3]), around=face(bore))
```
The angle between two centers about a third, as on a bolt circle: centerlines from the third out through each, its arc on the circle through them, or moved out with its value where the value finds no room there.

```python
plan.hole([face(h) for h in holes])
```
A hole callout read from the model: the count, size, through or depth, and any counterbore or countersink, as `callouts=` words them. A list must be alike.

```python
plan.hole(face(holes[0]), thread="M5x0.8 - 6H", thread_depth=6)
```
A tapped hole: the thread line first (`thread_depth` in the drawing's units), then the tap drill's if the hole is blind.

```python
detail.chamfer(face(edge(boss, top.end)))
```
A chamfer callout read from the model: "1 X 45°", or both setbacks where they differ.

```python
detail.chamfer(face(edge(boss, top.end)), angle_tolerance=5)                                           # 1 X 45° ±5°
detail.chamfer(face(edge(boss, top.end)), angle_tolerance=5, text="<size> X <angle_value>±<angle_tolerance> CHAMFER")
plan.hole(face(sink), angle_tolerance=(2, -1))                                                         # its countersink's angle, +2°/-1°
```
A chamfer's or countersink's angle with its own tolerance, in degrees: ± or (upper, lower). `<angle>` (and a hole's `<entry_angle>`) write it with the tolerance; `<angle_value>` and `<angle_tolerance>` write each alone.

A list of alike references (`diameter`, `radius`, `hole`, `chamfer`) writes the count: "4X Ø5".

## Dimension options

```python
plan.diameter(face(bore), tolerance=0.1)
```
±0.1, or `(0.1, -0.05)` for upper and lower deviations, in the drawing's units, as frame tolerances are.

```python
plan.diameter(face(bore), tolerance=(0.1, 0), limits=True)
```
Writes the size as its upper and lower limits, as the drawing's `callouts["limits"]` lays them out: `<upper|lower>`, the upper over the lower, unless told otherwise.

```python
end.diameter(face(od), tolerance=0.0015, text="<lower/upper> DIA")     # 1.979 over a bar over 1.982, DIA beside them
end.diameter(face(bore), tolerance=0.0002, text="<upper|lower> REAM")   # .7505 over .7501
```
In a template, `<top|bottom>` stacks two parts, `<top/bottom>` over a bar, at `sizes={"tolerance": ...}` of the text height (1.0 for full height).

```python
plan.diameter(face(bore), fit="H7")
```
A fit after the size.

```python
plan.diameter(face(bore), kind="basic")
```
"basic" (boxed), "reference" (in parentheses) or "inspection" (in an oval), as the drawing's `callouts=` mark them.

```python
plan.diameter(face(bore), decimals=2)
```
Every number of it to 2 places: the size, its tolerance and its limits (`4.01/3.99`). Without it, the drawing's `decimals=` for lengths, else each number as many places as it needs. A number those places can't write exactly is reported: the drawing states its model, so make the model's size one it can write.

```python
plan.distance(sketched(first.start), sketched(third.end), kind="reference", decimals=1, rounding="half up")
```
Rounded to `decimals=` places, for a size derived from others: "half up" (a half away from zero, .625 to .63), "half even", "up" (away from zero) or "down" (toward it). Nothing is rounded without it.

```python
deep = front.distance(face(top.start), face(groove.end), drawn=False)
front.distance(face(slot.left), face(slot.right), text=f"<> WIDE {deep} DEEP")    # .035 WIDE .015 DEEP
sheet.note(f"GROOVE {deep} DEEP", at=(30, 60))
```
A dimension goes in any note's, callout's or table cell's text (an f-string), written there as it measures, one line. `drawn=False` measures it without drawing it in its view; one that is drawn too states its size twice, which a drawing should avoid. One left out of the drawing leaves out the text that writes it, reported.

```python
other = sheet.view(part13, TOP, drawn=False)
long13 = other.distance(face(outline13.left), face(outline13.right), fraction="inline", drawn=False)
plan.distance(face(outline.left), face(outline.right), fraction="inline", text=f"<> FOR -11\n{long13} FOR -13")
```
A view that is measured, not drawn, nor the views made from it: its dimensions, each `drawn=False`, give another part's sizes, such as a drawing's other dash numbers, for text and table cells. It needs no `at=`.

The same way, a flat pattern is a view of the part's blank, modeled flat: its bend lines `plan.line(sketched(bend.start), sketched(bend.end), style="phantom")`, and its bend notes measured on the formed part: `plan.note(sketched(bend.start), f"IML BUP {formed.angle(face(web), face(flange), drawn=False)}")`, `f"BEND R {formed.radius(face(bend_face), text='<size>', drawn=False)}"` (`<size>` alone, or it writes R twice). Petal doesn't unfold a formed part: the blank is modeled to its developed size.

```python
plan.diameter(face(bore), text="<> TYP")
```
Words around the callout, which goes where `<>` stands, as the drawing's `callouts=` write it. The value itself is always measured from the model.

```python
plan.radius(rounds, tolerance=(0.0025, -0.0025), decimals=3, text="<lower> TO <upper> R")   # .000 TO .005 R
plan.diameter(face(bore), tolerance=0.0015, text="<lower>/<upper> DIA")        # 1.979/1.982 DIA
plan.radius(corners, decimals=2, text="<size> R TYP")                                       # .50 R TYP
plan.hole(holes, text="DR NO. 41 (<value>) THRU <n> HOLES")
```
Or the callout's parts by name, which the words then arrange alone, with no symbol or count but its kind's mark: `<size>` (the size with its tolerance as tolerance= and limits= write it), `<value>`, `<tolerance>` (the ± one), `<upper>` and `<lower>` (its limits), `<plus>` and `<minus>` (its deviations) and `<n>` (how many); a chamfer's `<angle>` and `<second>` setback; a hole's `<depth>`, `<entry>` (its counterbore's or countersink's diameter), `<entry_depth>` and `<entry_angle>`; equal spaces' `<pitch>`; and a size's `<number_drill>` or `<letter_drill>`, the drill it is (ASME B94.11M: `DR NO. <number_drill> (<value>) THRU` writes `DR NO. 29 (.1360) THRU`; a size no drill is is reported with the nearest). Every part is measured; this is how an old drawing's callouts are written word for word.

```python
plan.distance(face(a), face(b), fraction="inline", tolerance=1 / 64)   # 1/32 ±1/64
plan.diameter(face(hub), fraction="stacked")                           # 1, then 1 over a bar over 2
```
Inches as fractions, to 1/128: `1 1/2`, `15/16`, written on the line or stacked over a bar. Each length must be one; one that is not is reported, never rounded to the nearest.

```python
plan.distance(face(wall), face(hole), along=X, arrows="outside", at=(2.98 * IN, -0.41 * IN, 0))
```
Arrows outside the extension lines, pointing in, or `"inside"`; inside where they fit unless given. With the value between the extension lines, the line stops at them.

```python
plan.distance(face(pin), face(hole), along=Y, arrows="outside", leader=True, at=[(41, 23, 5), (48, 24, 5)])
```
The value on a leader: the dimension line where the first point puts it (or where the rule does, given one point), drawn on past its end to the value's height and across to the value at the last point.

```python
plan.diameter(face(bore), at=(150, 240))
```
Where it goes: a sheet point, zone or border place, or a model point or reference as the view shows it. A dimension line runs through it; a leader bends there to its text.

```python
plan.note(face(bore), "SEE NOTE 2", at=[(60, 40, 20), (160, 260)])
```
A leader bends at each point of a list in turn.

```python
plan.distance(face(outline.bottom), face(outline.top), side="left")
```
Where a dimension line goes, or which way a leader leaves: "top", "bottom", "left" or "right".

```python
plan.diameter(face(bore), side=150)
```
A leader leaving at that angle, degrees counterclockwise from the sheet's right.

```python
plan.distance(face(outline.left), face(outline.right), offset=25)
```
How far (sheet mm) a dimension line stands from the view, or how long a leader is.

```python
plan.distance(face(holes[0]), face(holes[1]), arc="near")
```
Where a distance meets a circle or cylinder: "center", "near" or "far", or one per reference.

```python
plan.diameter(face(bore), height=5)
```
The text's height in sheet mm.

Diameters, radii and holes take no `arc=`; angles and chamfers no `arc=` or `fit=`; notes, datums and finishes only `at=`, `side=`, `offset=` and `height=`. Without `at=`, each is placed by rule.

## Notes, tables and images

```python
plan.note(face(bore), "LAP FINISH")
```
A note with a leader to a reference, for what the model doesn't hold; sizes go in dimensions and callouts, which measure them. `underline=True` underlines each of its lines. Any text can hold the symbols ↧ ⌴ ⌵ ⌒ ⌓ ⌖ Ⓜ Ⓛ ↺ ↻ √ (an old finish mark, `63√`) ℄ ◎ ⌯ and the GD&T characters ⏥ ⏤ ○ ⌭ ⊥ ∥ ∠ ↗ ⌰ □ ⌲ ⌳ Ⓟ Ⓤ Ⓕ Ⓣ ↔, drawn as lines; others the font lacks are reported.

```python
plan.note([face(holes[0]), face(holes[1])], "2", enclose="circle")
```
A list of references gets a leader to each, from where the first bends. `enclose=` draws `"box"`, `"oval"`, `"circle"` (a balloon) or `"triangle"` (a flag note) around the text. On a view of an assembly a note can point at a part, as a balloon does.

```python
front.balloon(jaw, at=(150, 200))
```
A find number on a view of an assembly: the number `items()` gives the item that holds what it points at, in a circle (`enclose="box"`, `"oval"` or `"triangle"` for another shape) on a leader. It points at a part (a copy, or the part for its copies), ending on a line of it the view sees (a hidden one only if it sees none), or at a face, edge or vertex of one. A list gets a leader to each, all of one item.

```python
rows = [[item.number, item.quantity, item.properties["number"], item.properties["title"]] for item in clamp.items()]
sheet.table([["ITEM", "QTY", "PART NUMBER", "DESCRIPTION"], *rows], header="bottom", title="PARTS LIST", at=(418, 70), anchor="bottom right")
```
A parts list is a table of the assembly's items: their numbers and quantities counted from the assembly, the rest from each part's properties, in whatever columns the drawing wants. `header="bottom"` stacks it up from its header, above a title block.

```python
front.finish(face(base.end), "Ra 1.6", removal=True)
```
A surface texture symbol on a surface seen edge on: material removal required (`True`), prohibited (`False`) or either (`None`). Below a surface facing down, or with `offset=`, it stands on a leader.

```python
sheet.note("SCALE CHECKED", at="B2", height=5, bold=True, rotate=90, align="middle")
```
Text on the sheet; newlines split it into lines.

```python
sheet.note("{number} {revision}", at=(300, 274), anchor="center", rotate=180, enclose="box", margin=True)
```
Its text can hold the title block's `{fields}` (`{{` and `}}` write braces; a field nothing gives is reported). `enclose=` draws a `"box"`, `"oval"`, `"circle"` or `"triangle"` around it, and `underline=True` a line under each of its lines. `margin=True` puts it in the margin between the sheet's edge and the border, as old drawings repeat their number there; one reaching inside the border or off the sheet, or onto a zone label, zone division or centering mark, is reported.

```python
sheet.note(["BREAK SHARP EDGES 0.2 MAX", "DEBURR"], at=(230, 50), anchor="bottom left")
```
A list is general notes, numbered under "NOTES:" (`title=` another, `False` for none).

```python
sheet.note(["UNLESS OTHERWISE SPECIFIED:", ["SURFACE ROUGHNESS 63", "BREAK EDGES"], None, "MARK PER ND1002043"],
           numbering="<n>- ", start=4, lettering="<A>. ", at=(230, 50), anchor="top left")
```
Each note numbered as `numbering` writes its `<n>` (`"<n>. "` unless given), from `start`; a list in the list is the note before's sub-notes, each as `lettering` writes its `<a>` (a, b, ...) or `<A>` (A, B, ...), `"<a>. "` unless given; `None` is a number with no note. This writes `4- UNLESS OTHERWISE SPECIFIED:`, `A. SURFACE ROUGHNESS 63`, `B. BREAK EDGES`, `5-`, `6- MARK PER ND1002043`.

```python
sheet.table([["REV", "DESCRIPTION", "DATE"], ["A", "RELEASED", "2026-11-22"]], title="REVISIONS", at="top right")
```
A table, its first row a bold header at the top unless `header="bottom"` or `False`; `height=`, `align=` and `rotate=`. Cells are text or numbers (newlines for more lines).

```python
sheet.table([["HOLE", "X", "Y"], *[[f"A{i}", plan.distance(face(outline.left), face(h), along=X), plan.distance(face(outline.bottom), face(h), along=Y)] for i, h in enumerate(holes, 1)]], at="top right")
```
A cell can be a dimension: it is written there as it measures, not drawn in its view. A hole table measures its holes.

```python
sheet.table([["NAME", "QTY"], ["BOLT", 12]], at=(300, 60), widths=[40, None], align=["start", "end"])
```
Column widths in mm (`None` fits the text), and alignment per column.

```python
sheet.table([[Span("QTY PER ASSY", columns=3), Span("PART NO.", rows=2), Span("CHANGE
LTR", rows=2, rotate=90)],
             ["-13", "-12", "-11"],
             ["1", "", "", "LDW280-18448-11", "A"]], header="bottom", header_rows=2, ruled=30, title="LIST OF MATERIAL", at=(20, 20), anchor="bottom left")
```
`repeats="arrow"` writes a run of three or more of the same text down a column at its ends only, with an arrow between them, and `repeats="ditto"` writes a run of two or more as ditto marks (") after its first.

A form as old drawings print them: `header="bottom"` puts the header rows (`header_rows=` of them, 1 unless given) under the rest, which count up from it; `ruled=30` draws 30 rows past the header, blank past those given (more given is an error). A `Span` cell runs over `columns=` columns and `rows=` rows, from where it stands across and away from the header, its text turned `rotate=` 90, 180 or 270 degrees; the next cells of a row go past it, and past any Span from a row above.

```python
sheet.image("logo.png", at="top left", size=(40, None))
```
A PNG or JPEG, its path from the model file's folder (or its bytes), `size` (width, height) mm, either `None` to keep its proportion.

```python
sheet.scale_bar(2, divisions=8, numbers=[0, 0.5, 1, 1.5, 2], at=(60, 60), anchor="bottom left")
```
A scale bar: its length in the drawing's units at `scale=` (the sheet's unless given), `divisions` segments filled and open in turn, `thickness=` mm (2 unless given), and `numbers` written under it where they fall (0 and its length unless given).

```python
sheet.line((20, 20), (60, 20), style="phantom")
```
A line on the sheet through points as `at=` takes them; `closed=True` closes it.

```python
sheet.circle((40, 40), 10, start=0, end=90)
```
A circle on the sheet, or an arc from `start` to `end` degrees.

Sheet methods return the sheet.

## GD&T

```python
a = front.datum(face(base.start))
```
A datum feature symbol on a face the view sees edge on; returns a `Datum`. Letters go A, B, C ... in the order made, unless `letter=` gives one.

```python
b = plan.diameter(face(bore)).datum()
```
A datum on what a dimension sizes, such as a bore's axis. `at=`, `side=`, `offset=` and `height=` place the symbol.

```python
plan.hole([face(h) for h in holes]).frame(position=0.1, diameter=True, mmc=True, datums=[a, b])
```
A feature control frame under a dimension; `.frame()` again for another. `diameter=True` gives a round zone, written as `callouts["zone"]` says (`Ø<>`), `mmc=` or `lmc=` a material condition, and `decimals=` the places its tolerance is written to (else those it needs). The drawing's `callouts=` lay it out, or the frame's own `text=`: `.frame(concentricity=0.005, datums=[c], text="<symbol>|<datums>|<tolerance> TIR")`.

```python
datums=[a, (b, c)]
```
The datums in order; a tuple is a common datum, "B-C".

```python
datums=[a, b.mmb(), c.lmb()]
```
A datum at its maximum or least material boundary: "BⓂ", "CⓁ".

```python
plan.hole([face(h) for h in holes]).frame(position=0.5, diameter=True, datums=[a, b, c]).frame(position=0.1, diameter=True, datums=[a], composite=True)
```
A composite frame: `composite=True` joins a frame to the one above, sharing its symbol.

```python
front.note(face(base.end)).frame(flatness=0.05)
```
A frame on a leader of its own: a note's frames go under its text, if it has any.

```python
front.weld(edge(flange_top, web), "fillet", on="both", size=6, all_around=True, tail="GTAW")
front.weld(face(web_top), "v", on="other", size=3, length="50-100", field=True)
```
A weld symbol (AWS A2.4) on a leader to the joint, its arrow touching it: the edge where two members meet, or a face (at its point nearest `at=`). Its kind, `"fillet"`, `"square"`, `"v"`, `"bevel"`, `"u"`, `"j"`, `"spot"`, `"plug"` or `"seam"`, `on` the `"arrow"` side (under the reference line), the `"other"` side (over it) or `"both"`; its `size` before the symbol and `length` (or length-pitch) after it, a number written as the drawing writes lengths or text as given; `all_around=True` a circle where the leader meets the line, `field=True` a field-weld flag there, and a `tail` with its process or specification. `at=`, `side=` (which way the leader leaves), `offset=` and `height=` place it.

```python
plan.datum(face(outline.bottom)).frame(perpendicularity=0.05, datums=[a])
```
A datum feature with its own frame; returns the datum.

```python
f"DATUM {front.datum(face(outline.left), letter='C')}"
```
A datum writes its letter in text only where `letter=` gave it.

Characteristics: `position`, `flatness`, `straightness`, `circularity`, `cylindricity`, `perpendicularity`,
`parallelism`, `angularity`, `profile_line`, `profile_surface`, `runout`, `total_runout`, and the older `concentricity` and `symmetry`. A datum or
frame goes on one dimension, not on a baseline, chain or ordinates.

```python
plan.coordinate(vertex(outline.left, outline.bottom, base.end), text="X<x> REF\n<y_sign>Y<y> REF\n<z_sign>Z<z> REF")
front.coordinate(face(base.start), text="<z_sign>Z<z> REF")
```
Where a reference or point stands in the model, from `origin=` (the model's own unless given), on a leader: `<x>`, `<y>` and `<z>` written as the drawing writes lengths, and `<x_sign>`, `<y_sign>`, `<z_sign>` each "+", "-", or nothing for zero, as station, waterline and buttline callouts write them: `X200.000 REF`, `+Y35.090 REF`, `-Z31.500 REF`, `Z.000 REF`.

## Special references

```python
plan.distance(sharp(outline.left, outline.bottom), face(bore), along=X)
```
Where two faces' surfaces meet, though a round or chamfer took the corner away.

```python
plan.diameter(circle_through(holes))
```
The circle through the centers of round features seen end on, such as a bolt circle, drawn as a centerline.

```python
front.distance(face(outline.left), sketched(slope.start), along=X)
```
A drawn segment or corner as sketched, not the face or edge it made: a sweep's path, a construction line, an arc's center. Views that dimension it draw it as a centerline.

## Output

```python
result.sheets["drawing"]
```
A drawing's sheets as drawn, one page each.

```
petal build plate.py -f pdf -f svg -f png -f dxf
```
A PDF with a page per sheet; SVG, PNG and DXF with a file per sheet (`drawing-1.svg`, `drawing-2.svg`, ...).

```
{"id": 4, "call": "drawing", "args": {"handle": "h1", "name": "drawing", "sheet": 2, "format": "svg"}}
```
One sheet from the [backend](backend.md).

A problem drawing a view or annotation (an overlap, a reference the view doesn't show) is reported with
its model line, and the rest still draws. A call that cannot work raises at once, saying how to fix it.
