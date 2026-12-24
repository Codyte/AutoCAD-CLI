<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L33     251B  Changelog -->
<!--   L39     362B  [0.16.5] - 2026-12-24 -->
<!--   L45     286B  [0.16.4] - 2026-12-24 -->
<!--   L51     294B  [0.16.3] - 2026-12-23 -->
<!--   L57     199B  [0.16.2] - 2026-12-23 -->
<!--   L63     218B  [0.16.1] - 2026-12-23 -->
<!--   L69     1.7K  [0.16.0] - 2026-12-22 -->
<!--   L82     1.2K  [0.15.0] - 2026-12-20 -->
<!--   L97     175B  [0.14.0] - 2026-12-11 -->
<!--   L103    407B  [0.13.2] - 2026-12-08 -->
<!--   L110    429B  [0.13.1] - 2026-12-07 -->
<!--   L116    437B  [0.13.0] - 2026-12-06 -->
<!--   L128    419B  [0.12.1] - 2026-12-05 -->
<!--   L136    383B  [0.12.0] - 2026-12-05 -->
<!--   L146    230B  [0.11.1] - 2026-12-04 -->
<!--   L151    2.0K  [0.11.0] - 2026-12-03 -->
<!--   L166    2.4K  [0.10.0] - 2026-12-02 -->
<!--   L184    245B  [0.9.0] - 2026-12-02 -->
<!--   L189    315B  [0.8.2] - 2026-12-02 -->
<!--   L195    238B  [0.8.1] - 2026-12-01 -->
<!--   L200    1.7K  [0.8.0] - 2026-12-01 -->
<!--   L217    1.5K  [0.7.0] - 2026-11-30 -->
<!--   L231   1009B  [0.6.0] - 2026-11-28 -->
<!--   L247    698B  [0.5.0] - 2026-11-28 -->
<!--   L259    1.6K  [0.4.0] - 2026-11-28 -->
<!--   L286    2.0K  [0.3.0] - 2026-11-28 -->
<!--   L315    1.1K  [0.2.0] - 2026-11-28 -->
<!--   L327    2.0K  [0.1.0] - 2026-11-28 -->
<!-- ======================= END NAV INDEX ======================= -->

# Changelog

All notable changes to AutoCAD-CLI (`cad`) are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.16.5] - 2026-12-24

- `dxf-audit --fail-on-error` returns a non-zero exit (`audit-failed`, full audit data kept) when the audit has errors; default exit 0 + `data.passed` unchanged.
- `dxf-diff`/`dwg-diff` expose `textAfter` next to `textBefore` when `what` includes `text`.
- The packaged zip now ships `references/workflows.md`, which `SKILL.md` links.

## [0.16.4] - 2026-12-24

### Fixed

- **Exempted `help` from license gate & streamed shim output:** allowed `help` commands to run without a commercial license, synchronized `init --brief` license status with `--version`, and streamed `cad.ps1` / `cad-init.ps1` shim output directly.

## [0.16.3] - 2026-12-23

### Changed

- **Hardened `Start.Cli.Kit` 1.1.0 licensing:** unified 1h proactive signed mirroring for trial extensions and CRL, `bindings=` reset-binding revocation, DPAPI anti-deletion revocation witness, and closed `START_CLI_OFFLINE` bypass in production builds.

## [0.16.2] - 2026-12-23

### Changed

- **Synced `Start.Cli.Kit` 1.1.0 (signed CRL revocation):** adds Level 2 offline-safe signed Certificate Revocation List verification to commercial licensing.

## [0.16.1] - 2026-12-23

### Changed

- **Synced `Start.Cli.Kit` 1.1.0 (A14):** `feedback --draft` is now read-only by default (requires `--apply` to write), with deterministic `Start.Cli.Kit.1.1.0.nupkg` packaging.

## [0.16.0] - 2026-12-22

