<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L13     389B  AutoCAD-CLI Declarative 2D & Electrical Spec Design (`SPEC-DESIGN`) -->
<!--   L17     1.1K  1. JSON Schema -->
<!--   L52     586B  2. Unit-Aware Expression Evaluator (`SpecExpr`) -->
<!--   L62      24B  3. Built-in Recipes -->
<!--   L64     814B  3.1 `abnt-title-block` -->
<!--   L86     991B  3.2 `laser-plate` -->
<!--   L113    658B  3.3 `plc-terminal-strip` -->
<!--   L121    661B  4. Verbs -->
<!-- ======================= END NAV INDEX ======================= -->

# AutoCAD-CLI Declarative 2D & Electrical Spec Design (`SPEC-DESIGN`)

Declarative JSON specifications allow AI agents and automation pipelines (including `tia` PLC tag exports and `solid` flat-pattern specs) to generate deterministic, standards-compliant 2D CAD drawings offline in Ring 0 (DXF) and optionally produce native DWG and vector PDF packets via Ring 1B (`accoreconsole.exe`).

## 1. JSON Schema

```json
{
  "specVersion": "1.0",
  "name": "panel-x1-strip",
  "units": "mm",
  "recipe": "plc-terminal-strip",
  "params": {
    "panel": "QGBT-01",
    "stripTag": "X1",
    "terminalCount": 12,
    "pitch": "6mm",
    "railMargin": "25mm"
  },
  "terminals": [
    { "terminal": "1", "tag": "DI0.0_START", "wire": "W101" },
    { "terminal": "2", "tag": "DI0.1_STOP",  "wire": "W102" }
  ],
  "outputs": {
    "dxf": "workspace/scratch/panel-x1.dxf",
    "dwg": "workspace/scratch/panel-x1.dwg",
    "pdf": "workspace/scratch/panel-x1.pdf"
  }
}
```

### Top-level fields
- `specVersion` (optional, default `"1.0"`): schema version string.
- `name` (required): identifier slug for the drawing/packet.
- `units` (optional, default `"mm"`): drawing units (`mm`, `cm`, `m`, `in`).
- `recipe` (required): built-in recipe name (`abnt-title-block`, `laser-plate`, `plc-terminal-strip`, or `custom`).
- `params` (optional object): scalar numbers, strings, or `= expression` / unit strings (`"200mm"`, `"0.5m"`, `"2in"`, `"= width / 2"`).
- `outputs` (optional object): default output file paths for `dxf`, `dwg`, `pdf` (overridable via `build --out DIR`).

## 2. Unit-Aware Expression Evaluator (`SpecExpr`)

Every numeric parameter or expression evaluates to canonical **millimetres (`mm`)** for lengths and **degrees (`deg`)** for angles:

- Length suffixes: `mm` (×1), `cm` (×10), `m` (×1000), `in` (×25.4), `ft` (×304.8).
- Angle suffixes: `deg` (×1), `rad` (×180/π).
- Operators: `+`, `-`, `*`, `/`, unary `+`/`-`, parentheses `(...)`.
- Functions: `min(a,b)`, `max(a,b)`, `abs(x)`, `sqrt(x)`, `round(x)`, `sin(deg)`, `cos(deg)`.
- References: bare parameter identifiers resolve recursively with cycle detection (`param-cycle`).

## 3. Built-in Recipes

### 3.1 `abnt-title-block`
Generates an ABNT NBR 10068 / 10582 engineering drawing sheet (`A4`, `A3`, `A2`, `A1`) with:
- Outer sheet boundary (`BORDER` layer, color 7) and ABNT inner margin frame (25 mm left binding margin; 7 mm for A4/A3, 10 mm for A2/A1).
- Attributed `ABNT_TITLE_BLOCK` (`TITLE`, `DRAWING_NO`, `REV`, `SCALE`, `DATE`, `AUTHOR`, `PROJECT`) anchored in the bottom-right corner on `TITLEBLOCK` / `ANNO`.
- Parameters: `sheet` (`A4`|`A3`|`A2`|`A1`, default `A3`), `title`, `drawingNo`, `rev`, `scale`, `date`, `author`, `project`.

```json
{
  "name": "sheet-a3",
  "recipe": "abnt-title-block",
  "params": {
    "sheet": "A3",
    "title": "PAINEL COMANDO MOTOR",
    "drawingNo": "EL-001",
    "rev": "A",
    "scale": "1:1",
    "author": "Eng. Eletrica",
    "project": "LINHA-01"
  }
}
```

### 3.2 `laser-plate`
Generates a laser/plasma-cut sheet-metal flat plate ready for CNC nesting and `solid` bridge workflows:
- Closed outer contour (`CUT` layer, color 1) of `width` × `height` mm.
- Optional 4 corner mounting holes (`holeDia`, `holeInset`) plus optional top-level `holes: [{ x, y, dia }]` on `CUT` layer.
- Optional top-level horizontal/vertical `bends: [{ axis: "x"|"y", pos }]` on `BEND` layer (color 5).
- Etched part identification text (`partNo`, `material`, `thickness`) on `ETCH` layer (color 3).
- Audits with **0 errors and 0 warnings** under `dxf-audit --require-closed`.

```json
{
  "name": "mount-plate",
  "units": "mm",
  "recipe": "laser-plate",
  "params": {
    "width": "180mm",
    "height": "120mm",
    "holeDia": "8.5mm",
    "holeInset": "15mm",
    "partNo": "LP-180",
    "material": "A36",
    "thickness": "3mm"
  },
  "holes": [{ "x": "= width / 2", "y": "= height / 2", "dia": 22 }],
  "bends": [{ "axis": "x", "pos": "= width / 2" }]
}
```

### 3.3 `plc-terminal-strip`
Generates a 35 mm DIN-rail PLC terminal strip drawing ready for `tia` PLC tag-table export bridges:
- DIN rail contour (`DIN_RAIL` layer, color 8) with left/right mounting slots (`CUT` layer).
- Numbered `TERMINAL_BLK` inserts with persistent attributes `TAG`, `WIRE`, `TERMINAL`, `PANEL` (`TERMINALS` layer, color 3).
- `terminals[].terminal` auto-prefixes `<stripTag>:` only when no colon is present (`"1"` → `"X1:1"`, while `"X2:1"` stays `"X2:1"` without double-prefixing).
- Strip title banner (`ANNO` layer, color 7).
- Audits with **0 errors and 0 warnings** under `dxf-audit --required-attrs TAG,WIRE,TERMINAL,PANEL`.

## 4. Verbs
- `cad spec-check --spec FILE` (Ring 0): validates schema, expressions, units, cycles, and recipe constraints.
- `cad spec-show --spec FILE [--outline] [--node ID]` (Ring 0): shows structured outline or drills into one parameter/section.
- `cad spec-set --spec FILE --param NAME=VALUE [--apply] [--confirm]` (Ring 0): edits one top-level parameter, re-validates via `spec-check`, dry-run by default.
- `cad build --spec FILE [--out DIR] [--dwg] [--pdf] [--plan] [--apply] [--confirm]` (Ring 0 for DXF; Ring 1B when `--dwg`/`--pdf` with `--apply`): generates verified DXF (`dxf-audit` 0 errors) and optional native DWG + PDF via `accoreconsole.exe`.
