# PM OS

## 1. Project Name & One-Line Pitch
**PM OS** is a repository-based product-management operating system that gives coding assistants reusable PM context, skills, specialist reviewers, routines, and decision governance.

## 2. Core Architecture & Components
- Hub instructions and import chain: `CLAUDE.md`, `SOUL.md`
- Copilot instructions: `.github/copilot-instructions.md`
- Product context placeholders: `context-library/*.md`
- PM frameworks: `skills/*/SKILL-*.md`
- Reviewer personas: `sub-agents/*.md`
- Recurring routines: `routines/*.md`
- Quality hooks: `hooks/*.md`
- Decision and workflow templates: `templates/*`, `decision-log/*`
- Claude/Copilot adapters: `.claude/`, `.github/instructions/`

```mermaid
flowchart LR
  User --> Hub[CLAUDE or Copilot Instructions]
  Hub --> Context[Context Library]
  Hub --> Skills[PM Skill Frameworks]
  Hub --> Reviewers[Specialist Reviewer Personas]
  Hub --> Routines[Recurring PM Routines]
  Reviewers --> Output[Decision/PRD/Launch Artifact]
  Routines --> Output
  Output --> DecisionLog[Decision Log]
```

## 3. Security Controls & Threat Model
Security-related controls are prompt/document governance only: advisory PRD and context-freshness hooks, legal/privacy reviewer, and risk-monitor persona. There is no runtime agent, credential handling, policy enforcement, audit logging, or tool sandbox. The repo includes placeholders and explicitly warns that context must be filled in.

## 4. Working Demo / Run Steps
Open the repository in Claude Code or VS Code Copilot Agent Mode, fill `context-library/*.md`, then use triggers such as `/write-prd`, `/roadmap`, or `/review-prd` as documented in `README.md`. No executable demo or test suite is provided.

## 5. Design Trade-offs, Gaps & Limitations
Frameworks are Markdown/YAML-style prompt and persona definitions, not services. Hooks are advisory by default. External MCP integrations are described but no MCP server implementation is included. Context quality is highly dependent on manual updates.

## 6. Enterprise Roadmap
Add versioned policy bundles, signed skill provenance, role-based context access, secrets isolation, tool-level approval, immutable decision/audit trails, telemetry, automated context freshness enforcement, and managed multi-team governance.

## 7. Resume-Ready Bullets
- Designed a repository-native PM operating system connecting context, reusable frameworks, specialist reviews, and recurring routines.
- Defined quality gates and decision-log workflows to improve PM artifact consistency across Claude and GitHub Copilot.
- Established a modular multi-agent prompt architecture with explicit evidence and governance boundaries.
