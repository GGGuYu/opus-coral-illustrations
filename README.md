# 🐙 Opus Coral Illustrations — 紫绿小章鱼正文配图 Skill

为中文文章生成 **水彩手绘、紫绿小章鱼 IP 风格** 的 16:9 正文配图。

> 把文章里的判断、流程、结构、状态或隐喻，变成一张水彩手绘、清爽、有梦幻感、可读但不说明书的白底解释图。

## 视觉风格

| 特征 | 描述 |
|---|---|
| **背景** | 纯白，大量留白（≥35%） |
| **画风** | 水彩手绘，铅笔水彩笔触，柔和渐变，避免硬黑描边 |
| **IP 角色** | **紫绿小章鱼** — 紫色圆润身体 + 荧光绿触手尖端 + 绿色十字星眼睛 + 灰色耳机 |
| **配色** | 紫色（身体）+ 荧光绿（触手/十字星/腮红）+ 黑色（线稿）+ 少量红橙（路径/批注） |
| **中文标注** | 2–8 字短批注，手写感，最多 5–8 处 |
| **构图** | 一张图只讲一个核心结构/动作/隐喻 |

## IP 形象参考

![紫绿小章鱼四视图](assets/ip-reference.png)

紫绿小章鱼 IP 四视图：**正面** / **3/4 侧面** / **背面** / **摘下耳机**。
每次生成配图时，这张图作为 image reference 传入，确保章鱼在不同场景中视觉一致。

## 目录结构

```
opus-coral-illustrations/
├── SKILL.md                 ← 入口：工作流、规则、参考图机制
├── agents/
│   └── openai.yaml          ← Agent 接口配置
├── assets/
│   └── ip-reference.png     ← 紫绿小章鱼 IP 四视图（唯一参考图）
├── references/
│   ├── style-dna.md         ← 风格 DNA、配色、禁忌
│   ├── octopus-ip.md        ← IP 形象、性格、章鱼专属动作库
│   ├── composition-patterns.md ← 结构类型、原创隐喻法、反复刻规则
│   ├── prompt-template.md   ← 单张生图提示词模板（含 Reader experience 字段）
│   └── qa-checklist.md      ← 生成后检查与迭代规则
└── examples/
    ├── prompts.md            ← 用户口令样板（quick start）
    └── images/               ← 范例图片库（积累中）
        └── README.md
```

## 核心创新（相对 Ian Xiaohei Illustrations）

本 Skill fork 自 [Ian Xiaohei Illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations)（MIT），核心改造：

- **IP 替换**：小黑 → 紫绿小章鱼（含专属动作库：多手并行/缠绕勒紧/喷墨消失等）
- **画风调整**：硬黑线条 + 纯色填充 → 水彩手绘 + 柔和渐变
- **参考图机制**：通过 `assets/ip-reference.png` 四视图 + image-to-image 模式保持角色跨画面一致性
- **prompt 工程增强**：新增 `Reader experience` 字段，引导模型关注读者体感
- **认知锚点池**：先列全文锚点再选图，避免遗漏深层锚点

## 快速使用

```text
Use $opus-coral-illustrations 把下面这篇文章生成 4 张紫绿小章鱼水彩正文配图。
要求：16:9 横版、纯白背景、水彩手绘、章鱼承担核心动作、少量中文手写批注。

<粘贴文章>
```

更多用法见 [examples/prompts.md](examples/prompts.md)。

## 工作原理

```mermaid
flowchart LR
    A[用户文章] --> B[认知锚点池]
    B --> C[4-8 张 shot list]
    C --> D[每张选结构类型 + 造隐喻]
    D --> E[写 prompt + 传参考图]
    E --> F[image-gen 生成]
    F --> G[QA 检查]
    G --> H{通过?}
    H -->|是| I[交付 + 可选归档范例]
    H -->|否| E
```

1. **消化正文** → 列出所有候选认知锚点，合并去重
2. **出 shot list** → 每张图指定主题、结构类型、小章鱼动作、中文标注
3. **生成** → 每张单独调用图像生成，传 `assets/ip-reference.png` 作为参考图
4. **检查** → 对照 QA checklist 检查 IP 一致性、留白、非 PPT 感等
5. **迭代** → 不合格则重生成或局部编辑

## 适合什么

- 中文文章、博客、Newsletter 的正文配图
- 知识型内容、方法论、工作流、AI 工具使用教程
- 想把抽象概念画成具体隐喻的场景
- 需要一种比 PPT 信息图更轻、更怪、有个人识别度的配图风格

## 不适合什么

- ❌ 商业插画、品牌 KV、精致扁平插画
- ❌ 传统 PPT 信息图、复杂架构图、流程图
- ❌ 儿童卡通、可爱 IP、表情包风格
- ❌ 大段文字型信息图或课程课件
- ❌ 需要严格可编辑矢量源文件

## License

MIT — fork 自 [Ian Xiaohei Illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) © helloianneo
