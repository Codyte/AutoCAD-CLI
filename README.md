English · [Português (Brasil)](README.pt-BR.md)

# AutoCAD-CLI — AI for AutoCAD and DWG/DXF from your agent
[![Version](https://img.shields.io/badge/version-v0.2.0-0a6f94)](https://startautomation.com.br/en/autocad-cli/)
[![Source](https://img.shields.io/badge/source-proprietary-07131d)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0e7a5f)](https://startautomation.com.br/en/autocad-cli/)
[![License](https://img.shields.io/badge/trial-14%20days%20free-0a7f3f)](https://startautomation.com.br/en/autocad-cli/#teste)


> **Not an MCP server.** AutoCAD-CLI is a command line: any AI agent that runs terminal commands (Claude Code, Codex, GitHub Copilot, Cursor, Gemini CLI) drives it and reads JSON back. [CLI vs MCP vs vendor AI, compared](https://startautomation.com.br/autocad-cli/ia-e-mcp/) (in Portuguese).

**AI-first command-line automation for AutoCAD and DXF/DWG drawings on Windows.**

`cad` exposes **44 JSON command-line verbs** across **3 execution rings** — pure offline ASCII DXF (Ring 0), headless `accoreconsole.exe` batch processing (Ring 1B), and live late-bound AutoCAD COM over the Windows Running Object Table (Ring 1A). Every write verb defaults to a dry run until `--apply` is explicitly passed, entities are addressed by permanent hexadecimal DWG `Handle` (never shifting indices), zero Autodesk DLLs are redistributed, and your drawings never leave your workstation.

> Independent commercial product by **START Automação Industrial Ltda** (CNPJ `67.756.261/0001-07`). Not affiliated with, authorized by, or endorsed by Autodesk, Inc.

## Why 3 Execution Rings?

| Ring | Engine | Touches AutoCAD? | Best for |
|---|---|---|---|
| **Ring 0** | Pure managed .NET DXF + spec engine | **No** (works even without AutoCAD installed) | Instant `dxf-info`, `dxf-layers`, `dxf-blocks`, `dxf-entities`, `dxf-attrs`, `dxf-audit`, `dxf-set-attr`, `dxf-set-layer`, `dxf-create`, `spec-check`/`show`/`set` |
| **Ring 1B** | Headless `accoreconsole.exe` | Headless child process (no GUI) | Locale-safe `convert` (DWG↔DXF), `purge --regapps`, `audit --fix`, `plot-pdf` (vector PDF), `console-run`, `batch`, `build --dwg --pdf` |
| **Ring 1A** | Live late-bound COM via ROT (`--pid`) | Live AutoCAD session (`Global\AutoCadCli.Ring1` mutex) | `info`, `doctor`, `sandbox`, `open`, `save`, `layers`, `blocks`, `entities`, `attrs`, `xrefs`, `layouts`, `sysvar`, `draw`, `insert-block`, `set-attr`, `set-layer` inside `StartUndoMark`/`EndUndoMark` |

## Quick Examples

```powershell
# 1. Audit a DXF offline in milliseconds (Ring 0 — no AutoCAD required)
cad dxf-audit --file workspace/scratch/plate.dxf --require-closed

# 2. Preview a title-block attribute update by persistent Handle (dry-run — writes nothing)
cad dxf-set-attr --file workspace/scratch/panel.dxf --handle 2A4 --value REV-B

# 3. Build a declarative PLC terminal strip to DXF + native DWG + vector PDF
cad build --spec workspace/scratch/strip.spec.json --dwg --pdf --apply

# 4. Chain headless Core Console conversion, purge, audit and PDF plot in one batch
cad batch --inline "convert --file scratch/a.dxf --out scratch/a.dwg --apply; purge --file @sandbox --regapps --apply; audit --file @sandbox --apply; plot-pdf --file @sandbox --out scratch/a.pdf --apply"
```

## 7 Verb Families (44 Verbs)

Browse the compact summary in **[docs/VERBS.md](docs/VERBS.md)** or the full searchable web reference at **[startautomation.com.br/autocad-cli/verbos/](https://startautomation.com.br/autocad-cli/verbos/)**:

| Family | Verbs | What it covers | Web reference |
|---|---:|---|---|
| **Offline DXF Engine** | 9 | Inspect, audit, edit attributes/layers by Handle, create AC1027 DXF offline | [offline-dxf-engine](https://startautomation.com.br/autocad-cli/verbos/offline-dxf-engine/) |
| **Headless Core Console** | 6 | Locale-safe DWG/DXF convert, purge, audit, vector PDF plot, custom `.scr`, `batch` | [headless-coreconsole](https://startautomation.com.br/autocad-cli/verbos/headless-coreconsole/) |
| **Live Session & Files** | 7 | ROT attach, doctor, sandbox copies, open, activate, save, close | [live-session-and-files](https://startautomation.com.br/autocad-cli/verbos/live-session-and-files/) |
| **Live Inspect & Sysvars** | 8 | Live layers, blocks, ModelSpace entities + Handles, attributes, XREFs, layouts, sysvars | [live-inspect-and-sysvars](https://startautomation.com.br/autocad-cli/verbos/live-inspect-and-sysvars/) |
| **Live Authoring & Edits** | 4 | Draw 2D primitives, insert attributed blocks, update attributes/layers inside UndoMarks | [live-authoring-and-edits](https://startautomation.com.br/autocad-cli/verbos/live-authoring-and-edits/) |
| **Declarative Spec & Build** | 4 | Unit-aware JSON specs + `abnt-title-block`, `laser-plate`, `plc-terminal-strip` recipes | [declarative-spec-and-build](https://startautomation.com.br/autocad-cli/verbos/declarative-spec-and-build/) |
| **Environment & Diagnostics** | 6 | AutoCAD install discovery, ROT sessions, file finder, layered help, sealed KB | [environment-and-diagnostics](https://startautomation.com.br/autocad-cli/verbos/environment-and-diagnostics/) |

## Installation

One-line user-space bootstrap in PowerShell 7 (`pwsh`) — **zero UAC, zero scheduled tasks, zero Python**:

```powershell
irm https://startautomation.com.br/autocad-cli/install.ps1 | iex
```

It verifies the package SHA-256 hash, installs under `%USERPROFILE%\.agents\skills\autocad-cli`, adds `cad` to your User `PATH`, creates Claude Code / Codex / Antigravity skill junctions, auto-discovers `cad.lic` in Downloads, and runs `cad init` cleanly without touching system folders. Update later in place with `cad update --apply`.

**Requirements:** Windows 10 or 11 x64 (`.NET Framework 4.8` preinstalled) and PowerShell 7 (`pwsh`). Ring 0 (`dxf-*`, `spec-*`) works without AutoCAD; Ring 1A and Ring 1B drive your locally licensed AutoCAD installation (verified on AutoCAD 2027 `R26.0`).

## Trial & Licensing

- **14-day free trial:** Request a free 14-day evaluation license with your corporate email at **[startautomation.com.br/en/autocad-cli/](https://startautomation.com.br/en/autocad-cli/)**. Trials confirm their start date once using a minimal 4-field payload (`v`, `machineId`, `serial`, `nonce`) and run offline for the rest of the 14-day window.
- **Perpetual license — R$ 850 (launch batch):** One-time payment per machine, **never expires**, and **100% offline** — paid perpetual licenses never make a network call at any point in their life.

## Security & Legal

- **Security policy & vulnerability reporting:** [SECURITY.md](SECURITY.md)
- **Proprietary license notice:** [LICENSE](LICENSE)
- **Commercial EULA:** [startautomation.com.br/autocad-cli/eula](https://startautomation.com.br/autocad-cli/eula)
- **Support & commercial inquiries:** `carlos@startautomation.com.br` — [startautomation.com.br/en/autocad-cli/](https://startautomation.com.br/en/autocad-cli/)