### Changed
- Adopted the shared `Start.Cli.Kit` `1.0.0` runtime package for offline/CI builds while keeping the standalone single-exe `cad` shim self-contained.
- Adopted Feedback Standard v2 (`CliFeedbackCommand`) across `feedback` (`--note`, `--draft`, `--file`/positional, `--history`, `--reset-cursor`, `--kind`, `--contact`, `--archive`, `--workspace`, `--since`, `--all`, `--redact` no-op, 20 canonical keys, exit codes `0/1/2/3/4`).
- Migrated `CommercialLicense` to `Start.Cli.Kit.CliLicenseEngine` (RSA-SHA256, S1-S3 clock witness rules, R1-R5 robustness, `LicenseStatusDto` fields in `version` and structured `license` object in `init --brief`).
- Applied `CliWriteLock` + atomic writes to DXF/spec/scene/building/save file writers and aligned `ErrorMap` / `Out` exit codes (`3` license, `4` lock-timeout).
- Mirrored `VerbRegistry` into `Start.Cli.Kit.CliVerbRegistry` (`KitRegistry`).
- Modularized live COM session and read-only drawing inspection handlers for easier maintenance without changing CLI behavior.
- Standardized `rules-check --json` items with `ruleId`, `objectId`, `severity`, and `next` (preserving legacy `rule`, `target`, `value`, `limit`, `pass`), and added `schema: "bom-manifest/v1"` to `bom-diff`.
- Reduced `SKILL.md` from 8,061 B to <= 3,072 B; moved detailed workflows to `references/workflows.md`.
- Upgraded to `Start.Cli.Kit` `1.1.0` and enabled warm Ring-1 session hosting and in-memory drawing index caching in the resident `cad` daemon (`daemon status` now includes `ring1` diagnostics, configurable idle TTL via `CAD_RING1_TTL_SEC`, automatic invalidation on file timestamp/size change, and clean teardown on `daemon stop`).

## [0.15.0] - 2026-12-20

### Added
- Resident `daemon` verb (`daemon start|status|stop`, STA Named Pipe server with warm session cache and `codyte mcp` integration; `98` verbs).
- Ring-0 `changelog` verb (`--since`, `--search`, `--verb`, `--max`, `--full`, `<= 9.5 KB` inline cap) and filtered commercial `CHANGELOG.md` packaging.
- `feedback --file` `possiblyFixed` detection against `CHANGELOG.md` and `## Built outside the CLI` closing section in `feedback --draft`.
- Accepted-clash allowlist (`acceptedClashes`) in `workspace/policy.json` (`handles`, `layers`, optional `maxVolume` and `reason`), moving matched overlaps in `clash-check` and `build --clash` from `items` into `accepted` (`acceptedCount`) with deterministic `clean` evaluation.

### Changed
- Consolidated verb metadata into a single canonical registry driving dispatch, layered help, schema generation, and output-key validation across all `98` verbs.
- Unified changelog querying and filtering on the shared changelog engine while preserving the `data.items` JSON envelope.

### Fixed
- Hardened feedback text redaction against quadratic regex backtracking on long quoted strings and synced installer/init helpers.

## [0.14.0] - 2026-12-11

### Added

- Ring-0 semantic `bom-diff` (DXF/JSON) and `io-audit` (`io-manifest/v1` cross-discipline PLC vs DXF audit with `--strict`; `96` verbs).

## [0.13.2] - 2026-12-08

### Fixed

- Safe self-update when invoked via the native `cad.exe` shim (renames running shim to `cad.exe.old` during clean replace and cleans it up automatically).
- Commercial packages now ship `package-manifest.json`; `init.ps1` and `cli-update.ps1` automatically prune orphan files and stale scripts from older versions while preserving `cad.lic`, `workspace/`, and `proj/`.

## [0.13.1] - 2026-12-07

### Security

- Added 6-layer commercial binary hardening (`Cad.Protect` multi-module IL renaming, overload induction, runtime-table MBA, switch-CFF, SHA-256 entangled string vault, `[SuppressIldasm]`, scrambled/pinned RSA public key tables in `CommercialPins`, 5-stage `CommercialGate` capability seal, zero-PDB `Commercial` build configuration, and `scripts/release-verify.ps1` canary verification).

## [0.13.0] - 2026-12-06

### Added

