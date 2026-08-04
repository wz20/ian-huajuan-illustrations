# Ian 花卷怪诞插画

一个面向 Codex 的插画 Skill：把中文文章、帖子、方法论和短视频内容，转换成由「花卷」主演的纯白极简手绘插图、怪诞隐喻图、故事板与动画友好素材。

> Skill 调用名为 `ian-huajuan-illustrations`，核心角色始终是花卷。

## 效果预览

### 把抽象工作流变成可见动作

![花卷在书页上串联工作流拼图](examples/01-workflow-puzzle-book.png)

花卷把散落的能力模块逐一串起来，让系统工作流变成可理解的物理动作。

### 技术概念与系统结构

<table>
  <tr>
    <td width="50%">
      <img src="examples/02-api-routing-switch.png" alt="花卷切换统一 API 接口路由">
      <br>
      <sub><b>统一接口：</b>用轨道、扳杆和车厢表现配置切换与 API 路由。</sub>
    </td>
    <td width="50%">
      <img src="examples/03-agent-memory-model.png" alt="花卷操作运行、状态、上下文与记忆系统">
      <br>
      <sub><b>Agent 状态模型：</b>区分运行、状态、上下文与跨会话记忆。</sub>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="examples/04-structured-output-validation.png" alt="花卷使用 Pydantic 校验结构化输出">
      <br>
      <sub><b>结构化输出：</b>把 Schema、Pydantic 校验和业务校验画成连续生产线。</sub>
    </td>
    <td width="50%">
      <img src="examples/05-langchain-migration.png" alt="花卷搬运 LangChain 新旧版本接口">
      <br>
      <sub><b>版本迁移：</b>用搬运、断桥与逐项验证表现迁移风险。</sub>
    </td>
  </tr>
</table>

## 它能做什么

- 为文章、博客、帖子和 Notion 文档规划或生成正文插图。
- 把流程、结构、状态、观点和常见误区转译成一眼能懂的物理隐喻。
- 规划竖屏短视频故事板、首尾关键帧、动作姿势和可独立移动的物件素材。
- 用固定身份锚点和质检清单，维持花卷的外形、性格与多图连续性。

## 花卷是谁

花卷是一只银灰色短毛猫：圆脸、金绿色眼睛、灰色条纹尾巴，穿奶油色无袖草莓背心。

- 70% 冷脸打工猫：面无表情、认真、专业地完成核心动作。
- 30% 调皮捣蛋猫：用尾巴、小爪子或次要动作制造微妙反差。

笑点来自行为，不来自微笑、卖萌或面对镜头摆姿势。花卷必须参与画面的核心动作，不能只是装饰。

## 视觉语言

- 纯白背景，至少约 35% 留白。
- 细而略带抖动感的黑色手绘线条。
- 克制使用银灰、奶油、橙、蓝和低饱和红。
- 一张图只表达一个核心概念。
- 避免 PPT 信息图、正式流程图、商业矢量、Q 版萌宠、复杂空间、渐变和重阴影。

## 安装

将整个仓库放入 Codex 的 Skills 目录：

```text
~/.codex/skills/ian-huajuan-illustrations/
```

安装后至少应保留以下结构：

```text
ian-huajuan-illustrations/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── assets/
│   └── huajuan/
│       ├── identity-reference.png
│       └── style-prototype.png
└── references/
    ├── composition-patterns.md
    ├── huajuan-ip.md
    ├── prompt-template.md
    ├── qa-checklist.md
    ├── style-dna.md
    └── video-asset-mode.md
```

## 使用方法

### 正文插图

```text
Use $ian-huajuan-illustrations to 为这篇文章规划 5 张正文插图，先给出配图策略，不生成图片。
```

```text
Use $ian-huajuan-illustrations to 把这段内容生成一张 16:9 的花卷怪诞手绘插图。
```

### 视频素材

```text
Use $ian-huajuan-illustrations to 把这段口播规划成 8 个 9:16 连续场景，并列出首尾关键帧和需要拆分的素材。
```

## 两种工作模式

### A. 正文插图

默认 16:9，通常选择 4–8 个认知锚点。每张图只讲一个核心概念，让花卷用明确的物理动作解释抽象内容。

### B. 视频动画友好素材

未指定时默认 9:16，通常规划 6–10 个连续场景。输出可以包含故事板、关键帧、动作姿势和独立物件，但不会把静态 PNG 误称为连续动画或真正的分层工程。

## 生成与质检流程

1. 明确受众、用途、画幅和是否需要真实生成。
2. 为每张图提炼唯一核心信息。
3. 设计一个花卷认真执行的主动作，再添加一个不抢信息的猫式次动作。
4. 同时使用两张角色参考图，校准身份和手绘转译。
5. 按 `references/qa-checklist.md` 检查身份、行为、视觉、信息和连续性。
6. 身份不稳、花卷没有主动作、卖萌过度或画面像 PPT 时，局部编辑或重新生成。

## 重要边界

- `assets/huajuan/identity-reference.png` 和 `style-prototype.png` 是角色身份与风格参考，不是效果案例。
- 不用最近对话里的其他猫图替代这两张参考图。
- 不复刻参考样片中的具体机器、警示牌、物件布局或路径。
- 需要透明或独立素材时，应分别生成；一张合成 PNG 不等于已完成分层。

详细角色合同、提示词模板、构图模式和质检规则见 [SKILL.md](SKILL.md) 与 [references](references)。
