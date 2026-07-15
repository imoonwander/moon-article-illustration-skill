---
name: moon-article-illustration-skill
description: 为文章、帖子、博客、公众号、小红书和知识型内容规划或生成成套正文配图、封面与 imagegen prompts；支持只做 shot list、直接生图、编辑现有图片、审核一组配图，以及使用 Moon 角色参考或用户提供的自有角色视觉系统。先理解文章和认知锚点，再设计视觉隐喻；要求角色承担核心动作、真实截图不被示意图冒充、每张图可追溯到正文。用户说“给文章配图”“生成文章插图”“先做分镜”“用固定 IP 做配图”“检查这组文章图片”时使用。
---

# Moon Article Illustration

把文章中的关键认知动作变成一组可发布、可追溯的插图。先理解文章，再决定哪里值得画；不要把生图当成给段落加装饰。

## 意图路由

| 用户意图 | 动作 | 默认结果 |
| --- | --- | --- |
| 分析哪里需要配图 | 只做规划 | shot list + prompts，不调用生图 |
| 生成一组文章配图 | 规划后逐张生成 | 3–5 张图片 + plan |
| 为一个概念生成一张图 | 提炼一个认知动作 | 单张 prompt 或图片 |
| 编辑已有图片 | 先检查来源与目标 | 保留无关区域的局部修改 |
| 审核一组文章图片 | 跑质量门 | 逐张通过/返工/删除结论 |

用户明确要求生成或编辑时直接执行；只说“分析、规划、分镜”时不要生图。

## 开始前

1. 读取完整文章、草稿、截图文字或用户给出的主题。
2. 如果同目录存在 `<slug>.article.yaml`，读取中心判断、锁状态、事实表与资产顺序；不存在时不要阻塞，直接在 `plan.md` 记录等价信息。
3. 正文未锁定或仍在大改时，只输出分镜草案；用户明确接受返工成本时才生成候选图。
4. 选择视觉身份：
   - 用户提供自有角色参考和视觉合同：优先使用用户资产。
   - 用户要求 Moon 风格：读取 [Moon 视觉系统](references/moon-visual-system.md) 并使用 `assets/moon-character-reference.png`。
   - 没有固定角色：用无角色或通用物件隐喻，不临时发明品牌 IP。

## 工作流

1. 用一句话写出文章中心判断。
2. 找出认知转折、流程结构、关键判断和只适合文字的段落；不要平均配图。
3. 选择 3–5 个视觉节点。短内容可为 1–3 张，长文通常不超过 7 张。
4. 每张图只保留一个认知动作，并写清对应正文、读者要理解什么、视觉隐喻和用途。
5. 先列证据型素材：真实界面、命令、数据和结果必须使用真实截图或真实产物。
6. 为其余节点重新发明隐喻；不要复刻任何外部案例的角色、物件关系、构图、线条或配色。
7. 需要生图时先生成一张定调图，通过人物与构图 QA 后再逐张生成；不要把多张图拼进一张生成。
8. 按 [质量门](references/qa-checklist.md) 逐张检查，不合格先改 prompt 或局部编辑。
9. 保存 plan、prompts、原始生成文件和批准资产；报告每张图用途、路径与状态。

## Shot list 输出

先输出：

```markdown
| Slot | Article section | Core sentence | Reader should understand | Visual metaphor | Evidence or illustration | Use |
| --- | --- | --- | --- | --- | --- | --- |
```

再按 [Prompt 模板](references/prompt-template.md) 输出每张图的完整 prompt。

可参考 [通用分镜示例](references/example-shot-list.md) 的结构，但要为当前文章重新选节点和隐喻。

## 资产与来源

默认输出到用户工作区内的：

```text
assets/<article-slug>-illustrations/
├── plan.md
├── 01-cover-v01.png
└── 02-<slot>-v01.png
```

如果当前项目已有资产目录或 manifest 约定，遵循项目约定。不得硬编码作者机器路径。

`plan.md` 至少记录：Source、Article Claim、Illustration Beats、Prompts、Generated Assets、QA、Next Revision。存在 article manifest 时，再写回资产用途、状态、来源类型和发布顺序。

每张批准资产记录：

- 类型：`illustration`、`real-screenshot` 或 `source-example`。
- 来源：`generated`、`real-run`、`user-provided` 或 `fetched-public`。
- 状态：`candidate`、`approved` 或 `rejected`。
- 外部素材的作者、链接、许可证和用途。
- 真实截图对应的命令或产物与捕获时间（可公开前先脱敏）。

## 铁律

- 不存在的界面、命令、输出和数据不能画成真实发生过。
- 示例图只能用于低频校准，不能成为默认图像参考；除非用户明确要求合法复刻，否则不复制构图。
- 固定角色必须参与认知动作，不能只站在角落当 Logo。
- 一张图只解释一个结构；手机宽度下仍要看得懂。
- 图片必须能指回正文里的具体一句或一段，答不出来就删。
- 公开使用外部示例时保留归因；来源边界见 [来源与原创说明](references/origins-and-originality.md)。

## 交付

报告：

- 生成或规划了几张。
- 每张对应哪一段、解决什么理解问题。
- 保存路径和批准状态。
- 哪些使用真实证据，哪些是解释性插图。
- 哪些仍需用户确认、裁切或平台适配。