- `uninstall.ps1` removes the AutoCAD bundle only from the installed folder (home variable must point there).
- `uninstall.cmd` next to `install.cmd`: double-click, preview, confirm; keeps the folder and the license file.
- The installers (`install.cmd`, `irm | iex`, `install-from-zip.ps1`) keep the window open until Enter, so the result can be read.

### Fixed

- `feedback` redacts bare tokens.

## [0.12.1] - 2026-12-05

### Security
- Perpetual license activation now sends the signed license file, and the server binds only a verified grant. Trial activation is unchanged.
- Security: the updater refuses a package when no expected SHA-256 is available.
- Licensing: clock rollback, activation-date and receipt I/O handling hardened.
- Fix: numeric arguments keep the decimal point under comma-decimal locales.

## [0.12.0] - 2026-12-05

### Added
- `feedback --draft` builds a friction report from local telemetry.

### Changed
- Installer, updater, init, support and uninstall scripts now share one common engine.
- Inline JSON output size now adapts to the calling host; larger payloads spill to a file.
- Installer and updater verify and register the CLI folders on the user PATH (no UAC).

## [0.11.1] - 2026-12-04

### Changed
- `cad feedback`: when the user asks to send feedback, that request is the approval. The agent runs `--apply` directly, with no preview and no second confirmation (docs, skill and template).

## [0.11.0] - 2026-12-03

### Added
- `cad feedback --file PATH [--apply]`: Ring-0 friction-report sender with automatic `RedactText` PII/path scrubbing, preview dry-run, `references/feedback-template.md`, and EULA §7.8 (`2026-12.2`).
- `cad help --json` (`--index`, `--all`, bare, verb) and `cad help VERB --schema` (`<= 1,903 B` machine-readable JSON skeletons & schemas for `scene-apply`, `scene-build`, `rules-check`, `spec-check`, `spec-set`, `feedback`).
- `cad-scene/v1` full deliverable primitives: `kind: "table"` (in-layout native `ACAD_TABLE`), `kind: "attdef"` in block definitions, `insert.attrs` on block references, and attributed ABNT `sheet-a0`..`sheet-a4` library blocks (`cad library --name sheet-a1`).
- Headless `--file` symmetry (`acadRunning == 0`) across 8 Ring-1A verbs: `layers`, `blocks`, `attrs`, `xrefs`, `layouts` (via cached `cad-index/v2`) and `insert-block`, `set-attr`, `set-layer` (via headless `Cad.Plugin`).
- PaperSpace QA: `--layout NAME` on `query-bbox`, `measure`, `bom`, and `rules-check --file ... --sheet-check [--layout NAME]` (`sheet-paper-bounds`, `sheet-viewport-locked`, `sheet-text-overlap`).
- `scripts/field-bench.ps1` (real-DWG 94-verb benchmark + 9.5 KB `onecall` budget check) and `scripts/telemetry.ps1 --friction` (AI-friction detector for `help-then-fail`, `retry-streaks`, `batch-candidates`).

### Fixed
- **D5**: Headless `Cad.Plugin` queries, edits, scenes, and `batch` repoint relative XREFs (`RepointRelativeXrefs` / `RestoreRelativeXrefs`) to `sourceDir` on scratch copies and restore the relative `PathName` before saving.
- **A50**: `BuildingSpecReport` compact budget (`MaxReportBytes = 7500`) keeps `cad scene-build` inline output under the 9.5 KB `onecall` ceiling (`house-r1.json` = `4,869 B`).
- **PaperSpace index fast-path**: `IndexReader.TryParseRowFast` parses `paperWidthMm`, `paperHeightMm`, and `vpNumber`, while `PluginIndex`/`PluginQuery` use `Layout.GetViewports()[0]` fallback so side-database PaperSpace viewports are reliably distinguished from model viewports.

## [0.10.0] - 2026-12-02

