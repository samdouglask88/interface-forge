# Interface Forge

[![License Apache-2.0](assets/apache-2.0.svg)](LICENSE) · [Português do Brasil](README.pt-BR.md)

Interface Forge is a collection of Markdown skills for coding agents that work on digital interfaces. Its flagship, **Design Pro 2.0**, guides the work from art direction and UX decisions through implementation, browser inspection, and critique.

## Design Pro 2.0

Design Pro routes each request to the relevant guides for art direction, composition, typography, color, UX, design systems, data visualization, motion, accessibility, responsive design, engineering, and security. It distinguishes a full redesign from a focused fix and turns visual feedback into concrete changes.

For a full interface or significant redesign, the method covers eight phases.

1. Understand the audience, context, brand, and primary task.
2. Diagnose the existing interface or the constraints of a new one.
3. Define the art direction before writing code.
4. For significant redesigns, compare at least three visually distinct concepts using the same content.
5. Implement the selected direction while preserving business rules, permissions, and contracts.
6. Inspect the rendered interface across desktop, laptop, tablet, and phone sizes.
7. Critique the result against the brief and, when available, the previous interface.
8. Refine and recheck the affected scenarios.

The [weighted rubric](design-pro/references/visual-critique.md) uses nine criteria and requires observable evidence. Critical accessibility, security, or functional issues block approval.

## Installation

From an extracted copy of Interface Forge on Windows, run the following in PowerShell at the project root.

```powershell
$skillRoot = Join-Path $env:USERPROFILE '.agents\skills'
$destination = Join-Path $skillRoot 'design-pro'
if (Test-Path -LiteralPath $destination) {
    throw 'Design Pro already exists. Back it up and move it outside the skills directory before installing.'
}
New-Item -ItemType Directory -Force -Path $skillRoot | Out-Null
Copy-Item -LiteralPath '.\design-pro' -Destination $skillRoot -Recurse
```

Start a new Codex session and invoke `$design-pro`. If the skill list is stale, restart Codex. Keep the `references/` folder next to `SKILL.md`. The skill files require no package installation.

**Verified compatibility.** Design Pro 2.0 was exercised on Windows with Codex CLI 0.171.0 using explicit invocation and local guide reads. The four pilots produced text responses. Automatic selection, browser output, other agents, and other platforms were outside the pilot. See the [evaluation notes in Portuguese](evaluations/design-pro.md).

## Example prompts

- “Use `$design-pro` to redesign our payment reconciliation queue. Compare three concepts before implementation.”
- “Use `$design-pro` to define the visual direction for a printmaking workshop landing page.”
- “Use `$design-pro` to review this registration flow for lost input and unclear feedback. Review only.”

## Repository layout

| Path | Role |
|---|---|
| [design-pro/SKILL.md](design-pro/SKILL.md) | Entry point, routing, and design workflow |
| [design-pro/references/](design-pro/references/) | 16 guides loaded according to the task |
| [motion-pro/](motion-pro/) | Motion and interaction guidance |
| [code-guardian/](code-guardian/) | Static review for security, privacy, and maintainability |
| [skill-manager/](skill-manager/) | Inventory and review of local skills |
| [evaluations/](evaluations/) | Reproducible briefs and pilot results |

The skill guides are written in Brazilian Portuguese.

## Authorship, license, and contributions

Sam Douglas Francisco dos Santos is the author and copyright holder of the original Interface Forge contributions (2026). The four skills are available under the [Apache License 2.0](LICENSE) (`Apache-2.0`). See the [NOTICE](NOTICE) for source credits.

Contributions to the guides, translations, and evaluation cases are welcome. Read the [contribution guide](CONTRIBUTING.md), [code of conduct](CODE_OF_CONDUCT.md), and [security policy](SECURITY.md). See the [changelog](CHANGELOG.md) for the evolution from Design Pro 1.0 to 2.0.
