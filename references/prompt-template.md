# 生图提示词模板

生成工具支持参考图时，同时传入：

```text
assets/huajuan/identity-reference.png
assets/huajuan/style-prototype.png
```

第一张负责身份，第二张负责手绘转译与性格。不要把参考样片的机器、警示牌和构图照搬到新内容。

## 正文单图模板

```text
Use case: Chinese editorial body illustration
Asset type: one standalone [画幅] illustration, not a poster and not a contact sheet.

Core idea:
[这张图唯一要解释的观点或关系]

Scene and composition:
[选择的物理隐喻、主体位置、留白和镜头距离]

Huajuan identity:
Use the supplied images as strict identity and style references. Preserve the same silver-gray short-haired cat, round face, golden-green eyes, striped gray tail, and cream sleeveless vest with small red strawberry motifs. The strawberry vest is mandatory.

Action and personality:
70% deadpan working cat: [花卷认真执行的主动作].
30% mischievous real-cat behavior: [尾巴/爪子的微小次动作].
Keep the face serious and blank. The joke comes from behavior, not smiling or posing.

Visual DNA:
Pure white background, at least 35% empty space, thin slightly wobbly black hand-drawn lines, restrained silver-gray and cream on Huajuan, sparse orange path, tiny blue feedback, red only for strawberry marks or one warning detail. Clean, strange, immediately understandable.

Text:
[默认 no title, no paragraph text, no labels / 必要时列出极短标注]

Constraints:
Huajuan performs the core conceptual action. Do not copy the composition or props from the style reference. No old black humanoid character, generic cute cat, chibi, children's-book style, commercial vector art, PPT infographic, formal flowchart, VOX paper collage, gradients, shadows, beige paper texture, complex room, UI screen, watermark, or extra animals.
```

## 多图一致性补充

在每张提示词中重复完整身份锚点，不使用“same as before”代替。保持：

- 同一银灰毛色、圆脸比例和金绿色眼睛。
- 同一草莓背心颜色、领口和图案密度。
- 同一冷脸表情区间。
- 相同线条粗细和点色比例。

每张图只改变动作、物件和构图，不改变花卷身份。

## 视频关键帧模板

在正文模板前追加：

```text
Use case: short-video animation-ready keyframe
Frame role: scene [编号] [首帧/尾帧/动作姿势/独立道具]
Aspect ratio: [默认 9:16 或项目规格]
Previous continuity anchor: [前一场保留下来的物件、姿势或橙色路径]
Required motion space: [镜头移动、角色动作或字幕需要的空白方向]
Layer intent: [本张只生成背景/花卷姿势/尾巴/前爪/道具中的哪一项]
```

如果需要透明或独立素材，每个部件单独生成一张干净图片，不声称一张合成 PNG 已经自动分层。

