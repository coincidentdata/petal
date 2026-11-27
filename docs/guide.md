# Modeling guide

How to write Petal models well. The [modeling](api/modeling.md) and [drawing](api/drawing.md) references list every option.

## Model files

A model is a .pet file of Python defining `model(**params)` that returns a Body, or a dict of name -> Body for several parts, which may also hold drawings. Its keyword defaults are the model's parameters. Units are millimeters and degrees; Z is up.

Model like traditional CAD: sketch on a plane or on a face of a part, draw at explicit positions, then extrude, cut or revolve. Nothing defaults to the origin, so place parts where they belong. Drawing calls return what they drew; keep the pieces you will refer to in variables.

```python
from petal import XY, edge, edges, face, sketch_on

def model(width=80.0, depth=50.0, thickness=6.0, holes=3, hole_d=5.0):
    base = sketch_on(XY)
    outline = base.rectangle(corner=(0, 0), width=width, height=depth)
    pitch = (width - 16) / (holes - 1)
    for i in range(holes):
        for y in (8, depth - 8):
            base.circle(center=(8 + i * pitch, y), radius=hole_d / 2)
    plate = base.extrude(length=thickness)
    plate = plate.fillet([edge(a, b) for a, b in outline.corners()], radius=6)

    top = sketch_on(face(base.end).of(plate))
    top.circle(center=(width / 2, depth / 2), radius=12)
    part = plate + top.extrude(length=14)
    return part.chamfer(edges(face(top.end)), distance=1)
```

## Sketching (from petal import XY, XZ, YZ, Plane, sketch_on)

- sketch_on(plane_or_face): XY, XZ (its y axis is world Z), YZ, plane.offset(d), Plane(origin, normal), or a planar face of a part: face(sketch.end).of(part), face(segment).of(part). On a face, sketch coordinates stay world coordinates (on a top face, (x, y) is world x, y).
- Shapes, each returning its segments: s.circle(center=(x, y), radius=r) -> segment; s.rectangle(corner=(x, y) or center=(x, y), width=, height=) -> .bottom/.right/.top/.left; s.polygon([(x, y), ...]) -> sides in order, side i from point i to i+1; s.regular_polygon(center=, radius=, sides=).
- Outlines, one segment per call: the first takes start=(x, y), the rest continue from the last end. s.line(end=(x, y)) / s.line(by=(dx, dy)) / s.line(length=, angle=); s.arc(center=(x, y), end=(x, y), clockwise=False) / s.arc(through=(x, y), end=(x, y)); s.tangent_arc(end=) / (by=); s.close() adds the closing line (returned) if needed. Draw several outlines by closing one and starting the next.
- Loops in one sketch nest: a loop inside another cuts a hole, so holes are usually circles in the same sketch.
- s.extrude(length=) -> Body (a negative length goes the other way); s.revolve(axis=Z, through=(x, y, z), angle=360) -> Body. On XZ draw a half-section with x = radius, y = height.
- s.extrude(length=, draft=degrees) leans the walls in along the extrusion (out when negative). s.sweep(along=path) -> Body, where path is a sketch drawn as one chain and left open (no close()), or helix(start=(x, y, z), axis=Z, through=(x, y, z), pitch=, height=, left=False, taper=0); frame="follow" (default) | "least" | "fixed" sets how the profile turns. For a thread, draw the tooth profile in a plane through the axis where the helix starts and cut the sweep from the shaft. loft(s1, s2, ..., ruled=False, along=centerline_sketch) -> Body joins one-loop sketches in order; sketch.ellipse(center=, major=(dx, dy), minor=) draws an ellipse.

## Parts

- part.cut(sketch, depth=d) cuts the sketch into the face it was drawn on (against the sketch normal); part.cut(sketch, through=True) cuts through everything.
- a + b, a - b, a & b; a - [t1, t2, ...]; union(a, b, c)
- .translate(x, y, z), .rotate(angle=, axis=, through=), .mirror(plane=)
- .fillet(edge_or_list, radius=), .chamfer(edge_or_list, distance=)
- .measure() returns volume, area, center and bbox

