# Moon Article Illustration Skill

[English](README.md) | [简体中文](README.zh-CN.md)

Turn an article into a small, coherent, evidence-safe illustration set. This Skill reads the argument first, selects a few cognitive anchors, then plans or generates images that can be traced back to specific parts of the article.

![Demo cover: scattered notes become a compact knowledge map](examples/knowledge-loop/output/01-cover.png)

## Why this exists

Image models produce pictures. This Skill adds the editorial reasoning that connects each picture to the article:

- choose the sections where an image improves understanding;
- keep one cognitive action per image;
- make a recurring character perform that action as part of the explanation;
- keep real screenshots, commands, data, and results separate from explanatory illustrations;
- record source, status, prompt, use, and QA for every approved asset.

It can return a shot list only, generate a complete 3–5 image set, edit an existing image, or audit a group of article illustrations.

## Demo: saved notes → working knowledge

The included demo starts with a short article whose core claim is:

> Saved notes become useful only after they are compressed, retrieved, and applied to a new problem.

The Skill turns that claim into three visual beats:

| Slot | Cognitive action | Visual metaphor | Status |
| --- | --- | --- | --- |
| Cover | Collection becomes a mental map | Loose cards pass through a funnel into connected nodes | Approved |
| Method | Capture, compress, retrieve | Three distinct workstations | Approved |
| Transfer | Memory is used on a new problem | A recalled tile completes a bridge | Approved |

### 1. Collection becomes a knowledge map

![Moon sorts scattered notes into a connected knowledge map](examples/knowledge-loop/output/01-cover.png)

### 2. Compress before retrieval

![A three-step capture, compression, and retrieval loop](examples/knowledge-loop/output/02-method.png)

### 3. Test by transferring the idea

![A retrieved knowledge tile completes a bridge to a new problem](examples/knowledge-loop/output/03-transfer.png)

Read the complete [demo article](examples/knowledge-loop/article.md) and the [shot list, prompts, provenance, and QA record](examples/knowledge-loop/plan.md).

## Install

### Codex

```bash
git clone https://github.com/imoonwander/moon-article-illustration-skill.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/moon-article-illustration-skill"
```

### Claude Code

```bash
git clone https://github.com/imoonwander/moon-article-illustration-skill.git \
  "$HOME/.claude/skills/moon-article-illustration-skill"
```

Restart the agent after installation so it can discover the Skill.

## Use

Ask for planning only:

```text
Use $moon-article-illustration-skill to read this article and produce a 3-image shot list. Return planning output only; image generation mode is off.
```

Generate a set:

```text
Use $moon-article-illustration-skill to create a cover and three section illustrations for this article. Keep the set consistent and mark every asset as approved, candidate, or rejected.
```

Audit existing images:

```text
Use $moon-article-illustration-skill to audit these article images for topic drift, invented evidence, mobile readability, and character consistency.
```

By default, the Skill uses a generic or object-led visual metaphor. The bundled Moon character is used only when you explicitly ask for Moon style. You can also provide your own character reference and identity contract.

## Workflow

```text
Read article
  → state the core claim
  → find cognitive anchors
  → separate evidence from illustration
  → write a 3–5 image shot list
  → generate one direction-setting image
  → generate images one by one
  → run content, fact, originality, and visual QA
  → save prompts, provenance, status, and final assets
```

The default output is:

```text
assets/<article-slug>-illustrations/
├── plan.md
├── 01-cover-v01.png
├── 02-<section>-v01.png
└── 03-<section>-v01.png
```

## Evidence boundary

This Skill assigns every asset an explicit evidence type and presentation standard.

- Real UI, commands, metrics, and outputs must come from real screenshots or real artifacts.
- Explanatory illustrations use an editorial visual language clearly distinct from terminals, product screens, and captured results.
- Plans, candidates, and future capabilities retain their actual status in captions and manifests.
- Public screenshots must be checked for private paths, accounts, secrets, and notifications.

## Repository structure

```text
.
├── SKILL.md                 # Agent workflow
├── agents/openai.yaml       # Codex UI metadata
├── assets/                  # Optional Moon identity reference
├── references/              # Prompt, QA, originality, and examples
└── examples/knowledge-loop/ # Reproducible README demo
```

## Origin and originality

The article-first method was informed by Ian's open-source [Ian Xiaohei Illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations), licensed under MIT. This repository independently implements the workflow with a different character system, visual language, evidence boundary, asset provenance, content lock, and multi-platform QA.

Generation references come from the Moon identity pack and article-specific metaphors. Xiaohei's character, samples, compositions, colors, and line style remain attribution sources only. See [Origins and originality](references/origins-and-originality.md).

## Project hypothesis

The working hypothesis is that a reviewable illustration workflow gives creators consistent, traceable results. The first validation target is simple: three independent users can turn a real article into a traceable image plan using only the repository instructions.

## License

[MIT](LICENSE)