### Added
- `cad query-geom`: Ring-1C headless/live exact geometry extractor (`points`, `bulges`, `closed`, `center`/`radius`/`startDeg`/`endDeg`, `at`/`text`/`plainText`/`rotationDeg`) with direct `--out FILE` JSON export bypassing the 100 KB inline cap.
- `cad index-query`: Ring-0 offline query over cached `cad-index/v2` indexes with `--layer`, `--type`, `--block`, `--layout`, `--handle`, `--bbox`, `--text`, `--text-regex`, `--group-by`, and `plainText` (MTEXT formatting codes stripped).
- `cad batch --file IN.dwg [--out OUT.dwg]`: single-process Ring-1C execution inside `Cad.Plugin` (opens DWG once, runs sequence in memory, saves once).
- `cad-scene/v1`: `lwpolyline`/`hatch`/`prism` accept nested `[[x,y],...]` points; `layouts[].viewports[]` declarative idempotent viewports (`fit`, `lock`, `freezeLayers`) and `layouts[].orientation`; full `layers[]` properties (`on`, `frozen`, `locked`, `linetype`, `lineweight`, `plot`); `rotation` and `align`/`justify` on `text` and `mtext`.
- `cad preview`: `--bg dark|light` (`#212830` canvas for light-colored CAD layers), `--freeze-layers`, and real configured paper-sheet bounds (`paperBounds`, `clipped`) on paper layouts.
- `cad help --search --limit N --compact`: compact verb/ring/signature output bounded for `onecall` discovery.
- `cad init --sync`: fast (< 1 s) plugin bundle + `AGENTS.md` sync without triggering a full rebuild/test run.
- Local project `./workspace/` recognized as a valid sandbox when `./AGENTS.md` carries the `AUTOCAD-CLI` block (`readOnly` in `policy.json` still wins).

### Fixed
- `layout-manage`, `scene-apply`, and `publish-pdf`: select the exact landscape (`W > H`) or portrait (`W < H`) canonical media on `DWG To PDF.pc3` and verify `PlotPaperSize` so A0–A4 landscape sheets (including A1 `841 × 594 mm`) never clip or rotate into portrait.
- `console-run --out`: back up and restore an existing target on failure (never deletes `--out` on error), auto-save/copy modified scratch DWG when `_QSAVE` is used, and decode `sentinel.dwgname` with UTF-8/Windows-1252 fallback (preserving ordinals/accents such as `2º FASE`).
- `cad table`: default `MiddleCenter` alignment (`--align` / JSON `align`), per-column `colWidths[]` (or auto-fit), `rowHeights[]`, `titleHeight`, and automatic row-height expansion for wrapped text.
- `target-locked` error hint now also suggests `--out <path>`.

## [0.9.0] - 2026-12-02

### Added
- `cad help --search "<query>" [--max N]`: Ring-0 PT/EN semantic/keyword verb search across `Help.Lines`, plus `scripts/docs-contract-check.py` and updated `SKILL.md` / `agents/openai.yaml` discovery routing.

## [0.8.2] - 2026-12-02

### Added
- `cad init --brief`: compact Ring-0 boot state with `nextActions` computed from machine and project state.
- `SKILL.md` standing boot router (`AGENTS.md` §0 + generated `AGENTS-MAP`, navigation via NAV INDEX, and `agents/openai.yaml` for Codex/Cursor/Antigravity/Claude Code).

## [0.8.1] - 2026-12-01

- Fixed: the commercial zip no longer carries an embedded `cad.lic` that could shadow the buyer's licence on a manual install.
- Source and documentation files carry NAV INDEX navigation headers and folder maps.

## [0.8.0] - 2026-12-01

### Added
- Drawing index cache (`cad-index/v2`, JSONL under `workspace/index/`, keyed by source sha256): `dxf-info` and `info --file` return a compact summary (counts by layer x type, bbox, units, top blocks, xrefs); DWG files are indexed headless on a scratch copy, unchanged files reuse the cache.
- Index queries: `dxf-entities` / `entities --file` take `--layer --type --block --layout --handle --bbox --text --group-by F[,F] --limit`.
- Drawing diagnosis as data: `rules-check --file DWG|DXF --pack` with `entity` / `layer` / `block` targets; example pack `docs/rules-drawing-example.json` (degenerate, duplicate, layer 0/Defpoints, outlier, empty layer, unused block, unresolved xref); findings carry handles.
- `cad-building/v1`: `levels[].copyOf` for typical floors and top-level `include` for multi-file specs; duplicate ids name both files.
- `pipes[].shaft: true` cuts slab holes in `scene-build`; `help scene-build` and `help rules-check` print a minimal valid JSON skeleton.
- One-time signed licence activation, offline afterwards (0.7.1), and bare `update` checks (0.7.2).

