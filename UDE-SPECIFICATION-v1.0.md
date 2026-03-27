# UDE — Universal Data Exchange
## Open Standard for Panel Part Manufacturing Data
### Specification Version 1.0

---

## Overview

**UDE (Universal Data Exchange)** is an open, machine-neutral file format for communicating panel part manufacturing data between design software and CNC manufacturers.

A `.ude` file describes **what a part needs to be** — its dimensions, material, edge banding, drilling, and routing — without being tied to any specific machine, software, or manufacturer. Any software can export it. Any manufacturer can read it and produce the part on whatever equipment they run.

UDE is **not** a drawing format. It does not need to be imported into CAD software to visualise. It is a manufacturing instruction file — the digital equivalent of handing a skilled tradesperson a complete, unambiguous specification for every part in a job.

---

## Why UDE Exists

The kitchen cabinet and joinery industry has no open standard for exchanging part data between design software and manufacturers. Today's workflow requires:

- Expensive, bespoke integrations between each pair of software and machine brands
- Re-entry of part data by the manufacturer after receiving DXF files with no machining intelligence
- Lock-in to specific software/machine combinations
- Barriers for small manufacturers to accept work from customers using different software

UDE solves this by providing a single, open format that any software can export and any manufacturer can import — regardless of what CNC machine brand they run.

---

## File Format

UDE files are **JSON** with the extension `.ude`.

- Human-readable in any text editor
- Machine-parseable without special libraries
- Validated against a published JSON Schema (draft-07)
- UTF-8 encoded

A `.ude` file represents **one job** (one order) and contains one or more parts.

---

## Coordinate System

All positions are measured from the **origin at the bottom-left corner of the top face** of the part, looking down at the part from above.

```
(0,0) ──────────── (length, 0)
  │                       │
  │   Top face (Z=0)      │
  │                       │
(0, width) ───── (length, width)
```

- **X axis**: runs along the length of the part
- **Y axis**: runs along the width of the part
- **Z axis**: through the thickness of the part (positive = into the part)
- **Faces**: `top`, `bottom`, `front` (L1 edge), `back` (L2 edge), `left` (W1 edge), `right` (W2 edge)

---

## Edge Reference Convention

Edges follow the standard cabinet industry convention:

| Code | Edge | Also known as |
|------|------|---------------|
| `L1` | Bottom / front-facing edge | Long edge 1 |
| `L2` | Top / back-facing edge     | Long edge 2 |
| `W1` | Left edge                  | Short edge 1 |
| `W2` | Right edge                 | Short edge 2 |

---

## File Structure

Every `.ude` file has three top-level fields:

```json
{
  "ude_version": "1.0",
  "job": { ... },
  "parts": [ ... ]
}
```

### `ude_version`
String. Must be `"1.0"` for this version of the specification.

---

### `job` Object

Describes the overall order or job.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | ✅ | Unique job or order reference |
| `name` | string | | Human-readable job name |
| `created` | string (ISO 8601) | ✅ | Creation timestamp |
| `customer` | string | | Customer name |
| `notes` | string | | Free-text notes for the manufacturer |
| `units` | `"mm"` or `"inch"` | | Unit of measurement (default: `"mm"`) |
| `software.name` | string | | Software that created the file |
| `software.version` | string | | Software version |

---

### `parts` Array

An array of part objects. Every job must have at least one part.

#### Part Object

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | ✅ | Unique part ID within the job |
| `name` | string | | Human-readable part name |
| `quantity` | integer | | How many identical parts required (default: 1) |
| `part_type` | string | | Classification (see values below) |
| `cabinet_ref` | string | | Parent cabinet or assembly reference |
| `label` | string | | Label / barcode text to print on the part |
| `notes` | string | | Manufacturing notes for this part |
| `dimensions` | object | ✅ | Part size specification |
| `material` | object | ✅ | Substrate and face material |
| `edges` | object | | Edge banding per edge |
| `drilling` | array | | Drilling/boring operations |
| `routing` | array | | Routing/machining operations |

