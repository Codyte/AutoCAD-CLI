<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L18     771B  AutoCAD-CLI commercial edition: installation runbook for the AI agent -->
<!--   L29     1.2K  Rules -->
<!--   L49     626B  1. Location -->
<!--   L65     767B  2. Unblock the download -->
<!--   L80     795B  3. Prerequisites -->
<!--   L96     721B  4. Diagnose (read-only) -->
<!--   L115    330B  5. Install -->
<!--   L129    1.7K  6. License -->
<!--   L163    430B  7. Verify the installation -->
<!--   L173    547B  8. Smoke test -->
<!--   L189    517B  9. Agent discovery and finish -->
<!--   L202    248B  10. Update -->
<!--   L211    706B  11. Uninstall -->
<!-- ======================= END NAV INDEX ======================= -->

# AutoCAD-CLI commercial edition: installation runbook for the AI agent

You are the AI agent on the buyer's machine. Run this runbook top to bottom. **Do every step that
works. Stop only at a step that needs a human or fails, say exactly what is needed, and resume from
that step when it is done.** Never ask the user to do something you can run yourself.

**Zero-friction user-space install:** AutoCAD-CLI requires **zero UAC / administrator elevation**,
**zero scheduled tasks**, **zero registry whitelist**, and **no Python**. A **single x64 binary** provides
Ring 0 (pure offline DXF, works even without AutoCAD installed), Ring 1B (headless `accoreconsole.exe`),
and Ring 1A (live late-bound COM over the Running Object Table against the user's licensed AutoCAD).

## Rules

- **Converge, do not track.** Every step has a *done when* check. Run the check first; if it holds,
  skip the step. After any interruption, restart at step 1: finished steps cost one command each.
- Reply to the user in their language. Keep commands, paths and error text verbatim.
- Do not install third-party software (such as `pwsh`) without telling the user first and getting a yes.
- Never open production CAD files or run `--apply` on client originals during installation.
- Never edit, patch, rename, or re-sign `cad.exe`, `Cad.Core.dll`, `cad.build.json`, or `cad.lic`.
  A refused file means a wrong package or license: report it, do not work around it.
- Run `cad` only through the shim (`scripts\cad.ps1`, `scripts\cad.exe`, or `cad` on User PATH),
  never `runtime\cad.exe` directly.
- Never run the CLI elevated (As Administrator) when AutoCAD runs as a standard user: Windows isolates
  the Running Object Table (ROT) by elevation level, causing `no-session`.
- Report problems to the vendor (step 9), never to any public issue tracker.

**Vendor:** START Automação Industrial Ltda, `carlos@startautomation.com.br`. "The vendor" below means
this address.

`$repo` below is the folder that contains this file.

## 1. Location

First, compare the zip's SHA-256 hash (`(Get-FileHash <zip> -Algorithm SHA256).Hash`) with the hash
provided by the vendor. If they differ, stop and tell the user the file is corrupt or not the original.

*Done when:* `$repo` is under `%USERPROFILE%\.agents\skills\autocad-cli`.

```powershell
$repo = '<folder holding this INSTALL.md>'
Test-Path "$repo\scripts\init.ps1"          # must be True
```

If the folder sits elsewhere (Downloads, Desktop), propose moving it to
`$HOME\.agents\skills\autocad-cli`, and move it only after the user agrees. Never overwrite an existing
folder of that name; ask first.

## 2. Unblock the download

**Installed with the one-line bootstrap?** `irm https://startautomation.com.br/autocad-cli/install.ps1 | iex`
already verified the hash, cleared the download mark on the zip, extracted to
`$HOME\.agents\skills\autocad-cli`, and ran step 5. Skip to step 4 to read the gates, then step 6.
The user double-clicked `install.cmd` instead? Same result (`scripts\install-from-zip.ps1`: copy to that
folder, unblock every file, run step 5).

If extracted manually from a browser download, clear `Zone.Identifier`:

```powershell
Get-ChildItem $repo -Recurse -File | Where-Object { Get-Item $_.FullName -Stream Zone.Identifier -ErrorAction SilentlyContinue } | Select-Object -First 3
Get-ChildItem $repo -Recurse -File | Unblock-File    # fix
```

## 3. Prerequisites

*Done when:* PowerShell 7 is available on 64-bit Windows 10/11.

```powershell
pwsh -NoProfile -Command '$PSVersionTable.PSVersion.Major'    # 7 or higher
Test-Path 'HKLM:\SOFTWARE\Autodesk\AutoCAD'                    # True when AutoCAD is installed (Ring 1A/1B)
```

- **Windows 10/11 x64** with **.NET Framework 4.8** (preinstalled on Windows 10 1903+ and Windows 11).
- **No `pwsh`:** offer `winget install --id Microsoft.PowerShell`. Needs the user's yes. Open a new shell
  after installation.
- **AutoCAD (Ring 1A / Ring 1B):** Ring 0 (`dxf-*`, `spec-*`, DXF `build`) works even with AutoCAD closed
  or uninstalled. Ring 1A (live ROT COM) and Ring 1B (`accoreconsole.exe`) drive the user's own licensed
  AutoCAD installation with zero Autodesk DLLs redistributed.

## 4. Diagnose (read-only)

```powershell
pwsh -NoProfile -File "$repo\scripts\init.ps1" -Check -Json
```

Read the JSON by field name: `ok`, `nextAction`, and the first `gates[]` entry with `applicable=true` and
`ok=false`. Exit 1 still prints valid JSON. This output contains no user name, host name, or drawing name,
so it is safe to share with the vendor.

When the user needs to send diagnostics to the vendor, run:

```powershell
pwsh -NoProfile -File "$repo\scripts\support.ps1" -Apply
```

Without `-Apply`, `support.ps1` only previews what it would collect. The diagnostic bundle is **redacted by
default** (`<user>`, `<machine>`, `<project>`). `-Raw` keeps original text. Nothing is transmitted automatically.

## 5. Install

*Done when:* `init.ps1 -Check -Json` returns `"ok": true`.

No UAC prompt will appear. Everything runs strictly in user space:

```powershell
pwsh -NoProfile -File "$repo\scripts\init.ps1"
# or:
& "$repo\scripts\cad.ps1" init
```

Run step 4 again to confirm `"ok": true`. `init` is idempotent and safe to re-run.

## 6. License

*Done when:* `cad version` reports `license.status` equal to `valid`.

- **14-day free trial (`cad.lic`):** requested at `https://startautomation.com.br/autocad-cli/` with a
  verified corporate email. The first gated verb activates it on this machine for **14 days**.
- **Perpetual license (`cad.lic`):** a paid license **never expires**; it activates online once, then needs no
  network. A self-activating perpetual grant binds on its one online activation
  (`license.activation: server`). Hardware replacement reissue is free up to twice per license year:
  email `license.machineId` from `cad version` to `carlos@startautomation.com.br`.

**A `machine=any` licence (trial or paid) is activated online once, then runs fully offline.** The install
or the first gated verb sends one HTTPS `POST` to `https://startautomation.com.br/autocad-cli/activate`:

```json
{ "v": 1, "machineId": "0123456789ABCDEF", "serial": "<licence serial>", "nonce": "<32 hex>", "board": "<16 hex>", "kind": "trial" }
```

`board` is a hash of the mainboard UUID and `kind` is `trial` or `perpetual`. That is the whole request: no
file name, path, user name, hostname or drawing/model content. The signed answer is stored in
`%LOCALAPPDATA%\cad-cli\activation.json`; while it is valid nothing else is sent. A trial asks again only if
its clock record is lost. Without one successful activation nothing runs. A licence issued for a listed
machine id never makes a network call.

Check status:

```powershell
& "$repo\scripts\cad.ps1" version
```

Place `cad.lic` unchanged in `$repo` (or set `CAD_LICENSE` to its full path).
- **Sealed Knowledge Base (`cad-kb1`):** `docs/COM-QUIRKS.md` and `docs/SPEC-DESIGN.md` are encrypted for
  licensed users. Read them locally with `cad kb <file>`.

## 7. Verify the installation

*Done when:* all three commands succeed and `cad version` shows `license.status: valid`.

```powershell
pwsh -NoProfile -File "$repo\scripts\init.ps1" -Check -Json     # "ok": true
& "$repo\scripts\cad.ps1" version                                # license.status: valid, verbs count
& "$repo\scripts\cad.ps1" env                                    # Ring 0: AutoCAD installs, accoreconsole.exe
```

## 8. Smoke test

Run Ring-0 offline DXF verification (requires no open AutoCAD):

```powershell
& "$repo\scripts\cad.ps1" dxf-create --out workspace/scratch/smoke.dxf --units mm --layers CUT,ETCH --apply
& "$repo\scripts\cad.ps1" dxf-audit --file workspace/scratch/smoke.dxf
```

If AutoCAD is installed and open (same user, same elevation level as this shell):

```powershell
& "$repo\scripts\cad.ps1" sessions    # Ring 0: lists live ROT session PID
& "$repo\scripts\cad.ps1" info        # Ring 1A: live AutoCAD version and open documents
```

## 9. Agent discovery and finish

- `cad init` creates non-destructive skill junctions in Claude Code, Codex and Antigravity skill roots.
- **Sync `AGENTS.md` into the user's CAD project folder**:

```powershell
cad init --project          # run inside the user's project folder (or: cad init --dir <path>)
```

- Deliver a concise final report to the user. For unresolved failures, run
  `pwsh -NoProfile -File "$repo\scripts\support.ps1" -Apply` and email the redacted bundle to
  `carlos@startautomation.com.br`.

## 10. Update

```powershell
cad update --check          # preview available version
cad update --apply          # verify SHA-256, update files, preserve cad.lic/workspace/proj
```

For offline stations: `cad update --file <path-to-zip> --apply`.

## 11. Uninstall

No terminal: double-click `uninstall.cmd` (next to `install.cmd`). It shows what will go, asks `S/N`, then runs the `-Apply` below. The folder and the license file stay, so `install.cmd` later finds the license in place.

```powershell
pwsh -NoProfile -File "$repo\scripts\uninstall.ps1"          # dry-run preview
pwsh -NoProfile -File "$repo\scripts\uninstall.ps1" -Apply   # user-space cleanup, zero UAC
```

Removes User `PATH` entry, `CAD_CLI_HOME`, skill junctions pointing here, and `workspace\telemetry.tsv`
(unless `-KeepLogs`). Preserves the installation folder, `cad.lic`, `proj/`, and the license clock
witnesses (`HKCU:\Software\cad-cli`, `%LOCALAPPDATA%\cad-cli\lastseen`).