### Changed
- `publish-pdf` publishes layouts of mixed paper sizes into one PDF, one page per layout at its own size; a failed run leaves no partial file.
- Oversize sheets are reported together in one error with needed vs usable frame; help lists the usable frame per paper size.
- `out-exists` errors name `--confirm` in `error.next`; `scene-apply --apply` creates a missing DWG inside the sandbox.
- `help build` leads with the `cad-building` packet; plan annotations avoid overlapping room tags, dimensions and stair labels.
- `scene-build` reports stay under the output guard on large buildings.

## [0.7.0] - 2026-11-30

### Added
- `scene-apply --layout` compiles into a paper layout and accepts `cad-building/v1` directly (auto-expanding via `scene-build`); strict scene item key validation refuses unknown fields.
- Multi-layout scenes (`layouts[]`) and compiled building sheets (`sheets[]`): plan, section, elevation, roof and schedule views generated onto paper layouts with `viewport --fit X1,Y1,X2,Y2` and `publish-pdf` skipping empty layouts.
- `rules-check` (Ring 0): evaluates declarative `cad-rules/v1` data rule packs against `cad-building/v1` models, with room `use` classification and area/opening schedules.
- `cad-building/v1` semantics: `slabs[].holes`, per-stair `headroomMm` with clearance-intrusion `warnings[]`, opening overlap errors naming both ids, and world positions for openings.
- `--spec` and `--file` fall back to `workspace/` when a relative path is not found in the current directory; base block names and `mtext` anchor documented in help.

### Fixed
- Non-numeric `grid` values, wrongly typed layer and block fields, and an invalid `scene-extract --scene` name are refused with a stable code; `layers[].color` takes 1..255 and unknown layer or block keys are refused. `telemetry.ps1` skips malformed lines.
- A successful headless run deletes its `console-*` / `plugin-*` run folder; failed runs and `console-run` keep it.
- `scripts/gen-verbs-site.py`: mapped all 91 verbs across 11 families (including Ring 1C) and added `og:image` / Twitter card metadata on verb reference pages.

## [0.6.0] - 2026-11-28

### Added
- Step 17: `scene-apply` compiles a declarative `cad-scene/v1` JSON (2D, blocks, 3D solids with CSG)
  in one transaction, idempotent by item id; `scene-extract` writes the specs back and lists drift.
- Step 18 (partial): `scene-build` expands `cad-building/v1` (levels, grid, walls with doors and
  windows, columns, beams, slabs, stairs, rooms, pipes) into a scene with plans, dimensions, room
  areas and non-overlapping solids. Scene kinds `pipe`, `mtext`, `dim`.
- `library`: parametric blocks (ABNT sheets A0-A4, door, window, I section, north arrow).
- `scene-build`: cable `trays`, equipment `pads`, and a stair opens the slab it climbs into.
- A headless run that times out says whether `Cad.Plugin` had started; when it never did, the run is
  retried once.
- Gable roofs (`gable` scene kind, `roofs` in `cad-building/v1`) and `preview --mono`.
- `draw --headless` draws line, circle, arc, polyline, rect, text or point into `--file` without a
  running AutoCAD.

## [0.5.0] - 2026-11-28

### Added
- Step 15, 3D solids in WCS (Ring 1C): `solid-create` (box, cylinder, cone, sphere, wedge, torus),
  `extrude`, `revolve`, `sweep`, `loft`, `boolean`, `slice`, `section`. Receipts carry
  `solids[]` (volume, centroid, bbox) and `sections[]` (area), in a dry run too.
- `rotate --axis x|y|z` and `mirror --plane xy|yz|zx`.
- `preview --hidden` plots with hidden lines removed.
- Step 16, read-only takeoff: `query-bbox`, `measure` (length, area, volume, mass per layer), `bom`
  (blocks by attributes, solids by layer, `--csv`), `clash-check` (solid intersection across blocks
  and XREFs), `dwg-diff` (Ring 1C) and `dxf-diff` (Ring 0) with a 0.005 noise filter.

