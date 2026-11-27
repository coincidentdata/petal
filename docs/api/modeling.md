# Petal modeling API

`from petal import ...` everything below. Lengths are mm, angles degrees, Z up.

## Model files

```python
def model(width=100.0, holes=2):
    ...
    return plate
```
A model file is a `.pet` file of Python that defines `model()` (editors highlight it as Python with a file association, `"*.pet": "python"`). Its keyword defaults are its parameters; the app, `petal build -p width=120` and the backend change them, converting strings to each default's type.

```python
return {"plate": plate, "drawing": sheet}
```
Several outputs by name: parts, drawing sheets, or lists of sheets (one drawing of several sheets). A single value is named after the file.

A failed operation is reported with its model line, and the rest of the model still builds.

## Sketch planes

```python
base = sketch_on(XY)
```
A sketch on the XY plane: sketch (x, y) is world (x, y). On `XZ` it is world (x, z), on `YZ` world (y, z).

```python
sketch_on(XY.offset(8))
```
A plane moved along its normal.

```python
sketch_on(Plane(origin=(0, 0, 20), normal=(1, 0, 1)))
```
Any plane, through `origin` facing `normal`; `x_dir=` and `y_dir=` set its sketch axes.

```python
top = sketch_on(face(base.end).of(plate))
```
A sketch on a flat face of a part. Coordinates stay world coordinates: on a top face, (x, y) is world (x, y).

## Shapes

```python
outline = base.rectangle(corner=(0, 0), width=100, height=50)
```
A rectangle by its lower-left corner, or by `center=`. Its sides are `outline.left`, `.right`, `.top` and `.bottom`.

```python
hole = base.circle(center=(15, 25), radius=4)
```
A circle. A loop drawn inside another cuts a hole.

```python
base.ellipse(center=(35, 25), major=(8, 0), minor=4)
```
An ellipse: `major` runs from the center to one end of its long axis, and `minor` is how far it reaches across.

```python
base.regular_polygon(center=(55, 25), radius=6, sides=6)
```
`sides` corners on a circle of `radius`, the first at angle 0.

```python
sides = base.polygon([(70, 15), (85, 15), (85, 35)])
```
Straight sides through the points, closed back to the first; `sides[0]` runs from the first point to the second.

## Outlines

```python
side = sketch_on(XZ)
floor = side.line(start=(0, 0), end=(20, 0))
```
An outline's first segment takes `start=`; each one after starts where the last ended.

```python
side.line(by=(0, 5))
```
A line by an offset.

```python
side.arc(end=(10, 15), center=(10, 5))
```
An arc around `center`, counterclockwise unless `clockwise=True`; or `through=(x, y)`, a point it passes.

```python
side.tangent_arc(end=(0, 5))
```
An arc carrying on smoothly from the last segment, to `end=` or `by=`.

```python
side.line(length=5, angle=-90)
```
A line `length` long at `angle` degrees from sketch x.

```python
side.spline(through=[(28, 6), (26, 14)], end=(20, 20), start_tangent=(1, 0))
```
A smooth curve through each point to `end`, leaving along `start_tangent=` and arriving along `end_tangent=` (directions) when given, otherwise along its first and last chords.

```python
side.close()
```
Closes the outline with a line back to its start, returned, unless it is already there.

```python
outline.corners()
```
Each pair of sides meeting at a corner, as `[edge(a, b) for a, b in outline.corners()]` uses them.

```python
plate.offset(outline, distance=-2)
```
Draws a copy of a closed loop of lines and arcs (or one circle) drawn on this plane, every side moved `distance` out of the loop, in when negative; corners meet where the moved sides cross. Inside its loop, it is a hole.

```python
copy.project(edges(face(base.end)).of(plate))
```
Draws the loops a part's edges make, seen square onto this plane: lines, and arcs and circles that face it. Returns an `Outline` per loop.

Each call returns what it drew: a `Segment` (its corners are `.start` and `.end`), a `Rectangle`, or an `Outline` of segments.

## Solids

```python
plate = base.extrude(length=8)
```
Extrudes the sketch's loops along its plane's normal; a negative length goes the other way.

```python
base.extrude(length=8, draft=3)
```
Walls that lean in 3° along the extrusion, out when negative. `symmetric=True` goes half the length each way.

```python
post.extrude(to=face(wall).of(rod))
```
Toward a face, ending where it meets the face's surface, extended past the face's edges: up to a plane at a slant, or the near side of a cylinder. `face(post.end)` is that end.

```python
knob = side.revolve(axis=Z, through=(0, 0, 0))
```
Turns the sketch about the line along `axis` through `through`; `angle=` less than 360 for part of a turn.

