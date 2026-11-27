# Petal backend API

The backend is the CAD service. A client opens a handle on a model file and reads everything
through it: build info, exports, what picks (rays) meet, camera framing,
headless renders and drawing sheets. Model files
on disk are the source of truth. To change a model, save its `.pet` file from any editor or
script; the backend notices, rebuilds, and tells the handle's owner. The API never writes files.

## Caching

- **Reads are current.** Every read through a handle checks the file on disk and rebuilds first
  if it changed, so a read right after a save never returns a stale model.
- **Open handles stay current.** A file is built when it is first opened, and the backend keeps
  every open handle's build up to date in the background, so a read is usually a cache hit.
- **Builds are incremental.** Each operation's shape is cached in memory and on disk by a hash
  of its inputs, so a rebuild computes only the operations that changed.

## UI state

The backend keeps none: it does not know which file is shown, where the camera is, or what is in
the chat. Clients pass in what they need, such as the camera for a render. The VS Code extension
calls it (frontend). Scripts, tests and other
frontends can use it the same way.

## Running it

`petal backend <workspace>` (or `python -m petal backend <workspace>`) runs it as the caller's
child process, with no server, port or token; `--no-cache` keeps shapes in memory only. Each
line it reads on stdin is a call, and each line it writes on stdout is a reply or an event, one
JSON object a line:

```json
{"id": 7, "call": "open", "args": {"file": "bracket.pet", "params": {"holes": 4}}}
{"reply": 7, "value": {"handle": "h3", "file": "bracket.pet", "version": 12, ...}}
{"reply": 8, "error": "no such file: missing.pet"}
{"event": {"type": "model", "handle": "h3", "file": "bracket.pet", "version": 13, "error": null}}
```

Calls are answered as they finish, so replies can come in another order than the calls; `reply`
is the call's `id`. What models print, and Petal's own errors, go to stderr. The backend exits
when its stdin closes.

## Conventions

- Lengths are millimeters and angles degrees. Z is up.
- `file` is a workspace-relative path to a `.pet` model file.
- A camera is `{"position": [x, y, z], "target": [x, y, z], "up": [x, y, z], "fov": 35}`.
  `fov` is the vertical field of view in degrees.
- `view` is a named direction: `iso`, `top`, `bottom`, `front`, `back`, `left` or `right`.
- Files (exports, drawing sheets, renders) are base64 in `data`, with the `version` of the build
  they came from.
- An error is a reply's `error`: bad input, no such file or handle, a path outside the
  workspace, an unknown call or argument, or a `version` the file has since rebuilt past.

## Calls

