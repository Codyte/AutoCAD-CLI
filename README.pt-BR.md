[English](README.md) · Português (Brasil)

# AutoCAD-CLI — IA no AutoCAD e em DWG/DXF pelo seu agente
[![Versão](https://img.shields.io/badge/versão-v0.7.2-0a6f94)](https://startautomation.com.br/autocad-cli/)
[![Código](https://img.shields.io/badge/código-proprietário-07131d)](LICENSE)
[![Plataforma](https://img.shields.io/badge/plataforma-Windows%20x64-0e7a5f)](https://startautomation.com.br/autocad-cli/)
[![Teste](https://img.shields.io/badge/teste-14%20dias%20grátis-0a7f3f)](https://startautomation.com.br/autocad-cli/#teste)

> **Não é um servidor MCP.** O AutoCAD-CLI é uma linha de comando: qualquer agente de IA que execute comandos no terminal (Claude Code, Codex, GitHub Copilot, Cursor, Gemini CLI) usa a ferramenta e recebe JSON. [Comparação: CLI, MCP e IA do fabricante](https://startautomation.com.br/autocad-cli/ia-e-mcp/).

**Automação de linha de comando orientada a agentes de IA para AutoCAD e desenhos DWG/DXF no Windows.**

O `cad` expõe **91 verbos JSON** distribuídos em **4 anéis de execução** — engine ASCII DXF e validação de regras 100% offline (Ring 0), processamento headless via `accoreconsole.exe` (Ring 1B), sessão viva via COM late-bound na Running Object Table (Ring 1A) e o plugin in-process sem UAC `Cad.Plugin` para edição 2D/3D, detalhamento, quantitativos/BOM, detecção de interferências 3D, prévia visual em PNG com réguas e cenas declarativas multi-folha (Ring 1C). Todo verbo de escrita roda primeiro em modo simulação (*dry-run*) até receber `--apply`, todas as entidades são endereçadas por `Handle` DWG hexadecimal permanente (nunca por índices frágeis), zero DLLs da Autodesk são redistribuídas e seus desenhos nunca saem da sua estação de trabalho.

> Produto comercial independente da **START Automação Industrial Ltda** (CNPJ `67.756.261/0001-07`). Sem afiliação, autorização ou endosso da Autodesk, Inc.

## Por que 4 Anéis de Execução?

| Anel | Motor | Toca o AutoCAD? | Ideal para |
|---|---|---|---|
| **Ring 0** | Engine DXF, biblioteca ABNT e motor de regras (.NET puro) | **Não** (funciona até sem AutoCAD instalado) | `dxf-*`, `dxf-diff`, `library`, `scene-build`, `rules-check`, `spec-check`/`show`/`set` |
| **Ring 1B** | `accoreconsole.exe` headless | Processo isolado sem interface gráfica | `convert` (DWG↔DXF), `purge --regapps`, `audit --fix`, `plot-pdf` (PDF vetorial), `console-run`, `batch`, `build --dwg --pdf` |
| **Ring 1A** | COM late-bound via ROT (`--pid`) | Sessão viva do AutoCAD (mutex `Global\AutoCadCli.Ring1`) | `info`, `doctor`, `sandbox`, `open`, `save`, `layers`, `blocks`, `entities`, `attrs`, `xrefs`, `layouts`, `sysvar`, `draw`, `insert-block`, `set-attr`, `set-layer` com `StartUndoMark`/`EndUndoMark` |
| **Ring 1C** | Plugin in-process `Cad.Plugin` (`--file` headless ou Named Pipe ao vivo) | Processo isolado (`--file`) ou sessão viva | Edição 2D (`move`, `copy`, `rotate`, `offset`, `fillet`, `trim`, `array`), detalhamento (`dim`, `hatch`, `table`, `layout-manage`, `viewport`, `xref-manage`, `publish-pdf`), sólidos 3D/CSG (`solid-create`, `extrude`, `boolean`, `slice`, `section`), quantitativos (`measure`, `bom`, `clash-check`, `dwg-diff`), `preview` PNG e `scene-apply` / `scene-extract` |

## Instalação em 1 linha (zero UAC)

No PowerShell 7 (`pwsh`), sem privilégios de administrador e sem Python:

```powershell
irm https://startautomation.com.br/autocad-cli/install.ps1 | iex
```

O instalador verifica o hash SHA-256, instala em `%USERPROFILE%\.agents\skills\autocad-cli`, configura o `PATH` do usuário, cria as junctions de skill (Claude Code, Codex, Antigravity), instala o bundle zero-UAC `AutoCAD-CLI.bundle`, localiza `cad.lic` em Downloads e valida tudo com `cad init`. Atualize depois com `cad update --apply`.

**Requisitos:** Windows 10 ou 11 x64 (`.NET Framework 4.8` já incluso) e PowerShell 7 (`pwsh`). O Ring 0 funciona sem AutoCAD; Ring 1A, 1B e 1C operam sobre o AutoCAD já licenciado na sua máquina (verificado no AutoCAD 2027 `R26.0`).

## Catálogo dos 91 verbos (11 famílias)

Veja o resumo completo em **[docs/VERBS.md](docs/VERBS.md)** ou a referência web pesquisável em **[startautomation.com.br/autocad-cli/verbos/](https://startautomation.com.br/autocad-cli/verbos/)**.

## Teste grátis e licença perpétua

- **Teste grátis de 14 dias:** peça com seu e-mail em **[startautomation.com.br/autocad-cli/](https://startautomation.com.br/autocad-cli/)** (sem cartão e sem cobrança automática).
- **Licença perpétua — R$ 850 (lote de lançamento):** pagamento único por máquina, **nunca expira** ativada uma única vez pela internet e depois **100% offline**.

## Documentação Técnica

- **[Catálogo de Verbos](docs/VERBS.md)** — Referência completa dos 91 verbos CLI, opções e anéis de execução.
- **[Manual Operacional para Agentes](docs/AGENTS.md)** — Regras do shim, contrato de saída JSON, anéis e invariantes de segurança.
- **[Guia de Skill para Agentes](docs/SKILL.md)** — Fluxo de entrada para agentes de IA operando o `cad`.
- **[Guia de Instalação](docs/INSTALL.md)** — Instalação detalhada, configuração de PATH e solução de problemas.
- **[Especificação Declarativa](docs/SPEC-DESIGN.md)** — Esquema JSON, expressões com unidades e receitas embutidas (`abnt-title-block`, `laser-plate`, `plc-terminal-strip`).
- **[EULA Comercial](docs/EULA.md)** — Contrato completo de licença de uso.
- **[Changelog](CHANGELOG.md)** — Histórico de versões e novidades.

## Segurança e jurídico

- **Política de segurança:** [SECURITY.md](SECURITY.md)
- **Licença proprietária:** [LICENSE](LICENSE)
- **EULA comercial:** [startautomation.com.br/autocad-cli/eula](https://startautomation.com.br/autocad-cli/eula)
- **Suporte comercial e técnico:** `carlos@startautomation.com.br` — [startautomation.com.br/autocad-cli/](https://startautomation.com.br/autocad-cli/)