```python
slot = sketch_on(face(base.end).of(plate))
slot.rectangle(corner=(63, -1), width=4, height=52)
plate = plate.cut(slot, depth=3)
```
Cuts a sketch into the face it was drawn on, `depth` deep against its normal, `through=True` through the whole part, or `to=face(...)` down to a face's surface (the part's own, or another's with `.of()`).

```python
pipe = ring.sweep(along=path)
```
Sweeps a profile from where it is drawn along a sketch drawn as one chain: an outline left open, or one closed loop.

```python
coil = wire.sweep(along=helix(start=(20, 0, 0), axis=Z, through=(0, 0, 0), pitch=5, height=30))
```
Along a helix from `start` around the line along `axis` through `through`, rising `pitch` per turn and `height` in all. It is right-handed unless `left=True`, and `taper=` degrees widens it like a cone.

```python
rail = dot.sweep(along=crossing(plan, elevation))
```
Along the curve where two sketches meet, each drawn as one chain and extruded square to its plane: a path drawn in plan and in elevation.

```python
ring.sweep(along=path, frame="least")
```
How the profile turns along the path: with it (`"follow"`, the default; on a helix, as a thread does), as little as it can (`"least"`), or not at all (`"fixed"`).

```python
duct = loft(low, high)
```
A solid through two or more sketches in order, each one closed loop. `ruled=True` runs straight between each and the next, and `along=path` follows a centerline.

```python
housing = imported("housing.step")
```
A part read from a STEP or STL file, by a path relative to the model file: its solids, in one body. A STEP file carries its units; an STL carries none, so it takes `units="mm"` or `units="in"`, and its triangles are sewn into solids, those lying in one plane merged into one face. Nothing here drew its faces, so name them by points on them (see References).

## Combining and changing

```python
part = plate + knob
```
A union. `-` cuts, `&` keeps what both share, a list works on the right (`plate - [a, b]`), and `union(a, b, c)` joins several.

```python
knob.translate(50, 25, 8)
```
Moves a part by (x, y, z).

```python
knob.rotate(angle=90, axis=X, through=(0, 0, 0))
```
Turns a part about the line along `axis` through `through`.

```python
plate.mirror(plane=YZ)
```
Mirrors a part in a plane.

```python
plate.fillet([edge(a, b) for a, b in outline.corners()], radius=4)
```
Rounds edges: one reference or a list. If any matches nothing, the fillet is skipped and reported.

```python
plate.chamfer(edges(hole), distance=0.5)
shaft.chamfer(edge(rod, cap.end), distance=1, angle=30, on=face(cap.end))
```
Bevels edges, `distance` back along both faces. With `on=` (a face of each edge), `distance` runs along that face and the bevel reaches `other=` along the other face, or leans `angle=` degrees from `on`.

```python
box.shell(thickness=2, open=face(base.end))
```
Hollows a part to walls `thickness` thick inside its faces, the faces `open=` (one or a list) left open. `face(face(side))` is the inside of the wall `side`.

```python
block.split(by=XY.offset(4))
block.split(by=face(rim).of(rod))
```
Cuts a part in pieces along a plane, or along a face's surface extended past its edges, keeping them together in one body; `.piece(reference)` takes one.

```python
housing.remove(face_at((40, 10, 5)))
```
Deletes faces (one or a list), closing the part again by extending the faces around them, as deleting a hole, a round or a boss does: to change an imported part.

```python
housing.offset(face(base.end), distance=2)
```
Moves faces (one or a list) `distance` out of the material along their normals, in when negative; the faces around them stretch or trim to meet them. A flat face slides; a hole's wall narrows (out of the material is into the hole) or widens.

```python
plate.piece(outline.right)
```
The separate solid holding a reference, such as one side of a part a cut divided.

```python
plate.measure()
```
Its `volume` (mm³), `area` (mm²), `center` (of volume) and `bbox`.

```python
plate.measure(density=7.85)
clamp.measure(density={base: 7.85, jaw: 7.85, screw: 7.9, pin: 7.8})
```
With a density in g/cm³, also its `mass` in grams, and `center` is its center of mass. An assembly takes one density for every part, or a dict giving each part's (by the part or any copy of it); a part the dict leaves out is an error.

```python
plate.distance(face(base.end), face(base.start))
plate.distance(face(outline.left), [face(hole), (60, 25, 10)])
```
The least distance in mm between two of its faces, edges or vertices, or points `(x, y, z)`; a list is the nearest of several. 0 where they touch.

```python
plate.angle(face(base.end), face(outline.left))
```
The angle in degrees between two flat faces' outward normals (0 to 180); or, where a straight edge or an axis (of a cylinder, cone or circle) is one side, between them as lines and planes (0 to 90).

