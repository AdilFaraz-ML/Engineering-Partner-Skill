# Engineering Partner: A Claude Code skill

A Claude Code skill that makes Claude work like a senior engineer on your team. Before it writes code, it asks about the project and lets you pick an approach. It keeps the project docs up to date as it works and does only what you have switched on.

## The problem it solves

Left alone, an AI coding assistant tends to:

- **Start coding before it understands the goal**, so you get rework.
- **Write more code than the task needs**, adding abstractions, config and boilerplate you didn't ask for.
- **Use outdated APIs** from its training data instead of the current library version.
- **Miss security basics**, such as hardcoded secrets, unvalidated input or leaked stack traces.
- **Leave no record**, so bugs, decisions and features are lost when the chat ends.
- **Spend tokens on extras** like diagrams, reviews and CI setup whether you need them or not.

This skill fixes each of those with a fixed workflow and a feature menu you control.

## What it does

### 1. Feature menu, chosen per project

When a project starts, Claude shows the features below and turns on only the ones you confirm. Your choices are recorded in the project docs.

| ID  | Feature                                       | Default |
| --- | --------------------------------------------- | ------- |
| F1  | Discuss first, then build                     | On      |
| F2  | Docs suite (only the docs that apply)         | On      |
| F3  | Docs that update as work happens              | On      |
| F4  | Choose how docs are handled in git            | Off     |
| F5  | Check the latest official docs and versions   | On      |
| F6  | Minimal-code mode                             | On      |
| F7  | Security baseline                             | On      |
| F8  | Review similar open-source projects           | Off     |
| F9  | Interactive 3D architecture view              | Off     |
| F10 | Test and QA strategy                          | Off     |
| F11 | CI/CD and deployment setup                    | Off     |
| F12 | 2D diagrams (architecture, ERD, sequence)     | Off     |
| F13 | Feature summary docs                          | Off     |

Features marked **Off** are off by default to save tokens. You can turn on any of them.

### 2. A five-phase workflow

1. **Discover:** ask focused questions about the goal, users, scale and constraints.
2. **Propose:** give 1–3 strategies with trade-offs and a recommendation.
3. **Build:** implement only the chosen strategy, then run tests, lint and build.
4. **Document:** update the docs suite.
5. **Report:** say what changed, what was checked and what risks are open.

### 3. A standard docs suite

Up to 15 numbered docs:

| #  | Doc                           | #  | Doc                            |
| -- | ----------------------------- | -- | ------------------------------ |
| 1  | `1_PRD.md`                    | 9  | `9_SETUP.md`                   |
| 2  | `2_DESIGN.md`                 | 10 | `10_FEATURE_DEVELOPMENT.md`    |
| 3  | `3_ARCHITECTURE.md`           | 11 | `11_AUTHENTICATION_SECURITY.md`|
| 4  | `4_DATABASE.md`               | 12 | `12_MCP_CONNECTION.md`         |
| 5  | `5_API.md`                    | 13 | `13_INTEGRATIONS.md`           |
| 6  | `6_AGENTS.md`                 | 14 | `14_TESTING_QA.md`             |
| 7  | `7_README.md`                 | 15 | `15_DEBUGGING.md`              |
| 8  | `8_PROJECT_IMPLEMENTATION.md` |    |                                |

Claude creates only the docs that apply. For each skipped doc it adds one `N/A` line with the reason, so nothing is left as an empty placeholder.

### 4. Docs that update as work happens

- **Bugs**, in `15_DEBUGGING.md`: symptom, root cause, impact, fix and prevention.
- **Features**, in `10_FEATURE_DEVELOPMENT.md`: what it does, how it was built, alternatives rejected, impact and files changed.
- **Decisions**, in `3_ARCHITECTURE.md`: what was chosen and why.

### 5. Safeguards

- Checks current official docs, lockfiles and known vulnerabilities before using a library, and pins versions.
- Applies a security baseline in any language: input validation, no hardcoded secrets, least privilege, safe error handling, and auth on every protected action.
- Never pushes to a remote without permission and never writes secrets into docs.
- Works with any language or framework. It reads the repository to find the stack instead of assuming one.
- Where the skill and a project's own `CLAUDE.md` or `AGENTS.md` conflict, the project's file wins.

## Install

Copy the skill into your Claude Code skills folder:

```bash
mkdir -p ~/.claude/skills/engineering-partner
cp SKILL.md ~/.claude/skills/engineering-partner/SKILL.md
```

To share it with your team through one repository instead, put it in that repository at:

```text
.claude/skills/engineering-partner/SKILL.md
```

## Use

In any project, type:

```text
/engineering-partner
```

Or ask Claude in plain words to use the engineering-partner skill on the project. Claude first shows the feature menu, then starts the Discover phase.

## Files

| File        | Purpose                                          |
| ----------- | ------------------------------------------------ |
| `SKILL.md`  | The skill itself (frontmatter plus instructions) |
| `README.md` | This file                                        |