| Call | Args | Value |
|---|---|---|
| `folder` | | `{root}`: the folder served |
| `move` | `root` | `{root}`. Serves another folder: every handle closes (each announced as `closed`), builds are forgotten, the shape cache stays |
| `open` | `file, params?` | `{handle, ...build info}`. Opens the file, building it unless its build is current: nothing is built before it is opened |
| `handles` | | `[{handle, file, params}]` |
| `info` | `handle` | `{handle, ...build info}` |
| `close` | `handle` | `null` |
| `export` | `handle, format, body?` | `{data, version}`: `format` is `step` or `stl`; `body` is needed only when the model has several bodies |
| `pick` | `handle, kind, body, origin, direction, radius?, spread?, hidden?, skip?` or `handle, drawing, sheet?, view, at, margin?, version` | What a ray picks, see [Picks](#picks) |
| `frame` | `handle, view` | A camera that frames the whole model from `view` |
| `render` | `handle, camera, width, height` | A PNG, rendered headless, base64 |
| `drawing` | `handle, format, name?, sheet?` | `{data, version}`: one sheet (1 unless given) as `svg`, `pdf`, `png` or `dxf`, see [Drawings](#drawings). `name` is needed only when the model has several drawings |

`params` overrides the defaults of the file's `model()` function. The same file can be open
on several handles with different parameters.

## Build info

```json
{
  "handle": "h3",
  "file": "bracket.pet",
  "params": {"holes": 4},
  "version": 7,
  "error": null,
  "operations": [{"op": "fillet", "status": "built", "ms": 15.8, "line": 20}],
  "bodies": [{"name": "bracket", "bbox": [[-40, -25, 0], [40, 25, 20]], "volume": 27250.4}],
  "drawings": [{"name": "drawing", "sheets": [{"size": "A3", "width": 420, "height": 297, "scale": "1:1",
                "views": [{"label": null, "kind": "model"}, {"label": "SECTION A-A", "kind": "section"}]}]}]
}
```

An operation made in a model file the model imports has no `line`; `from` says where it was
made instead: `"from": "cap_screw.pet:12"`. Saving an imported file rebuilds the models that import it.

`status` says how an operation was obtained:

- `built`: computed in this build.
- `failed`: a fillet, chamfer or boolean that failed and was skipped; its result is its input.
- `memory` or `disk`: taken from a cache.
- `skipped`: not needed, because something downstream of it was already cached.

`error` lists each failed operation with its model line, one per line. The rest of the model
still builds, so `bodies` and the exports can be current while `error` is set. When nothing could
be built (the file raised, or a sketch or extrusion failed), `bodies`, the exports and names
still describe the last successful build. An assembly's body also has `items`, its parts list,
with each copy's pose (4 x 4 rows, mm) and mate (`null` for a copy no mate placed last):
`[{"item": 1, "quantity": 2, "properties": {"number": "P-1"}, "poses": [[[1, 0, 0, 0], [0, 1, 0, 0], [0, 0, 1, 0], [0, 0, 0, 1]], ...],
"mates": [null, {"kind": "revolute", "free": ["angle"], "frame": "foot", "to": {"frame": "tip", "item": 1, "copy": 0}, "angle": 45,
"offset": 0, "shift": [0, 0], "flip": false}]}, ...]`; `to` names the copy it is mated to by item and index among its copies
when that copy is in the same assembly. Its STEP export is a STEP assembly.

A view's `kind` is `model`, `projected`, `section`, `detail` or `auxiliary`. Operations that
drawings add, such as the cut a section view makes, are listed with the line of the view that
made them.

## Showing a model

A viewer reads each body's STEP export and meshes it itself, as finely as it likes. The export
carries the build's `version`, so a viewer can tell that the build info and every body's export
came from the same build.

## Picks

A pick is a ray: what the user clicked, kept as where they looked from, which way, and how far
around it the click reaches. `pick` casts one on a body and says what it picks:

- `kind=face`: the face it starts on or first crosses.
- `kind=edge` or `vertex`: the edge or vertex nearest it within its reach.
- `kind=silhouette`: the curved face whose silhouette (where it turns away from the ray, as a
  cylinder's side lines in a drawing) comes nearest it within its reach.

Of items as near as each other, as lines drawn over each other are, the first along the ray is
picked, and an edge before a silhouette. Every reach allows 0.01% of the body's size more, how
far its traced curves may stray.

The ray is given in either of two ways:

- **In 3D:** `kind`, `body`, `origin` and `direction` (`[x, y, z]`), and its reach: `radius` (mm)
  plus `spread` (mm per mm along it), both 0 by default. A viewer sends the ray from its eye
  through the pointer with the `spread` of the pixels it snaps within, a cone, so a click
  reaches as far on screen at any zoom. Items behind a face don't count unless `hidden` is true.
  `skip` (`[0, 2]`) lists parts of an assembly (numbered as its STEP export orders them) the ray
  passes through, as if they weren't there: a viewer sends those it shows see-through or hides.
- **On a drawing:** `drawing`, `sheet` (1 by default), `view` (its index, as `data-view` gives
  it), `at` (`[x, y]`), the click in sheet mm from the bottom left, and `margin`, how far it reaches in
  sheet mm (0 by default). The ray is the view's line of sight there, from in front of the part,
  with the margin at the view's scale as its `radius`, and `hidden` as the view draws hidden
  lines. It looks for an edge or a silhouette, whichever is nearer. In a section, it goes
  through what the cut part shows there and starts at the cut: a line the cut drew on a face
  picks that face (`kind=face`, or `silhouette` where the face turns away there). Pass the
  sheet's `version`; if the file has been rebuilt since, the call is refused, because the sheet
  may have moved.

A ray stays meaningful when the model changes, so a client keeps the ray, not what it picked,
and casts it again on each build. A ray given in 3D needs no `version`.

```json
{
  "handle": "h3", "version": 7, "body": "bracket", "kind": "edge",
  "origin": [40, -100, 6.5], "direction": [0, 1, 0], "radius": 0, "spread": 0.01, "hidden": false,
  "met": {
    "kind": "edge", "item": "bracket:edge:3", "point": [40, 0, 6],
    "geometry": {"type": "line", "length": 68, "centroid": [40, 0, 6], "direction": [1, 0, 0],
                 "ends": [[6, 0, 6], [74, 0, 6]]}
  }
}
```

- `kind`, `origin`, `direction`, `radius`, `spread` and `hidden` are the ray to keep
  (`direction` of unit length); for a drawing, the ones the backend made.
- `met` is `null` when the ray picks nothing of that kind. Otherwise:
  - `kind` is `face`, `edge` or `vertex`.
  - `item` identifies it on this build only.
  - `point` is where it comes nearest the ray, so a viewer can find it in its own mesh.
- `geometry` has the item's `type`:
  - Faces: `plane`, `cylinder`, `cone`, `sphere`, `torus`, `bspline` or `other`.
  - Edges: `line`, `circle`, `ellipse`, `bspline` or `other`.
  - Vertices: `point`.

  A face or edge also has its `area` or `length`, and its `centroid`. Where they apply, it adds
  `normal` for a plane, `direction` for a line, and `axis` and `radius` for a cylinder or a
  circle. A circle also has `center`, a cylinder `through` (a point on its axis), and an edge the
  `ends` it runs between.
- On an assembly, `part` is the item it lies on: `{"item": 3, "properties": {"number": "ISO 4762 M6 X 30", ...}}`.

## Drawings

A model returns drawings next to its bodies. Each sheet is drawn when the model builds, so reading
one is quick, and the reply carries the build's `version`.

- `svg` is what the VS Code extension shows. It is sized in mm (`width="420mm"`, `viewBox="0 0 420 297"`).
  Each view is a `<g class="view" data-view="i">`, in the order of the build info's `views`.
  Its lines are `<path class="visible|hidden|tangent|hatch|...">`; the model's own are `visible`,
  `hidden` and `tangent`, and a click on one picks along the view's line of sight, see
  [Picks](#picks). A view's dimensions, notes, center marks and centerlines are drawn in its
  group as `thin` and `center` lines, filled arrowheads and text. A dimension or note the model
  asks for but its view doesn't show is left out and listed, one line each, in the build's `error`.
- `pdf` is one page the sheet's size, for printing.
- `png` is the PDF rendered 2000 pixels wide.
- `dxf` is AutoCAD R12 in mm, with one layer per line style.

Sheet coordinates are mm from the sheet's bottom-left corner, y up. The SVG flips y, as SVG does.

## Events

Events come on stdout between the replies, each `{"event": {...}}`.

| `type` | Fields | When |
|---|---|---|
| `building` | `handle, file` | An open handle's model started building again: its file, or one it imports, changed |
| `model` | `handle, file, version, error` | An open handle's model was rebuilt because its file changed |
| `closed` | `handle` | A handle was closed |