```python
plate.center(edge(face(hole), face(base.end)))
```
The point a reference stands for, as a frame's origin: a vertex, a circle's or sphere's center, a straight edge's middle, a flat face's centroid. It goes into `distance()` as a point: the distance between two hole centers is `plate.distance(plate.center(a), plate.center(b))`. On an assembly, references `.of()` a copy measure that copy where it is.

```python
plate.export("plate.step")
```
Writes `.step`, or `.stl`.

## Assemblies

```python
screw = cap.properties(number="ISO 4762 M6 X 30", title="SOCKET HEAD CAP SCREW", material="CLASS 12.9")
```
The part with properties, any keywords of text or numbers, added to those it has: what a parts list writes about it. Its moved and mated copies keep them; a mirror image, or anything else made from it, is another part, without them.

```python
screw = screw.frames(seat=face(head.start), tip=frame((0, 0, -30), z=(0, 0, -1)))
```
The part with named frames to mate it by, added to those it has: each a reference or `frame(...)` (below), in the part's own coordinates. Its moved and mated copies keep them, each where the copy puts it, so a part file can say how its part is mated without the assembly reaching into its sketches.

```python
cap.mate("seat", to=jaw.frame("screw_1"))
```
Mates one of the part's named frames, or a face or edge it named with `names`, to another part's: `jaw.frame("screw_1")` is that frame where this copy of the jaw is.

```python
cap = cap.mate(face(head.start), to=edge(face(cbore), face(top.end)).of(jaw))
```
The part placed by a mate: a frame on it laid onto a frame on the assembly, given by a reference `.of()` the part it goes on (which may itself be mated: it follows it). A frame is an origin with z and x axes, from a reference where the build puts it: a flat face gives its centroid and outward normal; a circle's edge its center and the outward normal of the flat face it bounds. A vertex (its point) or a straight edge (its middle) has no direction of its own, so it takes `frame(at, z=)`. The frames meet face to face: one origin, z axes opposed, x along x. x is X laid into the frame's plane, or Y where z runs along X, unless `frame(x=)` says.

```python
pin.mate(face(rod.start), to=edge(face(hole), face(plan.start)).of(base), flip=True)
```
`flip=True` aligns the z axes instead: a pin's end flush with the plate's underside.

```python
lid.mate(edge(knuckle, lid_plan.start), to=edge(pin, plan.end).of(base), kind="revolute", angle=30)
```
Then the part turns `angle` degrees about the assembly frame's z (right-handed), moves `offset` mm along it (a gap between the faces), and `shift=(x, y)` along its x and y. `kind` says which of those are free to move: `"fastened"` (none, unless given), `"revolute"` (angle), `"slider"` (offset), `"cylindrical"` (angle and offset), `"planar"` (shift and angle); `part.params[0].free` lists them. A mated part is the same part, with its properties.

```python
jaw.mate(frame(vertex(face(block.left), face(block.bottom), face(side.start)), z=face(side.start)),
         to=frame(corner, z=face(plan.end).of(base)), shift=(50, 0))
```
`frame(at, z=, x=)` takes the origin and each axis from its own reference, or as `(x, y, z)`: points and directions in the part's coordinates for its own frame, in the assembly's for the frame it goes to. A frame takes one item: a reference naming several is an error, as is an origin or direction its kind doesn't give (a cylinder's face has no one point; use the circle's edge at its end).

```python
clamp = assembly(base, jaw, *screws, pin)
```
Parts and assemblies kept apart in one body, each where it was mated or moved to (`translate`, `rotate`); they may touch or overlap, as fitted parts do. An assembly is a part like any other: it is viewed, measured, exported and referenced the same way (`face(hole).of(jaw)`, `face(side).of(screws[1])` for one copy), moved as a whole, and listed in another assembly. A cut or intersection of it cuts each part on its own.

```python
clamp.items()
```
Its parts list: each part or assembly once, as an `Item` with `number` (1, 2, ... in the order the assembly first lists it), `part` (unmoved), `placed` (each copy), `quantity` and `properties`. Copies of one part are one item; one part given differing properties is an error.

```python
screws[1].pose()
```
Where a copy puts its part: a 4 x 4 matrix (rows, mm) from the part's own coordinates to the copy's, its moves and mates composed; the identity for the part itself.

```python
clamp.parts()
```
Every part the assembly holds, at every depth, as a `Placed` with `part` (unmoved), `properties`, `items` (the find numbers of the items holding it, from the top: `(2, 1)` is item 1 of sub-assembly item 2) and `pose` in the assembly's coordinates.

