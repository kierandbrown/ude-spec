# UDE — Universal Data Exchange

**An open, machine-neutral file format for panel part manufacturing data.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Specification](https://img.shields.io/badge/Spec-v1.0-blue.svg)](UDE-SPECIFICATION-v1.0.md)
[![Schema](https://img.shields.io/badge/Schema-JSON%20Draft--07-orange.svg)](ude-schema-v1.0.json)

---

## What is UDE?

UDE is a simple, open JSON format that describes **what a panel part needs to be** — its dimensions, material, edge banding, drilling, and routing — without being tied to any specific machine, software, or manufacturer.

A `.ude` file is a complete manufacturing instruction for a job. Any design software can export it. Any manufacturer can read it and produce the parts on whatever CNC equipment they run.

```
Designer (any software)  ──►  .ude file  ──►  Manufacturer (any machine)
```

UDE is **not** a drawing format. You don't need to open it in CAD software. It's the digital equivalent of handing a manufacturer a clear, unambiguous specification for every part in a job.

---

## The Problem UDE Solves

The kitchen cabinet and joinery industry has no open standard for exchanging part data between design software and CNC manufacturers. Today this means:

- Expensive, bespoke integrations between each pair of software and machine brands
- Manufacturers re-entering part data after receiving DXF files with no machining intelligence
- Lock-in to specific software/machine combinations
- Barriers for small manufacturers to accept work from customers using different software

UDE provides a single, open format that eliminates this friction.

---

## Quick Example

A door panel with hinge cup boring and full edge banding:

```json
{
  "ude_version": "1.0",
  "job": {
    "id": "JOB-2026-00147",
    "created": "2026-03-27T09:00:00Z",
    "customer": "Smith Residence",
    "units": "mm"
  },
  "parts": [
    {
      "id": "P001",
      "name": "Door",
      "quantity": 2,
      "part_type": "door",
      "dimensions": {
        "length": 714,
        "width": 296,
        "thickness": 18,
        "grain_direction": "length"
      },
      "material": {
        "substrate_type": "mdf",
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
      },
      "edges": {
        "L1": { "banded": true, "material_type": "abs", "thickness_mm": 1.0, "color_code": "W980", "finish": "matt" },
        "L2": { "banded": true, "material_type": "abs", "thickness_mm": 1.0, "color_code": "W980", "finish": "matt" },
        "W1": { "banded": true, "material_type": "abs", "thickness_mm": 1.0, "color_code": "W980", "finish": "matt" },
        "W2": { "banded": true, "material_type": "abs", "thickness_mm": 1.0, "color_code": "W980", "finish": "matt" }
      },
      "drilling": [
        {
          "face": "top", "x": 37, "y": 100,
          "diameter": 35, "depth": 13,
          "type": "hinge_cup", "hardware_ref": "Blum 71B3550"
        },
        {
          "face": "top", "x": 37, "y": 614,
          "diameter": 35, "depth": 13,
          "type": "hinge_cup", "hardware_ref": "Blum 71B3550"
        }
      ]
    }
  ]
}
```

---

## Repository Contents

| File | Description |
|------|-------------|
| [`UDE-SPECIFICATION-v1.0.md`](UDE-SPECIFICATION-v1.0.md) | Full human-readable specification |
| [`ude-schema-v1.0.json`](ude-schema-v1.0.json) | JSON Schema (draft-07) for validation |
| [`example-kitchen-cabinet.ude`](example-kitchen-cabinet.ude) | Complete example: UC600 upper cabinet, 5 parts |

---

## Specification Highlights

### What v1.0 covers

- **Job metadata** — order ID, customer, units, software that generated the file
- **Part dimensions** — length, width, thickness, grain direction
- **Material** — substrate type/grade, top and bottom face finish (melamine, veneer, HPL, lacquer, paint)
- **Edge banding** — per-edge material type, thickness, color, and finish for all four edges
- **Drilling / boring** — position, diameter, depth, face, and type classification (hinge cup, shelf pin, cam lock, dowel, confirmat, pilot, and more)
- **Routing** — grooves, dados, rabbets, pockets, and cutouts with full parametric definitions

### Design principles

- **Machine-neutral** — describes what to make, not how to machine it
- **Software-neutral** — no vendor lock-in at either end
- **Human-readable** — a tradesperson can read a `.ude` file in any text editor
- **Minimal by default** — only dimensions and material are required; all machining data is optional
- **Extensible** — vendor-prefixed extra fields are allowed without breaking validators
- **Open** — MIT licence, no fees, no registration

---

## Coordinate System

All positions measured from the **bottom-left corner of the top face**, looking down:

```
(0,0) ──────────────────── (length, 0)
  │                               │
  │        Top face (Z=0)         │
  │                               │
(0, width) ──────── (length, width)
```

- **X** → along the length
- **Y** → along the width  
- **Z** → into the panel (depth of holes and routing)
- **Faces**: `top`, `bottom`, `front` (L1), `back` (L2), `left` (W1), `right` (W2)

---

## Validating a `.ude` File

**Using Node.js (AJV):**

```bash
npm install ajv
```

```javascript
const Ajv = require('ajv');
const ajv = new Ajv();
const schema = require('./ude-schema-v1.0.json');
const data = require('./my-job.ude');

const valid = ajv.validate(schema, data);
if (valid) {
  console.log('✅ Valid UDE file');
} else {
  console.log('❌ Validation errors:', ajv.errors);
}
```

**Using Python (jsonschema):**

```bash
pip install jsonschema
```

```python
import json
import jsonschema

with open('ude-schema-v1.0.json') as f:
    schema = json.load(f)

with open('my-job.ude') as f:
    data = json.load(f)

jsonschema.validate(data, schema)
print("✅ Valid UDE file")
```

---

## Comparison with Other Formats

| Format | Machine-neutral? | Carries machining data? | Open standard? | Panel/cabinet focus? |
|--------|-----------------|------------------------|----------------|----------------------|
| **UDE** | ✅ | ✅ | ✅ | ✅ |
| DXF | ✅ | ❌ (geometry only) | ✅ | ❌ |
| MPR (Homag) | ❌ | ✅ | ❌ | ✅ |
| CIX (Biesse) | ❌ | ✅ | ❌ | ✅ |
| STEP/AP242 | ✅ | Partial | ✅ | ❌ |
| BTLx | ✅ | ✅ | ✅ | ❌ (timber only) |
| 3MF | ✅ | ❌ | ✅ | ❌ (additive only) |

---

## Roadmap

### v1.0 (current)
- Core schema: dimensions, material, edge banding, drilling, routing

### v1.1 (planned)
- Hardware pattern library (standard Blum, Hettich, Häfele boring patterns as named references)
- Nesting hints (sheet assignment, orientation constraints)
- Multi-part assembly references

### v1.2 (planned)
- Shaped panels (non-rectangular outlines)
- Profile edge routing vocabulary
- Drawer box system integrations

### v2.0 (future)
- Full job container format (ZIP-based bundle with manifest, BOM, labels)
- Online order submission schema
- Reference post-processors for MPR, CIX, and G-code output

---

## Contributing

Contributions are welcome — whether you're a software developer, cabinet manufacturer, CNC machine operator, or joinery designer.

**Ways to contribute:**
- 🐛 **Report issues** — found an ambiguity in the spec, or a part type we haven't covered? Open an issue.
- 💡 **Request features** — machining operation or material type missing from v1.0? Tell us.
- 🔧 **Submit pull requests** — schema changes, spec improvements, new example files, validator tools, or post-processors.
- 🏭 **Implement UDE** — if you add UDE export or import to your software, open a PR to add it to the implementations list below.

**Before submitting a schema change**, please open an issue first to discuss the use case. All changes to the schema require updated documentation and at least one new example file.

---

## Implementations

> *UDE is new. Be the first to add your implementation here.*

| Software / Tool | Type | Link |
|----------------|------|------|
| *(your software here)* | Export / Import | — |

---

## Licence

MIT Licence — see [LICENSE](LICENSE) for full text.

You are free to use, implement, and distribute UDE in commercial and open-source software without restriction or fee.

---

## Contact

- **Issues & discussion**: [GitHub Issues](../../issues)
- **Specification**: [UDE-SPECIFICATION-v1.0.md](UDE-SPECIFICATION-v1.0.md)

---

*UDE is an independent open standard, not affiliated with any machine manufacturer, software vendor, or industry body.*
