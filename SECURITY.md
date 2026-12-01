# Security Policy

## Scope

This repository (`Codyte/AutoCAD-CLI`) is the **public showcase and documentation repository** for
**AutoCAD-CLI**, a proprietary commercial product by **START Automação Industrial Ltda**
(CNPJ `67.756.261/0001-07`). Source code is private and is not hosted here.

This policy covers security issues affecting:

- Public documentation and distribution links published in this repository;
- The commercial AutoCAD-CLI Windows x64 binary package (`cad.exe`, `scripts/cad.ps1`, installers,
  and update mechanisms);
- License verification and the trial-only activation endpoint at `startautomation.com.br`.

## Trust Boundaries

The following behaviors are explicit security and safety boundaries in AutoCAD-CLI. Any verified
bypass of these boundaries is treated as a security vulnerability:

1. **Dry-run default on every write verb:** No write verb may mutate an open DWG or write a file on
   disk unless `--apply` is explicitly passed.
2. **Sandbox and `workspace/policy.json` enforcement:** Write verbs with `--apply` must refuse targets
   outside `workspace/` (and configured `writable` paths) unless `--confirm` is explicitly passed.
   Any path under a `readOnly` folder in `workspace/policy.json` must be refused unconditionally —
   even with `--confirm` and even in dry-run mode (`read-only-path`).
3. **ROT same-user / same-elevation boundary:** Ring 1A attaches exclusively through the Windows
   Running Object Table (ROT) under the caller's own user session and elevation level, never elevating
   privileges and never spawning hidden sessions via `CreateObject`.
4. **Command and script injection:** Untrusted paths, attribute values, or options passed through
   `cad.exe`, `scripts/cad.ps1`, `accoreconsole.exe` `.scr`/AutoLISP wrappers, `batch`, or the
   install/update scripts must not allow shell or command injection.
5. **Clean packaging guarantee:** Shipped commercial archives must never contain Autodesk binaries,
   ObjectARX/Interop DLLs, private signing keys (`<InverseQ>`), or unredacted internal data.
6. **Offline perpetual license promise & minimal trial payload:**
   - A **paid perpetual `cad.lic`** must **never** make any network call at any point in its life.
   - A **14-day free trial `cad.lic`** makes at most **one** HTTPS `POST` call on first run to
     `https://startautomation.com.br/autocad-cli/activate` with strictly four JSON fields:
     ```json
     { "v": 1, "machineId": "0123456789ABCDEF", "serial": "<grant serial>", "nonce": "<32 hex>" }
     ```
     No DWG/DXF filename, drawing content, local path, Windows username, or hostname may ever be
     transmitted. Any unexpected network call or extra payload field is a security bug.

## Out of Scope

- Vulnerabilities inside AutoCAD itself or other Autodesk software (report directly to Autodesk).
- Intentional destructive edits performed by an authorized local user who explicitly passes
  `--apply --confirm` on a writable path.
- Trial abuse relying on provisioning a fresh VM with a new verified corporate email address,
  or on restoring old local clock records (documented design tradeoff to run offline after activation).

## Reporting a Vulnerability

Please do **not** open a public GitHub issue for security vulnerabilities. Report privately via either:

- **GitHub Security Advisories:** [https://github.com/Codyte/AutoCAD-CLI/security/advisories/new](https://github.com/Codyte/AutoCAD-CLI/security/advisories/new)
- **Email:** `carlos@startautomation.com.br`

Please include:
- AutoCAD-CLI version (`cad version`), Windows version, and AutoCAD version (if applicable);
- Minimal steps to reproduce;
- Expected vs. observed behavior.

Do **not** attach proprietary client CAD drawings. Use minimal synthetic DXF files or a redacted
diagnostic bundle generated with `pwsh scripts/support.ps1 -Apply`.

We aim to acknowledge security reports within **2 business days** and coordinate remediation before
any public disclosure.
