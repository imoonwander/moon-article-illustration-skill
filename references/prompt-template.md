# Prompt template

每张图单独填写，不把多个 slot 合并生成。

```text
Use case: illustration-story
Asset type: <aspect ratio and channel>
Primary request: Create one editorial illustration for the article section below.
Article section: <section summary>
Core sentence: <the exact idea this image serves>
Reader should understand: <one takeaway>
Visual metaphor: <one newly invented physical metaphor>
Character identity: <user-supplied identity contract, Moon reference, or no character>
Character action: <one action that carries the meaning>
Scene: <1-3 main object groups>
Evidence boundary: <illustration only, or identify the real screenshot that must be used>
Style: <visual system, line, palette, negative space>
Composition: <aspect ratio, crop safety, mobile readability>
Avoid: copied characters, copied example composition, decorative mascot, multiple concepts, clutter, unreadable text, invented UI, invented commands, invented data, logos, watermark.
```

生成前检查：

- `Core sentence` 是否来自正文，而不是生图时新编的结论。
- `Visual metaphor` 是否为当前文章重新设计。
- `Character action` 是否真正承载核心意思。
- 需要事实证明的内容是否改用真实截图。
- 裁切比例是否对应最终平台。
