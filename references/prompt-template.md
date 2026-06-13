# 生图提示词模板

每张图单独生成。根据正文内容替换变量，不要把多张图拼在一起。

## ⚠️ 重要：参考图机制

本 Skill 使用 IP 参考图保持角色一致性。每次生成时，必须把 `assets/ip-reference.png` 作为 image reference 传入图像生成工具的 `image` 参数（image-to-image 模式）。

在 prompt 中**必须**明确包含以下参考图说明（这是本 Skill 相对 Ian 原版最关键的变化）：

```text
A character design reference image is provided as input. The reference shows 
the IP character (a small purple octopus with green cross-star eyes and gray 
headphones) from four angles: front view, 3/4 side view, back view, and 
accessory-removed view (the octopus holding the headphones off its ears).

CRITICAL CONSISTENCY RULES:
1. The new illustration's character must visually resemble the reference — 
   same purple body, same neon-green suction cups on tentacle tips, same 
   green blush, same large green eyes with four-pointed star highlights, 
   same gray over-ear headphones.
2. The character is free to take any pose, perform any action, wear any 
   additional scene-appropriate items.
3. Do NOT preserve the reference image's exact scale — size the character 
   according to what the scene needs to express. The character can be 
   small, medium, or large relative to the composition.
4. Do NOT replicate the reference image's composition. Invent a fresh 
   visual metaphor for this specific article.
```

## 完整 prompt 模板

```text
Generate one standalone 16:9 horizontal Chinese article illustration.

Visual DNA:
Pure white background. Minimalist watercolor hand-drawn sketch style with 
slightly wobbly pen lines, soft pencil and watercolor texture, subtle color 
gradients allowed (especially purple). Lots of empty white space. Sparse 
red/orange/blue handwritten Chinese annotations. Clean, slightly dreamy, 
product-sketch feeling. No gradients on background, no shadows, no paper 
texture, no commercial vector style, no PPT infographic look, no cute mascot 
poster, no children illustration, no heavy black outlines.

Recurring IP character required:
A character design reference image is provided as input. The reference shows 
the IP character (a small purple octopus with green cross-star eyes and gray 
headphones) from four angles: front view, 3/4 side view, back view, and 
accessory-removed view (the octopus holding the headphones off its ears).

CRITICAL CONSISTENCY RULES:
1. The new illustration's character must visually resemble the reference — 
   same purple body, same neon-green suction cups on tentacle tips, same 
   green blush, same large green eyes with four-pointed star highlights, 
   same gray over-ear headphones.
2. The character is free to take any pose, perform any action, wear any 
   additional scene-appropriate items.
3. Do NOT preserve the reference image's exact scale — size the character 
   according to what the scene needs to express. The character can be 
   small, medium, or large relative to the composition.
4. Do NOT replicate the reference image's composition. Invent a fresh 
   visual metaphor for this specific article.

The octopus must perform the core conceptual action, not decorate the scene. 
Make the octopus focused, deadpan, slightly bizarre, not cute.

Theme:
{正文配图主题}

Structure type:
{结构类型：Workflow / 系统局部 / 前后对比 / 角色状态 / 概念隐喻 / 方法分层 / 地图路线 / 小漫画分镜}

Core idea:
{这张图要表达的核心意思}

Composition:
{具体画面：小章鱼在哪里、正在做什么、主要物件是什么、信息如何流动}

Reader experience:
{读者第一眼应该产生的瞬间体感。例如：
"一秒看懂荒诞 → 好笑 → 然后心里咯噔一下"
"先觉得画面静谧 → 然后注意到细节 → 意识到这是失败"
"左右对比一眼分出两个情绪的差别"
"画面怪诞但直觉上成立"}

Suggested elements:
{元素1} / {元素2} / {元素3} / {元素4}

Chinese handwritten labels:
{标注词1} / {标注词2} / {标注词3} / {标注词4} / {可选标注词5}

Color use:
Black for main line art. Purple for the octopus body (subtle gradient 
allowed). Neon green for suction cups, blush, and four-pointed star 
highlights. Orange for main flow/path/arrows. Red only for key 
warnings/results. Blue only for secondary notes or feedback/system state.

Constraints:
One image explains only one core structure. Keep the main subject around 
40%-60% of the canvas. Preserve at least 35% blank white space. Use at most 
5-8 short handwritten Chinese labels. Do not write a title in the top-left 
corner. Do not write the structure type on the image. Do not make it a 
formal diagram, course slide, or dense explainer. Do not copy prior 
examples or reuse known case compositions unless explicitly requested; 
invent a fresh visual metaphor for this specific article. It should be 
clear but not instructional, interesting but not childish, slightly dreamy 
but clean.
```

## 图像编辑提示

去掉左上角标题：

```text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" 
and its underline from the top-left corner. Fill that area with the same 
clean white background, matching the surrounding blank paper. Preserve 
everything else exactly: characters, labels, paths, line style, composition, 
aspect ratio, and image quality. Do not add any new text or objects.
```

增强动作主体性：

```text
Regenerate this illustration with the same core meaning and simple layout, 
but make the octopus more central to the conceptual action. The octopus 
should be doing the strange work that explains the idea, not standing 
beside the diagram. Keep it clean, sparse, watercolor, and not cute.
```

补回 IP 细节（如果章鱼变了）：

```text
Regenerate this illustration with strong reference to the provided IP 
design sheet. The character's eyes MUST show bright neon green four-pointed 
star highlights (signature detail). The body MUST be soft purple with 
subtle gradient. The headphones (gray over-ear) MUST be visible. Tentacle 
tips MUST be neon green. Keep the rest of the composition and labels the 
same.
```

去掉水彩感跑成硬黑线条（如果需要回退）：

```text
Regenerate this illustration with a softer watercolor hand-drawn feel. 
Avoid heavy black outlines around the octopus and main objects. Let colors 
have subtle gradients. Keep the line style wobbly and pencil-like, not 
vector-perfect.
```