## [0.4.0] - 2026-11-28

### Added
- `preview`: PNG of model space (`--view top|front|right|iso-sw|iso-ne`, `--window`) or of one paper
  `--layout`, `--size` long side in pixels, `--grid` world-coordinate rulers; returns `worldBounds`,
  `widthPx`, `heightPx` so an agent can read the picture back into coordinates.

### Added
- Step 13, 9 Ring-1C verbs: `dim` (linear, aligned, radial, diameter, angular), `hatch`
  (predefined patterns, scale, angle, associative), `mtext`, `mleader`, `table` (schedule/BOM from
  JSON), `layout-manage` (create/rename/delete/page-setup, DWG To PDF ISO A0-A4), `viewport` (scale,
  view centre, lock, per-viewport frozen layers, overlap refusal), `xref-manage`
  (attach/overlay/reload/unload/detach/bind, relative paths by default), and `publish-pdf` (one
  multi-page vector PDF from paper layouts, page count reported).
- `--layout NAME` targets a paper-space layout on every Ring-1C edit/detail verb and on the live COM
  verbs `entities`, `attrs`, `set-attr`, `set-layer`, `draw`, `insert-block`.
- `scripts/live-smoke.ps1` builds a 2-layout A3 sheet set live (XREF, dims, hatch, table, viewports)
  and checks the 2-page PDF.

### Fixed
- Headless `publish-pdf` resolves relative XREF paths against the source drawing's folder (the
  scratch copy printed `Xref .\name.dwg` placeholders instead of the referenced geometry).
- Ring-1C edits refuse an entity from another space (`wrong-space`) instead of copying it into
  model space.
- Plugin errors name the AutoCAD call that failed (`eInvalidInput (at Hatch.set_PatternAngle ...)`).
- The plugin logs pipe startup to `%LOCALAPPDATA%\AutoCAD-CLI\plugin.log`.

## [0.3.0] - 2026-11-28

### Added
- 17 Ring-1C 2D editing and drawing-control verbs through `Cad.Plugin`: `new-drawing`, `zoom`,
  `erase`, `move`, `copy`, `rotate`, `scale`, `mirror`, `offset`, `fillet`, `trim`, `array`
  (`rect|polar`), `explode`, `edit-text`, `set-prop`, `layer-set`, `define-block`. Handle-only
  addressing, one DocumentLock + Transaction per call (dry-run aborts it), `created`/`erased` handles
  and before/after model-space counts in every receipt. `--file FILE` runs headless in
  accoreconsole.exe (written to a scratch copy first, then to `--out` or in place); otherwise the
  live acad.exe is driven over its per-PID Named Pipe (`--pid N` when several run), never COM.
- Every Ring-1C write passes `Sandbox.Guard` on its target (headless output or live active drawing)
  before the plugin is called, and live writes carry `expectDocument` so a switched drawing fails
  `active-changed`.
- `scripts/live-smoke.ps1`: one-command headless + live GUI proof (own acad.exe, sandbox DWG,
  re-read by Handle after every edit).
- Ring 1C in-process `Cad.Plugin`: headless `CADCLI_EXEC` JSON runner, per-PID current-user Named
  Pipe in live AutoCAD, zero-UAC `AutoCAD-CLI.bundle`, and the `plugin-status` verb.

### Fixed
- `dxf-set-layer --create-layer` wrote a layer record that crashed AutoCAD on DWG conversion.
- DXF writes refuse values with line breaks (they corrupted the file) and invalid layer names.
- Truncated DXF (no `EOF`) is now `dxf-invalid` instead of a smaller valid drawing.
- `draw` / `insert-block` with a missing `--layer` no longer leave an orphan entity behind.
- Two running AutoCAD instances: `many-sessions` instead of silently using one of them.
- Structured errors for bad `sysvar` names/values and unknown `plot-pdf --layout`; negative
  `--limit` refused; `open` reports the real read-only state of an already open drawing.
- Live `entities` is about 5x faster on large drawings (rows past `--limit` are only counted).
- `init` installs the plugin while AutoCAD is running (locked DLL renamed aside).

