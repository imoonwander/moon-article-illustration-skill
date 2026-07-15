# Moon 文章配图 Skill

[English](README.md) | [简体中文](README.zh-CN.md)

把一篇文章变成一组数量克制、风格一致、事实边界清楚的配图。这个 Skill 会先理解文章判断，再选择少量认知锚点，最后规划或生成能指回具体正文的图片。

![Demo 封面：把散乱收藏变成知识地图](examples/knowledge-loop/output/01-cover.png)

## 为什么做这个 Skill

生图模型负责生成图片。这个 Skill 提供编辑判断，把每张图片连接到文章：

- 选择能够提升理解效率的配图位置；
- 一张图只承载一个认知动作；
- 固定角色通过具体动作参与解释；
- 把真实截图、命令、数据、结果和解释性插图严格分开；
- 为每张批准资产记录来源、状态、prompt、用途和 QA。

它可以只返回 shot list，也可以生成一套 3–5 张配图、编辑已有图片，或者审核一组文章配图。

## Demo：收藏笔记 → 可用知识

仓库内的最小 demo 从一篇短文开始，中心判断是：

> 收藏的笔记只有经过压缩、提取，并被应用到新问题上，才会变成可用知识。

Skill 把这个判断转换成三个视觉节点：

| 位置 | 认知动作 | 视觉隐喻 | 状态 |
| --- | --- | --- | --- |
| 封面 | 收藏变成知识地图 | 散乱卡片经过漏斗，变成相连节点 | Approved |
| 方法 | 捕获、压缩、提取 | 三个相互独立的工作台 | Approved |
| 迁移 | 记忆被用于新问题 | 被提取的知识块补上一座桥 | Approved |

### 1. 收藏形成知识地图

![Moon 把散乱笔记整理成相连的知识地图](examples/knowledge-loop/output/01-cover.png)

### 2. 先压缩，再提取

![捕获、压缩、提取的三步循环](examples/knowledge-loop/output/02-method.png)

### 3. 用迁移检验知识

![被提取的知识块连接到一个新问题](examples/knowledge-loop/output/03-transfer.png)

可以继续查看完整的 [Demo 文章](examples/knowledge-loop/article.zh-CN.md)，以及 [shot list、prompts、来源和 QA 记录](examples/knowledge-loop/plan.md)。

## 安装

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

安装后重启 agent，使其重新发现 Skill。

## 使用方式

只做配图规划：

```text
使用 $moon-article-illustration-skill 阅读这篇文章，输出 3 张图的 shot list。本次只返回规划结果，生图模式关闭。
```

生成整套图片：

```text
使用 $moon-article-illustration-skill 为这篇文章生成一张封面和三张正文配图，保持整套一致，并把每张资产标为 approved、candidate 或 rejected。
```

审核现有图片：

```text
使用 $moon-article-illustration-skill 检查这组文章配图的跑题、伪造证据、移动端可读性和人物一致性问题。
```

默认情况下，Skill 会使用通用人物或物件隐喻。只有明确要求 Moon 风格时，才使用仓库附带的 Moon 角色参考。你也可以提供自己的角色参考图和 identity contract。

## 工作流

```text
读取文章
  → 写出中心判断
  → 找认知锚点
  → 区分证据与插图
  → 输出 3–5 张 shot list
  → 先生成一张定调图
  → 逐张生成
  → 经过内容、事实、原创和视觉 QA
  → 保存 prompts、来源、状态和最终资产
```

默认输出目录：

```text
assets/<article-slug>-illustrations/
├── plan.md
├── 01-cover-v01.png
├── 02-<section>-v01.png
└── 03-<section>-v01.png
```

## 事实边界

这个 Skill 为每项资产指定明确的证据类型和呈现标准。

- 真实 UI、命令、指标和运行结果必须来自真实截图或真实产物。
- 解释性插图使用清晰的编辑视觉语言，与终端、产品界面和截取结果保持明显区分。
- 计划、候选和未来能力在图注与 manifest 中保留真实状态。
- 公开截图必须检查私人路径、账号、密钥和通知信息。

## 仓库结构

```text
.
├── SKILL.md                 # Agent 工作流
├── agents/openai.yaml       # Codex UI 元数据
├── assets/                  # 可选的 Moon 人物参考
├── references/              # Prompt、QA、原创边界和示例
└── examples/knowledge-loop/ # README 中的可复现 demo
```

## 方法来源与原创边界

文章优先的方法研究参考了 Ian 的开源项目 [Ian Xiaohei Illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations)，原项目使用 MIT License。本仓库独立实现了角色系统、视觉语言、事实边界、资产来源记录、Content Lock 和多平台 QA。

生图参考来自 Moon 人物资产包和当前文章重新设计的视觉隐喻。小黑角色、原项目样图、具体构图、色彩系统和线条风格仅承担方法归因作用。详细说明见 [来源与原创边界](references/origins-and-originality.md)。

## 项目假设

当前假设是：一套可以审查和复用的配图流程，能够帮助创作者稳定获得可追溯结果。第一阶段的验证标准很简单：三位独立用户只使用仓库说明，就能把一篇真实文章转换成可追溯的配图计划。

## 许可证

[MIT](LICENSE)
