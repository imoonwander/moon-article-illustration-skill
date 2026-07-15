# Demo illustration plan

## Source

- Article: `article.md`
- Article claim: Saved notes become useful only after they are compressed, retrieved, and applied to a new problem.
- Visual identity: bundled Moon character reference, used for identity only.
- Asset type: explanatory illustration.
- Generator: built-in image generation tool.
- Generated: 2026-07-15.

## Illustration beats

| Slot | Article section | Core sentence | Reader should understand | Visual metaphor | Use |
| --- | --- | --- | --- | --- | --- |
| 01 | Opening | Storage is not knowledge. | Scattered notes must become a compact mental map. | Cards pass through a funnel into connected nodes. | README hero / cover |
| 02 | Method | A useful note survives capture, compression, and retrieval. | The workflow has three distinct checkpoints. | Three workstations: select, press, retrieve. | Method section |
| 03 | Test | Retrieval becomes knowledge when the idea transfers. | Knowledge must help solve a new problem. | A recalled tile completes a bridge. | Conclusion |

## Prompts

### 01 — Cover

```text
Create a 16:9 editorial illustration with no text. Show scattered pale note cards on the left. In the center, the Moon character actively selects a few cards and feeds them through a simple transparent funnel. On the right, the selected ideas become three compact blue nodes connected as a clear mental map. Match the supplied Moon reference for identity and outfit only; invent a new action and composition. Use a white background, pale blue-and-white flat color, thin navy outlines, generous negative space, and one small warm-gold accent. Explanatory illustration only: no UI, terminal, commands, metrics, logos, or real-output claims. Avoid clutter, 3D rendering, anime polish, generated text, and watermark.
```

### 02 — Method

```text
Create a 16:9 editorial illustration with no text. Arrange three workstations from left to right: select one card from a small stack; compress the selected card into one compact blue tile; retrieve the same tile from a closed pale memory box. Show the Moon character once, at the retrieval station, actively pulling out the tile. Match the supplied Moon reference for identity and outfit only. Use a white background, pale blue-and-white flat color, thin navy outlines, generous negative space, and tiny warm-gold accents. Explanatory illustration only: no UI, terminal, commands, metrics, labels, logos, or real-output claims. Avoid duplicate characters, clutter, 3D rendering, anime polish, generated text, and watermark.
```

### 03 — Transfer

```text
Create a 16:9 editorial illustration with no text. On the left, one compact blue knowledge tile emerges from a closed memory box. The Moon character carries it across a small gap and places it as the missing center piece in a three-part bridge. The completed bridge leads to a new connected node map on the right. Match the supplied Moon reference for identity and outfit only. Use a white background, pale blue-and-white flat color, thin navy outlines, generous negative space, and one small warm-gold accent. Explanatory illustration only: no UI, terminal, commands, metrics, labels, logos, or real-output claims. Avoid clutter, 3D rendering, anime polish, generated text, and watermark.
```

## Generated assets

| File | Source | Status | QA note |
| --- | --- | --- | --- |
| `output/01-cover.png` | generated | approved | The character performs the sorting action; the left-to-right transformation stays readable at README width. |
| `output/02-method.png` | generated | approved | The three checkpoints are distinct and contain no invented product interface. |
| `output/03-transfer.png` | generated | approved | The bridge metaphor carries the transfer claim; no evidence-like UI is present. |

## QA

- Content: each image maps to one specific paragraph and one cognitive action.
- Facts: all three images are explicitly explanatory illustrations; none represents real UI or measured output.
- Originality: prompts use the Moon identity reference only and invent new metaphors and compositions for this article.
- Visual: one character, one action, white background, consistent palette, mobile-safe silhouettes, and no generated text.
- Next revision: none required for this minimal README demo.
