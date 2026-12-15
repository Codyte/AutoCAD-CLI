English · [Português (Brasil)](README.pt-BR.md)

# AutoCAD-CLI — AI for AutoCAD and DWG/DXF from your agent
[![Version](https://img.shields.io/badge/version-v0.8.1-0a6f94)](https://startautomation.com.br/en/autocad-cli/)
[![Source](https://img.shields.io/badge/source-proprietary-07131d)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0e7a5f)](https://startautomation.com.br/en/autocad-cli/)
[![License](https://img.shields.io/badge/trial-14%20days%20free-0a7f3f)](https://startautomation.com.br/en/autocad-cli/#teste)

> **Not an MCP server.** AutoCAD-CLI is a command line: any AI agent that runs terminal commands (Claude Code, Codex, GitHub Copilot, Cursor, Gemini CLI) drives it and reads JSON back. [CLI vs MCP vs vendor AI, compared](https://startautomation.com.br/autocad-cli/ia-e-mcp/) (in Portuguese).

**AI-first command-line automation for AutoCAD and DXF/DWG drawings on Windows.**

`cad` exposes **91 JSON command-line verbs** across **4 execution rings** — pure offline ASCII DXF & declarative rule checks (Ring 0), headless `accoreconsole.exe` batch processing (Ring 1B), live late-bound AutoCAD COM over the Windows Running Object Table (Ring 1A), and the zero-UAC in-process `Cad.Plugin` for 2D/3D editing, detailing, BOM takeoff, 3D clash-check, ruled PNG previews, and declarative multi-sheet scenes (Ring 1C). Every write verb defaults to a dry run until `--apply` is explicitly passed, entities are addressed by permanent hexadecimal DWG `Handle` (never shifting indices), zero Autodesk DLLs are redistributed, and your drawings never leave your workstation.

> Independent commercial product by **START Automação Industrial Ltda** (CNPJ `67.756.261/0001-07`). Not affiliated with, authorized by, or endorsed by Autodesk, Inc.

## Why 4 Execution Rings?

| Ring | Engine | Touches AutoCAD? | Best for |
|---|---|---|---|
| **Ring 0** | Pure managed .NET DXF, library & rule engine | **No** (works even without AutoCAD installed) | Instant `dxf-*`, `dxf-diff`, `library` (ABNT sheets/symbols), `scene-build`, `rules-check`, `spec-check`/`show`/`set` |
| **Ring 1B** | Headless `accoreconsole.exe` | Headless child process (no GUI) | Locale-safe `convert` (DWG↔DXF), `purge --regapps`, `audit --fix`, `plot-pdf` (vector PDF), `console-run`, `batch`, `build --dwg --pdf` |
| **Ring 1A** | Live late-bound COM via ROT (`--pid`) | Live AutoCAD session (`Global\AutoCadCli.Ring1` mutex) | `info`, `doctor`, `sandbox`, `open`, `save`, `layers`, `blocks`, `entities`, `attrs`, `xrefs`, `layouts`, `sysvar`, `draw`, `insert-block`, `set-attr`, `set-layer` inside `StartUndoMark`/`EndUndoMark` |
| **Ring 1C** | In-process `Cad.Plugin` (headless `--file` or live Named Pipe) | Process-isolated (`--file`) or live AutoCAD | 2D edits (`move`, `copy`, `rotate`, `offset`, `fillet`, `trim`, `array`), detailing (`dim`, `hatch`, `table`, `layout-manage`, `viewport`, `xref-manage`, `publish-pdf`), 3D solids/CSG (`solid-create`, `extrude`, `boolean`, `slice`, `section`), takeoff (`measure`, `bom`, `clash-check`, `dwg-diff`), `preview` PNG with coordinate rulers, and idempotent `scene-apply` / `scene-extract` |

## Quick Examples

```powershell
# 1. Audit a DXF offline in milliseconds (Ring 0 — no AutoCAD required)
cad dxf-audit --file workspace/scratch/plate.dxf --require-closed

# 2. Compile a declarative building spec into model + multi-layout sheets (Ring 1C)
cad scene-apply --file workspace/scratch/project.dwg --spec workspace/scratch/building.json --apply

# 3. Render a PNG preview with world-coordinate rulers so your AI agent can inspect geometry
cad preview --file workspace/scratch/project.dwg --out workspace/scratch/plan.png --grid --apply

# 4. Run 3D clash detection and export a BOM takeoff (Ring 1C)
cad clash-check --file workspace/scratch/project.dwg
cad bom --file workspace/scratch/project.dwg --csv

# 5. Publish all non-empty paper layouts to a multi-page vector PDF
cad publish-pdf --file workspace/scratch/project.dwg --out workspace/scratch/sheets.pdf --apply
```

## 11 Verb Families (91 Verbs)

Browse the full listing in **[docs/VERBS.md](docs/VERBS.md)** or the searchable web reference at **[startautomation.com.br/autocad-cli/verbos/](https://startautomation.com.br/autocad-cli/verbos/)**:

| Family | Verbs | What it covers | Web reference |
|---|---:|---|---|
| **Offline DXF Engine** | 10 | Inspect, audit, diff, edit attributes/layers by Handle, create AC1027 DXF offline | [offline-dxf-engine](https://startautomation.com.br/autocad-cli/verbos/offline-dxf-engine/) |
| **Headless Core Console** | 6 | Locale-safe DWG/DXF convert, purge, audit, vector PDF plot, custom `.scr`, `batch` | [headless-coreconsole](https://startautomation.com.br/autocad-cli/verbos/headless-coreconsole/) |
| **Live Session & Files** | 7 | ROT attach, doctor, sandbox copies, open, activate, save, close | [live-session-and-files](https://startautomation.com.br/autocad-cli/verbos/live-session-and-files/) |
| **Live Inspect & Sysvars** | 8 | Live layers, blocks, ModelSpace entities + Handles, attributes, XREFs, layouts, sysvars | [live-inspect-and-sysvars](https://startautomation.com.br/autocad-cli/verbos/live-inspect-and-sysvars/) |
| **Live Authoring & Edits** | 4 | Draw 2D primitives, insert attributed blocks, update attributes/layers inside UndoMarks | [live-authoring-and-edits](https://startautomation.com.br/autocad-cli/verbos/live-authoring-and-edits/) |
| **2D Plugin Editing** | 17 | `new-drawing`, `zoom`, `erase`, `move`, `copy`, `rotate`, `scale`, `mirror`, `offset`, `fillet`, `trim`, `array`, `explode`, `edit-text`, `set-prop`, `layer-set`, `define-block` | [2d-plugin-editing](https://startautomation.com.br/autocad-cli/verbos/2d-plugin-editing/) |
| **Annotation, Layouts & Sheets** | 9 | `dim`, `hatch`, `mtext`, `mleader`, `table`, `layout-manage`, `viewport`, `xref-manage`, `publish-pdf` | [annotation-layouts-and-sheets](https://startautomation.com.br/autocad-cli/verbos/annotation-layouts-and-sheets/) |
| **3D Solids & CSG** | 8 | `solid-create`, `extrude`, `revolve`, `sweep`, `loft`, `boolean`, `slice`, `section` with volume & centroid | [3d-solids-and-csg](https://startautomation.com.br/autocad-cli/verbos/3d-solids-and-csg/) |
| **Takeoff, Clash & Preview** | 6 | `query-bbox`, `measure`, `bom`, `clash-check`, `dwg-diff`, `preview` (PNG + coordinate rulers) | [takeoff-clash-and-preview](https://startautomation.com.br/autocad-cli/verbos/takeoff-clash-and-preview/) |
| **Declarative Scenes & Build** | 9 | `library`, `scene-build`, `scene-apply`, `scene-extract`, `rules-check`, `spec-*`, `build` | [declarative-spec-and-build](https://startautomation.com.br/autocad-cli/verbos/declarative-spec-and-build/) |
| **Environment & Diagnostics** | 7 | AutoCAD install discovery, ROT sessions, `plugin-status`, file finder, layered help, sealed KB | [environment-and-diagnostics](https://startautomation.com.br/autocad-cli/verbos/environment-and-diagnostics/) |

## Installation

One-line user-space bootstrap in PowerShell 7 (`pwsh`) — **zero UAC, zero scheduled tasks, zero Python**:

```powershell
irm https://startautomation.com.br/autocad-cli/install.ps1 | iex
```

It verifies the package SHA-256 hash, installs under `%USERPROFILE%\.agents\skills\autocad-cli`, adds `cad` to your User `PATH`, creates Claude Code / Codex / Antigravity skill junctions, installs the zero-UAC `AutoCAD-CLI.bundle`, auto-discovers `cad.lic` in Downloads, and runs `cad init` cleanly without touching system folders. Update later in place with `cad update --apply`.

**Requirements:** Windows 10 or 11 x64 (`.NET Framework 4.8` preinstalled) and PowerShell 7 (`pwsh`). Ring 0 (`dxf-*`, `library`, `scene-build`, `rules-check`, `spec-*`) works without AutoCAD; Ring 1A, 1B and 1C drive your locally licensed AutoCAD installation (verified on AutoCAD 2027 `R26.0`).

## Trial & Licensing

- **14-day free trial:** Request a free 14-day evaluation license with your email at **[startautomation.com.br/en/autocad-cli/](https://startautomation.com.br/en/autocad-cli/)**. Trials confirm their start date once using a minimal 4-field payload (`v`, `machineId`, `serial`, `nonce`) and run offline for the rest of the 14-day window.
- **Perpetual license — R$ 850 (launch batch):** One-time payment per machine, **never expires**, activated online once, then **100% offline**.

## Technical Documentation

- **[Verb Catalog](docs/VERBS.md)** — Full reference for all 91 CLI verbs, flags, and rings.
- **[Agent Operating Manual](docs/AGENTS.md)** — Shim rules, output contract, execution rings, and safety invariants.
- **[Agent Skill Guide](docs/SKILL.md)** — Entry-point workflow for AI agents driving `cad`.
- **[Installation Guide](docs/INSTALL.md)** — Detailed setup, PATH configuration, and troubleshooting.
- **[Declarative Spec Design](docs/SPEC-DESIGN.md)** — JSON schema, unit-aware expressions, and built-in recipes (`abnt-title-block`, `laser-plate`, `plc-terminal-strip`).
- **[Commercial EULA](docs/EULA.md)** — Full end-user license agreement.
- **[Changelog](CHANGELOG.md)** — Release history and version notes.

## Security & Legal

- **Security policy & vulnerability reporting:** [SECURITY.md](SECURITY.md)
- **Proprietary license notice:** [LICENSE](LICENSE)
- **Commercial EULA:** [startautomation.com.br/autocad-cli/eula](https://startautomation.com.br/autocad-cli/eula)
- **Support & commercial inquiries:** `carlos@startautomation.com.br` — [startautomation.com.br/en/autocad-cli/](https://startautomation.com.br/en/autocad-cli/)