**`part_type` values:** `side_panel`, `shelf`, `top_panel`, `bottom_panel`, `back_panel`, `door`, `drawer_front`, `drawer_box_side`, `drawer_box_front`, `drawer_box_back`, `drawer_box_bottom`, `divider`, `filler`, `other`

---

#### `dimensions` Object

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `length` | number | ✅ | Longest dimension (X axis) |
| `width` | number | ✅ | Y axis dimension |
| `thickness` | number | ✅ | Z axis / panel thickness |
| `grain_direction` | string | | `"length"`, `"width"`, `"none"`, or `"any"` |

---

#### `material` Object

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `substrate_type` | string | ✅ | Core material (see values below) |
| `substrate_grade` | string | | Grade/density (e.g. `"E1"`) |
| `face_top` | object | | Top face surface finish |
| `face_bottom` | object | | Bottom face surface finish |
| `material_code` | string | | Internal board code or SKU |

**`substrate_type` values:** `particleboard`, `mdf`, `mdf_moisture_resistant`, `plywood`, `plywood_marine`, `solid_wood`, `hdf`, `osb`, `other`

**Face material object:**

| Field | Type | Description |
|-------|------|-------------|
| `type` | string | `melamine`, `veneer`, `laminate_hpl`, `lacquer`, `paint`, `raw`, `other` |
| `color_name` | string | Finish name (e.g. `"White Matt"`) |
| `color_code` | string | Manufacturer code (e.g. `"W980 ST2"`) |
| `manufacturer` | string | Surface material brand (e.g. `"Egger"`, `"Polytec"`) |
| `thickness_mm` | number | Applied surface thickness in mm |

---

#### `edges` Object

Contains up to four edge objects, keyed `L1`, `L2`, `W1`, `W2`.

**Edge object:**

| Field | Type | Description |
|-------|------|-------------|
| `banded` | boolean | Whether this edge receives banding (default: false) |
| `material_type` | string | `abs`, `pvc`, `veneer`, `solid_wood`, `acrylic`, `aluminium`, `other` |
| `thickness_mm` | number | Band thickness (e.g. `0.4`, `1.0`, `2.0`) |
| `width_mm` | number | Band width (usually = panel thickness) |
| `color_name` | string | Color/finish name |
| `color_code` | string | Manufacturer code |
| `manufacturer` | string | Band material manufacturer |
| `finish` | string | `matt`, `gloss`, `super_gloss`, `textured`, `other` |

---

#### `drilling` Array

A list of drilled/bored holes. Each hole object:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `face` | string | ✅ | Which face: `top`, `bottom`, `front`, `back`, `left`, `right` |
| `x` | number | ✅ | X position of hole centre |
| `y` | number | ✅ | Y position of hole centre |
| `diameter` | number | ✅ | Hole diameter |
| `depth` | number | ✅* | Hole depth (*omit for through-holes) |
| `through` | boolean | | `true` for through-holes (default: false) |
| `type` | string | | `shelf_pin`, `hinge_cup`, `cam_lock`, `dowel`, `confirmat`, `pilot`, `through_bolt`, `handle`, `line_bore`, `other` |
| `group` | string | | Group label for related holes (e.g. `"hinge_top"`) |
| `hardware_ref` | string | | Hardware item this hole is for (e.g. `"Blum 71B3550"`) |

---

#### `routing` Array

A list of routing operations. Each operation has:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | ✅ | `groove`, `dado`, `rabbet`, `pocket`, `cutout`, `profile_edge`, `slot` |
| `face` | string | ✅ | Face the operation is performed from |
| `description` | string | | Human-readable description |
| `groove` | object | | Parameters for groove/dado operations |
| `rabbet` | object | | Parameters for rabbet operations |
| `pocket` | object | | Parameters for pocket operations |
| `cutout` | object | | Parameters for cutout operations |

**Groove/Dado parameters:**

| Field | Required | Description |
|-------|----------|-------------|
| `width` | ✅ | Groove width |
| `depth` | ✅ | Groove depth |
| `offset` | ✅ | Distance from reference edge to near side of groove |
| `direction` | | `"length"` or `"width"` |
| `start` | | Start position along axis (omit = full length) |
| `end` | | End position along axis (omit = full length) |