```python
screws[0].mated
```
The mate that placed a copy, when a mate is the last thing done to it (else `None`): its `kind`, `free`, `angle`, `offset`, `shift` and `flip`, and its frames, `own.name` and `to.name`, with `to.on` the copy it is mated to.

```python
clamp.contacts()
```
Where the assembly's parts, as `parts()` places them, touch or overlap: each pair once as a `Contact` with `a` and `b` (each a `Placed`) and `overlap`, the volume they share in mm³ (0 where they only touch). Parts within 0.01% of the assembly's size of each other touch. A press fit, or a screw's shank modeled in its tap drill, overlaps.

```python
clamp.export("clamp.step")
```
An assembly's STEP is an assembly: each part (and sub-assembly) once, named by its `number` property, else its `title`, and each copy placed, so CAD programs open it with its structure.

```python
from cap_screw import screw
```
A model imports the model files (`.pet`) and Python files in its folder as Python modules, read from their source as they are each build; saving one rebuilds the models that import it. A part file names the frames it is mated by: `from cap_screw import model as cap_screw`, then `cap_screw(length=30).mate("seat", ...)`.

## References

A reference names faces, edges or vertices by what made them. It is looked up on the part the operation using it works on, through every operation since.

```python
face(outline.left)
```
The face a drawn segment swept. Anywhere a face is expected, the segment alone works too: `edge(outline.left, outline.bottom)`.

```python
face(base.end)
```
A sketch's end cap; `base.start` is the one on the sketch plane. For a cut, `face(slot.end)` is the floor.

```python
face(edge(outline.left, outline.bottom))
```
The round or bevel a fillet or chamfer put on an edge; `face(vertex(...))` is the patch it put on a corner, and `face(face(side))` the inside a shell made under a face.

```python
edge(outline.left, outline.bottom)
```
Where two faces meet.

```python
edge(floor.end)
```
The edge a sketch corner swept. It tells apart two edges between the same faces.

```python
vertex(outline.left, outline.bottom, base.end)
```
Where faces or edges meet.

```python
edges(base.end)
```
Every edge around a face.

```python
vertices(base.end)
```
Every vertex of a face or edge.

```python
edge(outline.bottom, base.end).adjacent(outline.left)
```
Only the pieces next to another item, such as the piece of a split edge that meets the left side.

```python
face(base.end).toward(outline.right)
```
The piece nearest another item, for pieces nothing else tells apart. The anchor can be something drawn, measured where its sweep made it, or as a last resort a point (x, y, z).

```python
face(base.end).of(plate)
```
What comes before `.of`, taken on that part and followed through later operations. Sketching on a face needs it, and so does meaning one copy of something.

```python
face_at((20, 10, 30))
```
The face a point lies on, to within 0.01 mm; `edge_at` and `vertex_at` name an edge or vertex the same way. For what nothing here drew, such as an imported part's faces, or the point a pick found.

```python
housing = housing.names(bore=face_at((0, 0, 12)), rim=edge_at((20, 0, 30)))
```
The part with named faces, edges and vertices, each a reference in its own coordinates, added to any it has. Its moved and mated copies keep them, and so does what is cut, filleted or joined from it, each name followed through those operations. `housing.named("bore")` is one where that body has it: to mate to, sketch on or measure.

## Running

```python
result = build("plate.pet", {"width": 120})
```
Runs `model()` with those parameters and builds only what changed.

```python
result.errors
```
Each failed operation once, with its model line.

```python
result.bodies["plate"], result.drawings["drawing"], result.sheets["drawing"]
```
The parts; each drawing's sheets as written; and as drawn, one page per sheet.

```python
print(result.report())
```
Each operation's status (built, disk, memory, failed or skipped) and time, and each part's size and volume.

```python
result.export("out", formats=("step", "stl", "pdf"))
```
Each part as STEP or STL, and each drawing as a PDF (a page per sheet) or as SVG, PNG or DXF (a file per sheet).

```python
build("plate.pet", session=Session(cache=None))
```
A session caches each operation's shape by a hash of its inputs, in memory and in `~/.cache/petal` (`PETAL_CACHE`); `cache=None` keeps it in memory only.

```python
with result.session:
    volume = result.bodies["plate"].measure().volume
```
Measuring or exporting a part outside `model()` needs the session that built it.

## Command line

```
petal build plate.pet -p width=120 -f step -f pdf -o out
```
Builds once and exports: STEP, STL and PDF unless `-f` says.

```
petal watch plate.pet
```
Rebuilds and exports on every save.

```
petal render plate.pet --view iso --size 1200x900 -o plate.png
```
Renders a PNG.

```
petal backend .
```
Runs the [backend](backend.md) for the VS Code extension, which starts it: calls on stdin, replies and events on stdout. `--no-cache` keeps shapes in memory only, for any command.
