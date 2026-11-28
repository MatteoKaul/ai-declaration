# AI Declaration

**English** · [Deutsch](README.de.md)

README badges for disclosing how AI contributed to a GitHub project’s code.

| Badge | When to use it |
| --- | --- |
| [![Fully AI Coded](docs/ai/badges/capsule/signal/fully-ai-coded.svg)](AI_DECLARATION.md#fully-ai-coded)\* | AI directly wrote a significant part of the project code. |
| [![AI Code Present](docs/ai/badges/capsule/signal/ai-code-present.svg)](AI_DECLARATION.md#ai-code-present)\* | AI helped investigate issues and directly implemented code fixes. |
| [![No AI Content](docs/ai/badges/capsule/signal/no-ai-content.svg)](AI_DECLARATION.md#no-ai-content)\* | Humans wrote and changed all project code. AI may have provided advice or review. |

\* This badge was generated with AI, including the No AI Content variant. The badge itself is excluded from the project code classification.

## Badge gallery

### Panel

Wide display with three status dots.

| Palette | Fully AI Coded | AI Code Present | No AI Content |
| --- | --- | --- | --- |
| Neon | [![Fully AI Coded](docs/ai/badges/fully-ai-coded.svg)](AI_DECLARATION.md#fully-ai-coded) | [![AI Code Present](docs/ai/badges/ai-code-present.svg)](AI_DECLARATION.md#ai-code-present) | [![No AI Content](docs/ai/badges/no-ai-content.svg)](AI_DECLARATION.md#no-ai-content) |
| Signal | [![Fully AI Coded](docs/ai/badges/panel/signal/fully-ai-coded.svg)](AI_DECLARATION.md#fully-ai-coded) | [![AI Code Present](docs/ai/badges/panel/signal/ai-code-present.svg)](AI_DECLARATION.md#ai-code-present) | [![No AI Content](docs/ai/badges/panel/signal/no-ai-content.svg)](AI_DECLARATION.md#no-ai-content) |
| Pastel | [![Fully AI Coded](docs/ai/badges/panel/pastell/fully-ai-coded.svg)](AI_DECLARATION.md#fully-ai-coded) | [![AI Code Present](docs/ai/badges/panel/pastell/ai-code-present.svg)](AI_DECLARATION.md#ai-code-present) | [![No AI Content](docs/ai/badges/panel/pastell/no-ai-content.svg)](AI_DECLARATION.md#no-ai-content) |

### Capsule

Compact, rounded display with three status bars.

| Palette | Fully AI Coded | AI Code Present | No AI Content |
| --- | --- | --- | --- |
| Neon | [![Fully AI Coded](docs/ai/badges/capsule/neon/fully-ai-coded.svg)](AI_DECLARATION.md#fully-ai-coded) | [![AI Code Present](docs/ai/badges/capsule/neon/ai-code-present.svg)](AI_DECLARATION.md#ai-code-present) | [![No AI Content](docs/ai/badges/capsule/neon/no-ai-content.svg)](AI_DECLARATION.md#no-ai-content) |
| Signal | [![Fully AI Coded](docs/ai/badges/capsule/signal/fully-ai-coded.svg)](AI_DECLARATION.md#fully-ai-coded) | [![AI Code Present](docs/ai/badges/capsule/signal/ai-code-present.svg)](AI_DECLARATION.md#ai-code-present) | [![No AI Content](docs/ai/badges/capsule/signal/no-ai-content.svg)](AI_DECLARATION.md#no-ai-content) |
| Pastel | [![Fully AI Coded](docs/ai/badges/capsule/pastell/fully-ai-coded.svg)](AI_DECLARATION.md#fully-ai-coded) | [![AI Code Present](docs/ai/badges/capsule/pastell/ai-code-present.svg)](AI_DECLARATION.md#ai-code-present) | [![No AI Content](docs/ai/badges/capsule/pastell/no-ai-content.svg)](AI_DECLARATION.md#no-ai-content) |

### Matrix

Two-line display with a 3×3 status grid.

| Palette | Fully AI Coded | AI Code Present | No AI Content |
| --- | --- | --- | --- |
| Neon | [![Fully AI Coded](docs/ai/badges/matrix/neon/fully-ai-coded.svg)](AI_DECLARATION.md#fully-ai-coded) | [![AI Code Present](docs/ai/badges/matrix/neon/ai-code-present.svg)](AI_DECLARATION.md#ai-code-present) | [![No AI Content](docs/ai/badges/matrix/neon/no-ai-content.svg)](AI_DECLARATION.md#no-ai-content) |
| Signal | [![Fully AI Coded](docs/ai/badges/matrix/signal/fully-ai-coded.svg)](AI_DECLARATION.md#fully-ai-coded) | [![AI Code Present](docs/ai/badges/matrix/signal/ai-code-present.svg)](AI_DECLARATION.md#ai-code-present) | [![No AI Content](docs/ai/badges/matrix/signal/no-ai-content.svg)](AI_DECLARATION.md#no-ai-content) |
| Pastel | [![Fully AI Coded](docs/ai/badges/matrix/pastell/fully-ai-coded.svg)](AI_DECLARATION.md#fully-ai-coded) | [![AI Code Present](docs/ai/badges/matrix/pastell/ai-code-present.svg)](AI_DECLARATION.md#ai-code-present) | [![No AI Content](docs/ai/badges/matrix/pastell/no-ai-content.svg)](AI_DECLARATION.md#no-ai-content) |

## Use in other repositories

Once the badges and declaration are published on GitHub, copy the matching badge line and the asterisk note into your project README. The SVG and its explanation are linked from this repository.

```markdown
[![Fully AI Coded](https://raw.githubusercontent.com/MatteoKaul/ai-declaration/main/docs/ai/badges/capsule/signal/fully-ai-coded.svg)](https://github.com/MatteoKaul/ai-declaration/blob/main/AI_DECLARATION.md#fully-ai-coded)\*
[![AI Code Present](https://raw.githubusercontent.com/MatteoKaul/ai-declaration/main/docs/ai/badges/capsule/signal/ai-code-present.svg)](https://github.com/MatteoKaul/ai-declaration/blob/main/AI_DECLARATION.md#ai-code-present)\*
[![No AI Content](https://raw.githubusercontent.com/MatteoKaul/ai-declaration/main/docs/ai/badges/capsule/signal/no-ai-content.svg)](https://github.com/MatteoKaul/ai-declaration/blob/main/AI_DECLARATION.md#no-ai-content)\*

\* This badge was generated with AI, including the No AI Content variant. The badge itself is excluded from the project code classification.
```

The examples use Capsule in Signal. For a different design, use its image path from the gallery. Each status links to the same definition across designs.

If none of the labels fits, describe the AI use in the project README. You can also list affected components or explain how AI contributed to graphics or documentation.

## Agent guide

The [agent implementation guide](AGENTS.md) covers how to select, embed, and verify a badge.

## Repository structure

```text
.
├── README.md
├── README.de.md
├── AI_DECLARATION.md
├── AI_DECLARATION.de.md
├── AGENTS.md
├── LICENSE
└── docs/
    └── ai/
        └── badges/
            ├── fully-ai-coded.svg
            ├── ai-code-present.svg
            ├── no-ai-content.svg
            ├── panel/       # signal, pastell
            ├── capsule/     # neon, signal, pastell
            └── matrix/      # neon, signal, pastell
```