**Rabbet parameters:**

| Field | Required | Description |
|-------|----------|-------------|
| `width` | ✅ | How far in from the edge |
| `depth` | ✅ | Rabbet depth |
| `edge` | ✅ | Which edge: `L1`, `L2`, `W1`, `W2` |

**Pocket parameters:**

| Field | Required | Description |
|-------|----------|-------------|
| `x` | ✅ | X position of pocket centre |
| `y` | ✅ | Y position of pocket centre |
| `depth` | ✅ | Pocket depth |
| `shape` | | `"rectangle"` (default) or `"circle"` |
| `length` | | Pocket length (rectangle) |
| `width` | | Pocket width (rectangle) |
| `diameter` | | Pocket diameter (circle) |
| `corner_radius` | | Corner radius for rectangular pockets |

---

## Minimal Valid Example

A simple undrilled, unbanded shelf:

```json
{
  "ude_version": "1.0",
  "job": {
    "id": "JOB-001",
    "created": "2026-03-27T09:00:00Z",
    "units": "mm"
  },
  "parts": [
    {
      "id": "P001",
      "name": "Shelf",
      "quantity": 3,
      "dimensions": {
        "length": 800,
        "width": 350,
        "thickness": 16
      },
      "material": {
        "substrate_type": "particleboard",
        "face_top": {
          "type": "melamine",
          "color_name": "White Matt",
          "color_code": "W980 ST2",
          "manufacturer": "Egger"
        },
        "face_bottom": {
          "type": "melamine",
          "color_name": "White Matt",
          "color_code": "W980 ST2",
          "manufacturer": "Egger"
        }
      }
    }
  ]
}
```

---

## Validation

The official JSON Schema is published at:
```
https://udexchange.org/schema/v1.0/ude.schema.json
```

To validate a `.ude` file using Node.js:
```bash
npm install ajv
```
```javascript
const Ajv = require('ajv');
const ajv = new Ajv();
const schema = require('./ude-schema-v1.0.json');
const data = require('./my-job.ude');
const valid = ajv.validate(schema, data);
if (!valid) console.log(ajv.errors);
```

---

## Design Principles

1. **Machine-neutral** — describes manufacturing intent, not machine instructions. No G-code, no machine-specific parameters.
2. **Software-neutral** — any design software can export it; any CAM software can import it.
3. **Human-readable** — a skilled tradesperson can read a `.ude` file in a text editor and understand every instruction.
4. **Minimal by default** — only `dimensions` and `material` are required. All machining data is optional.
5. **Extensible** — additional fields not defined in the schema may be included under a vendor-prefixed key (e.g. `"x_mycad_nesting_priority": 1`) without breaking validators.
6. **Open** — freely usable, no licence fee, no registration required.

---

## Versioning

UDE uses semantic versioning. The `ude_version` field in every file declares the specification version.

- **1.x** versions are backwards-compatible (new optional fields only)
- **2.0** or above may introduce breaking changes and will be announced well in advance

---

## Contributing

UDE is maintained as an open-source project. Contributions are welcome:

- **GitHub**: https://github.com/udexchange/ude-spec
- **Issues**: Bug reports, feature requests, and discussion
- **Pull Requests**: Schema changes, documentation improvements, example files

To propose a change: open a GitHub issue describing the use case, then submit a pull request with schema changes and updated documentation.

---

## Licence

The UDE specification and JSON Schema are published under the **MIT Licence**.

You are free to use, implement, and distribute UDE in commercial and open-source software without restriction.

---

## Changelog

### Version 1.0 (2026-03-27)
- Initial release
- Core schema: job metadata, dimensions, material, edge banding, drilling, routing
- Supported routing types: groove, dado, rabbet, pocket, cutout
- Supported drill types: shelf_pin, hinge_cup, cam_lock, dowel, confirmat, pilot, through_bolt, handle, line_bore