## [0.2.0] - 2026-11-28

### Fixed
- **A1 (`plc-terminal-strip`):** guarded against double-prefixing `terminals[].terminal` when already prefixed with `<stripTag>:` (e.g. `X2:1` stays `X2:1` instead of `X2:X2:1`).
- **A2 (`kb`):** bare `cad kb` (or `cad kb --list`) now lists discoverable KB documents (`path`, `bytes`, `sealed`) under `data.items` + `data.count`.
- **A3 (`dxf-set-layer`):** `--create-layer` now returns `layerColor` and `layerHandle` in `data` so callers do not need a follow-up `dxf-layers` read.
- **A4 (`help batch`):** clarified top-level `--apply` propagation vs per-step `--apply`.
- **A5 (`help dxf-set-attr` / `set-attr`):** clarified `--handle ATTRIB_OR_INSERT_H` directly in `--usage`.
- **A6 (`spec-show --outline`):** aligned output schema to uniform `data.items` + `data.count` (matching `AGENTS.md` §2).
- **A7 (`audit`):** omitted ~2 KB raw `accoreconsole.exe` `stdoutTail` on clean 0-error passes unless `--verbose` is passed (~60% smaller envelopes in `batch`).
- **A8 (`docs/SPEC-DESIGN.md`):** added copy-pasteable JSON examples for `abnt-title-block` and `laser-plate` and documented the `stripTag:` auto-prefix rule.

## [0.1.0] - 2026-11-28

### Added
- **3-Ring Execution Architecture (44 verbs total)** in `.NET Framework 4.8` (`x64`, `Newtonsoft.Json` only, zero Autodesk DLLs):
  - **Ring 0 (pure offline):** `version`, `env`, `help` (layered contract generating `docs/VERBS.md` and `AGENTS.md`), `sessions`, `where`, `kb`, plus pure managed ASCII DXF engine (`dxf-info`, `dxf-layers`, `dxf-blocks`, `dxf-entities`, `dxf-attrs`, `dxf-audit`, `dxf-set-attr`, `dxf-set-layer`, `dxf-create`) and declarative spec inspection (`spec-check`, `spec-show`, `spec-set`).
  - **Ring 1B (headless `accoreconsole.exe`):** `convert`, `purge`, `audit`, `plot-pdf`, `console-run`, `batch` (with `@sandbox` & `$ref:ID.PATH`), and `build` (`abnt-title-block`, `laser-plate`, `plc-terminal-strip`, `custom` -> audited AC1027 DXF + optional native DWG & vector PDF).
  - **Ring 1A (live late-bound COM via ROT):** `info`, `doctor`, `sandbox`, `open`, `activate`, `close`, `save`, `layers`, `blocks`, `entities`, `attrs`, `xrefs`, `layouts`, `sysvar`, `api-probe`, `set-attr`, `set-layer`, `draw`, `insert-block` serialized by `Global\AutoCadCli.Ring1`, persistent hexadecimal DWG `Handle` (`HandleToObject`), `StartUndoMark`/`EndUndoMark`, dry-run default, `workspace/policy.json`, and `active-changed` guard.
- **Commercial Edition & Zero-UAC Lifecycle:** RSA-3072 `CommercialLicense` (`cad.lic`, 14-day trial activation v1 + 1-day offline grace, 100% offline perpetual), `cad-kb1` sealed knowledge base (`KnowledgeBase`), `pack.ps1`, `license-issue.ps1`, `docs-scrub-check.py`, `init.ps1`, `cad-init.ps1`, `sync-agents.ps1`, `cad-update.ps1`, `install-from-zip.ps1` (UTF-8 BOM), `uninstall.ps1`, `support.ps1` (redacted by default), `gen-verbs-site.py`, and `docs/comercial/` (`EULA.md` v2026-11.1 + LGPD).
- **Live Verification on AutoCAD 2027 (`R26.0`, `26.0s LMS Tech`, `accoreconsole.exe X.156.0.0`):** all 9 sections of `docs/COM-QUIRKS.md` verified live; Ring-1A COM and Ring-1B CoreConsole smoke suites passed with `scripts/hash.ps1` confirming originals byte-identical.