## Referring to faces and edges

Faces are named by what made them; edges and vertices by what meets there (from petal import face, edge, edges, vertex, vertices):
- face(segment): the face a drawn line, arc or circle swept
- face(sketch.start), face(sketch.end): an extrusion's caps; for a cut, end is the pocket floor
- face(edge(a, b)): the round or bevel a fillet or chamfer put on that edge; face(vertex(a, b, c)): the patch it put on that corner
- edge(a, b): where two faces meet; edge(segment.end): the edge a sketch corner swept (a line and an arc meet twice, so use the corner)
- vertex(a, b, c): where faces or edges meet; edges(f): every edge around a face; vertices(x): every vertex of a face or edge
- A drawn segment or a sketch's start/end stands for its face, and a corner (segment.start/.end) for its edge: edge(outline.bottom, base.end)
- outline.corners() pairs the sides meeting at each corner: [edge(a, b) for a, b in outline.corners()]
- Name faces once, then combine them: top = face(base.end); front = face(outline.bottom); part.fillet(edge(front, top), radius=1)

## Telling pieces apart

A reference covers every piece when a cut or a union splits a face or edge, and every copy on a union of copies. When you mean only some of them, narrow it by what the code already names, in this order:
1. The drawn segment's own ends: a split face or edge keeps a piece at each end of the line or arc that made it. edge(block.bottom, base.end).adjacent(block.bottom.start) is the piece at the start of block.bottom.
2. Whatever split it: ref.adjacent(x) keeps the pieces next to x (faces sharing an edge with a face x, otherwise sharing a vertex), so the walls of the cut name the pieces beside them: edge(front, top).adjacent(slot.left).
3. A chain, when the neighbour is itself a piece: ref.adjacent(face(hole).adjacent(rib.left)).
4. Copies, and a sketch swept by more than one operation: ref.of(that copy or that operation's result).
5. Pieces that touch exactly the same named things, such as where a hole drilled across a shaft enters and leaves it: ref.toward(x) keeps the piece nearest x, a reference or something drawn (a segment, a corner, a sketch's start or end), measured where its sweep made it even where a cut took that away: edge(hole, shaft).toward(drill.start) is where the drill went in; edge(rim, slot.right).toward(slot.bottom) works though the slot's bottom lay outside the part. It is an error when two pieces are equally near.
6. Only if the model is symmetric with respect to everything it names (two overlapping copies of a disk): ref.toward((x, y, z)), a point next to the piece you mean.
Never pick pieces by size or order.

A reference is looked up on the part the operation using it works on, through the kernel's history, so it follows moves, booleans and fillets; on a union of copies, face(segment) is that face on every copy. ref.of(part) takes what is written before it on one part instead (steps written after it run on the part the reference is used with, so face(side).of(copy).toward(drill.end) narrows that copy's side where it is used): sketch_on needs that (sketch_on(face(base.end).of(plate))), a sketch swept by two operations needs it to say which (face(post.end).of(up)), face(tip).of(arms[2]) is one copy's face (a part used next to moved copies of itself means the part, not the copies), and a piece found with .adjacent() keeps working after later operations change its neighbours. Never name a variable face, edge, edges, vertex or vertices. There are no pattern, shell, hole or solid-primitive features: use loops, functions and sketches.

## Drawings (from petal import drawing, Hatch, Cell, ASME_TITLE_BLOCK, ISO_TITLE_BLOCK, FRONT, BACK, TOP, BOTTOM, LEFT, RIGHT, ISO, Orientation, sharp, circle_through, sketched)

A drawing is built in model() next to the parts it shows and returned with them: `return {"bracket": part, "drawing": sheet}`, or a list of sheets for a drawing of several, numbered in order (`"drawing": [first, second]`). Views take references the same way operations do.
- sheet = drawing(size="A3", title=, number=, revision=, material=, finish=, drawn_by=, date=, company=); also size "A4".."A0", "ANSI A".."ANSI E" or (width, height) in mm, portrait=True, scale="1:2" (1:1 unless given), projection="first"|"third" (third unless given), units="in" (dimensions in inches; tolerances and thread depths given in them) and dual="mm" with dual_decimals=2 and dual_rounding="half up" (the bracket's places and rounding, both required), decimals= and rounding= (below), leading_zero=False (.25 for 0.25, as inch drawings write it), signed_zero=True (+.000 for a zero deviation), sizes={"text": 3.5}, hatch=Hatch(...) or False, lines={"visible": 0.7, "hidden": (0.35, (4, 2))}.
- There is no standard switch: each convention is its own setting, ASME's unless given. aligned_text=True writes dimension text along its dimension line, above it (ISO 129-1). callouts= changes what callouts write, each a template with <> standing for what it wraps: count "<n>X <>", diameter "Ø<>", radius "R<>", spherical diameter "SØ<>", spherical radius "SR<>", arc length "⌒<>", basic "box", reference "(<>)", inspection "oval", limits "<upper|lower>", through "<> THRU", depth "<> ↧<depth>", counterbore "⌴Ø<entry> ↧<entry_depth>", countersink "⌵Ø<entry> X <entry_angle>", chamfer "<size> X <angle>", zone "Ø<>", frame "<symbol>|<tolerance>|<datums>" (| between cells), datum "<>". captions= changes what views write under them: section "SECTION <letter>-<letter>", detail "DETAIL <letter>", auxiliary "VIEW <letter>", scale "\nSCALE <scale>" (after a view at its own scale), rotated "\nROTATED <angle> <direction>". title_block=ISO_TITLE_BLOCK, zone_start="top left" (zone A1's corner; "bottom right" unless given), datum_triangle=False, separate_letters=True (datums and views lettered apart), finish_symbol="check" (the old check mark, its text in its V) and sizes={"cutting_end": 6} (a cutting line's thick chain ends) are the rest. An ISO drawing: drawing(projection="first", aligned_text=True, title_block=ISO_TITLE_BLOCK, zone_start="top left", callouts={"count": "<n>× <>", "chamfer": "<size> × <angle>", "through": "<>"}, captions={"section": "<letter>-<letter>", "detail": "<letter>", "auxiliary": "<letter>", "scale": " (<scale>)"}, lines={"cutting": (0.18, (8, 1.5, 1.5, 1.5))}, sizes={"cutting_end": 6}).
- Sheets of one drawing agree on number, units and projection: share settings in Python, common = dict(title=..., number=...), then drawing(size="A3", **common). A view made from one on another sheet takes sheet=other and at=; both say where the other is, as captions={"elsewhere": "SHEET <sheet> ZONE <zone>"} writes it (zones need zones=).
- Give every view, detail, table, note and image its at=, and choose a scale that fits. What runs past the border or into another item is reported in the build's errors and drawn where it was put. at= on the sheet is (x, y) in mm from the bottom left; a border zone such as "C6" (its letter and number counted from the zone_start corner: up from the bottom and leftward from the right unless given); or a place on the border: "top left", "top", "top right", "left", "center", "right", "bottom left", "bottom", "bottom right". anchor= is what of the item goes at at=: one of those places on its box (a view's is the box of its lines), the border place's own name when at= is one, else the center; for a view also a point (x, y, z) or reference of its part (anchor=(0, 0, 0) puts the part's origin at at=).
- The title block is data: title_block= takes a list of Cell(box=(x0, y0, x1, y1), caption=, text=, height=, bold=, align="start"|"middle"|"end", image="logo.png"), mm from the block's bottom left, or False for none. Text holds {fields}: {title} {number} {revision} {material} {finish} {drawn_by} {date} {company}, {scale} {size} {sheet} ("2 OF 3") {units} {projection} {linear_tolerance} {angular_tolerance} {gdt_standard} {projection_symbol}, and any other given to drawing() as its own keyword: drawing(title="PLATE", checked_by="RK"). Change a template by copying its list and replacing cells. A field no cell shows, or a {field} nothing gives, is reported. zones=(8, 6) labels the border's zones; none unless given.
- Sheet methods return the sheet: sheet.note(["BREAK SHARP EDGES", "..."], at=) numbered general notes under "NOTES:" (title= another, False for none); sheet.note(text, at=, height=, bold=, rotate=, align=) one note; sheet.table(rows, at=, title=, header=True, height=) a table, the first row a bold header, cells text, numbers or dimensions (a hole table's X, Y and size cells are view.distance(...) and view.diameter(...), written as they measure and not drawn in the view); sheet.line(*points, style=, closed=) and sheet.circle(center, radius, start=, end=, style=) on the sheet; sheet.image("logo.png", at=, size=(40, None)). note() and table() also take height=, bold= (note), rotate= and align=.
- front = sheet.view(part, FRONT, at=(120, 150)): FRONT looks along +Y with Z up, TOP looks down with +Y up, RIGHT looks along -X, ISO from the front right above, or Orientation(look=(x, y, z), up=(x, y, z)).
- Every view takes the same options: scale=, hidden=True (hidden lines dashed; none unless given) or hidden=[face(pocket)] (only those), tangent=False or 1.5 (mm left off each end), centers=False or centers=[face(bore)] (only those), hatch=Hatch((45, 2.5), (135, 2.5)) or False, shaded=True, rotate=90 (only a view placed with at=), label= (the whole caption under it, with <letter> and <scale> if wanted; False for none), letter= (a section's, detail's or auxiliary view's; False for none). A view made from another, a section too, takes that one's scale, hidden, tangent, centers, hatch and shaded unless it gives its own.
- front.projected("top"), "bottom", "left" or "right": the part seen from that side of its parent (any view, sections included), projected from it and lined up with it, gap= sheet mm clear of its lines (20 unless given); at= (and anchor=) places it apart instead. Third-angle projection puts front.projected("top") above the front view and front.projected("right") to its right; first-angle the other way round. front.projected(30) (degrees from the parent's right) or front.projected(face(slope)) is an auxiliary view: looking square onto a flat face the parent sees edge on, so it shows true size.
- front.section(through=face(bore), along=Z): SECTION A-A, cut by the plane the view sees edge on through the reference's axis or center (or a point (x, y, z)), running along a direction across or up the view; seen from side="top"|"bottom"|"left"|"right" of the view and placed where a projected view seen from there goes (below a cut across the view or right of one up it unless given), lined up with its parent (gap=, or at= apart). The parent gets the cutting-plane line, arrows and letter; the cut faces are hatched.
  - through=[a, b, c]: an offset section, its plane stepping through each (jogging halfway between them).
  - through=face(hub), toward=[face(bolt_a), face(bolt_b)]: an aligned section; the cut runs from the hub toward each, and the second leg is turned into the first's plane (the first leg runs across or up the view), so bolt holes at any angle show at their true radius.
  - depth=10: keep only what lies within 10 mm behind the cut.
  - end.section(through=face(bore), toward=[(0, 0, -1), (0, -1, 0)], half="visible"): a half section; square legs from the center take away only the quarter between them, seen from the second leg's side, so one half is cut and the other drawn whole, divided by a "visible" or "center" line. The parent's cutting-plane line turns at the center, an arrow at each end pointing away from the quarter taken.
- view.break_out(around=ref or point, radius=12 or size=(w, h), to=ref or point): cut the view itself open from the front down to the plane through `to` (through `around` unless given). half=X instead of radius/size opens everything on that side of `around`'s axis, front.break_out(around=face(bore), half=X); its edge is drawn as the axis. For a half section with its cutting-plane line on another view, use section(half=).
- view.detail(around=ref or (x, y, z), radius=4 or size=(w, h), scale="2:1", at=(320, 120)): DETAIL B, what lies within the circle or box at its scale (required). A ring-shaped face, such as a chamfer around a boss, is centered on its axis, so give a point on the part of it to show.
- view.broken(along=X, start=40, end=260, gap=8, shape="zigzag"|"straight"|"curve"): leave out a stretch of a long part; view.crop(around=ref, radius=r or size=(w, h)): keep only what lies near a reference; view.line(face(a), face(b), style="center") and view.circle(center, radius, style="phantom") draw in the view in model coordinates. They return the view.
- Dimensions go on a view. Each measures the model through what that view shows of its references:
  - a flat face seen edge on is a line;
  - a cylinder is its axis seen from the side, or a circle seen end on (distances go to the axis or center);
  - a cone is its axis seen from the side, a sphere a circle, and a torus (a fillet around a shaft) its tube's arc seen from the side;
  - an edge is its curve, and a vertex a point.
  Without at=, Petal places dimensions outside the view, the shortest nearest, and leaders in free space, clear of those placed with at=.
  - view.distance(a, b): between two references. along=X (or Y, Z, any direction across or up the view) measures one way; otherwise square to a line among them, or across or up between two points. Two points at a slant to each other need along= a direction, or aligned=True for the distance straight between them. view.distance(ref) alone is the length of a straight edge, a flat face seen edge on, or an arc (its arc length).
  - view.distance(a, [b, c, d]) is a baseline (each from a); view.distance([a, b, c, d]) a chain (each from the one before). With ordinate=True a baseline is written as ordinate dimensions: view.distance(face(left), [face(h) for h in holes], ordinate=True); give along= when the origin is a point.
  - sharp(a, b) is where two faces would meet where a round or chamfer took the corner away; use it like a vertex in distance(). sketched(segment) is a drawn line, arc or corner as sketched, such as a sweep's path.
  - arc="near" or "far" (or one per reference) measures to a circle's near or far side instead of its center.
  - view.diameter(face(hole)), or a list of same-size references for "6X Ø5": a leader where the circle is seen end on, a distance across it where it is seen from the side. A sphere is "SØ10". view.radius(face(edge(a, b))) dimensions a round seen end on: "R6", or a torus seen from the side; a sphere is "SR5".
  - view.diameter(circle_through([face(h) for h in bolts])): a bolt circle, drawn as a centerline circle through their centers.
  - view.angle(face(slope), face(base.start)): the angle between two lines. view.angle(face(cone)) is a cone's taper (the included angle); view.angle(face(cone), face(shoulder)) the angle between its nearer side and the line. view.angle(face(bolt_a), face(bolt_b), around=face(hub)): the angle between two centers about a third, as around a bolt circle.
  - view.hole(face(hole)), or a list of alike holes: a callout read from the model, pointing at a hole seen end on. It writes "6X Ø5 THRU" (callouts={"through": "<>"} leaves THRU out), or "Ø6 ↧10" for a blind hole (depth from where it is entered), with a counterbore or countersink line under it. Give the hole's own face; a counterbore's wide face also works. Prefer it to diameter() for holes. A tapped hole adds thread="M6x1 - 6H", thread_depth=10 (in the drawing's units; the thread line first, then the tap drill's).
  - view.diameter(face(shaft), thread="M10x1.5 - 6g") is an external thread, written instead of the size. Threads given in hole() or diameter() are drawn in every view of the part: a thin line at the minor (shaft) or major (hole) diameter, three quarters of a circle seen end on.
  - view.chamfer(face(edge(a, b))): "1 X 45°", its setback and angle read from the model, with a leader to the chamfer where it is seen edge on; where its faces don't meet square it has no angle: write text="<size> X <second>" for both setbacks.
  - view.note(face(grip), "KNURL") is a note with a leader.
  - GD&T:
    - a = view.datum(face(base.start)) marks a datum on a face the view sees edge on, out of the material; view.datum(face(base.start)).frame(flatness=0.05) also frames it. Write a datum's letter in text only if you gave it with letter=. Datums take A, B, C in the order they are made, then sections, details and auxiliary views the letters left; letter="D" picks one.
    - b = view.diameter(face(bore)).datum() makes a feature of size a datum (the bore's axis): the symbol goes in line with the dimension, or its box at .datum(at=...), its triangle on the dimension line.
    - Any dimension takes .frame(position=0.1, mmc=True, datums=[a, b]), datums=[a, (b, c)] for a common datum B-C; one of position=, flatness=, straightness=, circularity=, cylindricity=, perpendicularity=, parallelism=, angularity=, profile_line=, profile_surface=, runout=, total_runout=. diameter=True writes a Ø zone (none unless given). A frame naming a datum the drawing doesn't have is left out and reported.
    - view.note(face(top)).frame(flatness=0.05) is a frame with its own leader.
  - view.finish(face(seat), "Ra 1.6", removal=True): a surface texture symbol standing on a face the view sees edge on (removal=False prohibits material removal; None, the default, allows either); below a face looking down, or with offset=, it stands on a leader.
  - References can also be model points (x, y, z): view.distance(face(left), (60, 40, 6), along=X), view.note((60, 40, 6), "TEXT").
  - Options on any dimension (notes, frames, datums and finishes take only at=, side=, offset= and height=; .datum() and .frame() go on one dimension, not a series):
    - tolerance=0.1 or (0.1, -0.05), and limits=True (stacked as callouts["limits"] says, upper over lower unless given);
    - fit="H7", kind="basic" | "reference" | "inspection" (marked as callouts= says: boxed, in parentheses, in an oval);
    - decimals=2: every number of it (size, tolerance, limits) to exactly that many places, else the drawing's decimals= for lengths, else as many as each needs. Numbers are never rounded: a size its places can't write (.625 to 2 places, or an arc length like 23.5619) is left out and reported, unless rounding="half up" | "half even" | "up" | "down" says how to round it to decimals= places. Build the model to the sizes the drawing states; round only derived sizes, as kind="reference";
    - fraction="inline" (1 1/2) or "stacked" (over a bar): lengths in inches as fractions to 1/128, each must be one;
    - text="<> TYP" (words around the callout, which goes at <>; \n breaks lines); MIN and MAX are text="<> MAX". Or the callout's parts by name, arranged alone: <size>, <value>, <tolerance>, <upper>, <lower>, <plus>, <minus>, <n>; a chamfer's <angle> and <second>; a hole's <depth>, <entry>, <entry_depth>, <entry_angle>: text="<size> R TYP", text="<lower> TO <upper> R". <top|bottom> stacks two parts, <top/bottom> over a bar: text="<lower/upper> DIA";
    - arrows="inside" | "outside" (inside the extension lines where they fit unless given); leader=True puts the value at at= on a leader from the dimension line (at=[line point, value point] places the line too);
    - at=: placed by hand, at a point on the sheet ((x, y) mm, a zone, a border place) or of the model ((x, y, z) or a reference, as the view shows it). A dimension line runs through it (a lone dimension's value there; a baseline's or chain's first line); ordinate values line up through it; an angle's value sits there, and its side of the lines picks which of the angles they make; a leader (a diameter or radius seen end on, a hole, chamfer, note or frame) bends there, or at each of a list of points; a datum or finish stands on its surface square to it;
    - side="top" | "bottom" | "left" | "right" (a dimension line's side, the way a leader leaves, or a datum's or finish's side of its surface);
    - offset=20 (sheet mm: a dimension line's distance from the view, a leader's length, or a datum's stem);
    - height=5 (its text, in sheet mm).
  - Any text can hold drafting symbols as characters, drawn as lines: ↧ depth, ⌴ counterbore, ⌵ countersink, ⌒ arc, ⌖ position, Ⓜ, Ⓛ, ↺ ↻, √ (an old finish mark, 63√).
  - An extension line from a hole's center or a cylinder's axis is its centerline drawn on (line style center_extension).
  - Views mark hole and boss centers and draw their axes, unless centers=False.
- Dimension each feature once, in the view that shows it best: holes where they are circles, heights in the front view or a section.
- A dimension whose reference the view doesn't show is left out and reported in the build's errors. So is one whose reference it shows face on or at a slant. Look at the sheet after adding dimensions.
