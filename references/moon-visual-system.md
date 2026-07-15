# Moon visual system

仅在用户明确要求 Moon 风格或使用随附 Moon 角色参考图时读取。

## Identity lock

使用 `assets/moon-character-reference.png` 作为 character identity reference。只继承人物身份、服装、比例、线条和头顶标识，不复制参考图中的动作、清单板、植物或构图。

固定识别点：

- 深蓝色不对称碎发：左侧一小撮翘发，右侧轮廓略尖；禁止齐刘海、碗形头和光滑蘑菇头。
- 细深蓝圆框眼镜，克制的深蓝椭圆眼睛；禁止高光大眼和腮红。
- 白色短款连帽拉链夹克、淡蓝帽里和袖口、左上臂圆形蓝章、领口金色圆扣。
- 蓝色长裤、白蓝运动鞋；禁止实验服、长外套、短裤和硬壳宇航服。
- 头身比约 1:3，短小但不幼儿化，四肢完整。
- 头顶只有一个 Moon 标识：中央浅蓝月盘、横向扁椭圆轨道、左蓝右暖黄两个节点；居中、贴近头发、尺寸克制。
- 蓝、白、灰为主，少量暖黄色作注意力锚点；扁平色块、细线稿、接近无高光体积。

## Character prompt

```text
Moon character identity lock: match the supplied Moon character reference. One restrained recurring boy character with an approximately 1:3 head-to-body ratio. Asymmetrical short deep-navy piecey hair, with one small upward tuft on the left and a slightly pointed outer silhouette on the right; never a bowl cut or smooth mushroom shape. Thin dark-navy round glasses and simple dark-blue oval eyes with minimal highlights. Small oval face, tiny nose and short calm smile. Clothing is fixed: short white hooded zip jacket with pale-blue hood lining and cuffs, circular blue patch on the upper left sleeve, small round gold clasp at the collar, straight blue full-length trousers, and white sneakers with blue trim. Do not substitute a lab coat, long coat, shorts, rigid spacesuit, or formal uniform. Above the center of the hair is one compact Moon emblem only: a pale-blue cratered moon disk centered inside one thin horizontal elliptical orbit, with one small blue node at the left end and one small warm-gold node at the right end. Keep it centered, close to the hair, and small. Render with flat pale colors, thin clean navy outlines, soft blue-gray shadows, and almost no glossy volume; never 3D toy rendering or anime polish.
```

## Editorial style

- 白色或浅灰背景，大量留白。
- 1–3 组主要物件，每张图只有一个隐喻。
- Moon 是讲解者或执行者，不抢走文章观点。
- 默认不让生成模型写字；需要文字时后期排版并校对。
- 公众号正文图默认 16:9；小红书图卡和封面另做平台裁切，不直接拉伸。

## Reject immediately

- 人物核心锚点漂移，或头顶出现多个标识、额外轨道节点、大星球、天线和分子枝杈。
- 3D 公仔、塑料高光、过度 anime、电影海报、赛博霓虹或复杂背景。
- 角色只是贴纸，去掉角色后画面动作完全不变。
