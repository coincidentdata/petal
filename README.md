# Petal

CAD as code. A model is a `.pet` file of Python whose `model()` returns parts and drawing sheets. Petal rebuilds
only the operations whose inputs changed, on the OpenCASCADE kernel, and exports STEP, STL and drawings (PDF,
SVG, PNG, DXF).

This repository holds Petal's documentation, examples and releases.

## Install

Petal needs Python 3.12 on Windows (x64) or Linux (x86_64). Download the wheel for your platform from
[Releases](https://github.com/coincidentdata/petal/releases), then install it with its dependencies:

```
pip install petal-0.1.1-cp312-cp312-win_amd64.whl
```

or put the `petal` command on your path with `uv tool install <wheel>`.

## A model

```python
from petal import XY, edge, face, sketch_on


def model(width=80.0, depth=50.0, thickness=6.0, pocket_depth=3.0):
    base = sketch_on(XY)
    outline = base.rectangle(corner=(0, 0), width=width, height=depth)
    base.circle(center=(10, 10), radius=2.5)  # a hole: a loop inside the outline
    plate = base.extrude(length=thickness)
    plate = plate.fillet([edge(a, b) for a, b in outline.corners()], radius=6)

    pocket = sketch_on(face(base.end).of(plate))
    walls = pocket.rectangle(center=(width / 2, depth / 2), width=30, height=20)
    plate = plate.cut(pocket, depth=pocket_depth)
    return plate.chamfer([edge(wall, face(base.end)) for wall in walls], distance=0.5)
```

Units are millimeters and degrees, Z up. `model()`'s keyword defaults are its parameters.

```
petal build plate.pet                 # STEP and STL of each part, a PDF of each drawing
petal build plate.pet -p width=100    # with a parameter changed
petal watch plate.pet                 # rebuild on every save
petal render plate.pet --view top     # a PNG of the parts
```

## Documentation

- [Modeling guide](docs/guide.md): how to write models well.
- [Modeling reference](docs/api/modeling.md): sketches, solids, references, assemblies.
- [Drawing reference](docs/api/drawing.md): sheets, views, sections, dimensions and GD&T.
- [Backend API](docs/api/backend.md): `petal backend`, which builds models for another program that runs it.
- [Examples](examples/).
