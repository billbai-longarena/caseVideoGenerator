# 联合品牌推广视频工作流

本工作流用于两个品牌共同署名的产品推广、品牌故事或联合解决方案视频。它不是销售案例工作流：旁白使用“发现价值”的品牌故事叙事，不使用销售案例模型、`case_model.json`、`销售不复杂`栏目开场或悬念式销售认知线。

执行前读取：

```text
docs/knowledge-base/production-principles.md
docs/knowledge-base/brand-story-narration.md
docs/knowledge-base/narration.md
.agents/skills/produce-brand-story-video/SKILL.md
workflows/new-vertical-video.md       # 仅当明确要求 9:16
```

## 1. 输入合同

开始生产前必须确认：

- 两个品牌的正式名称、片中关系和各自承担的价值。
- 已获授权的两枚 Logo 原文件。优先保留 SVG；位图应为带透明通道的高分辨率 PNG。
- Logo 使用规范或品牌色来源。没有品牌手册时，只能在明确获准后从授权 Logo 提取项目私有色值。
- 事实材料、允许出现的产品名、人物和项目结果。
- 画布、平台、时长、CTA 和 Logo 常驻要求。

联合推广仍遵守“具体人物 + 具体事件”。用一个人在哪里、做了什么、得到什么结果来证明联合价值，不把整条片写成两个品牌的功能清单。

## 2. Logo 预检与项目化

Logo 是受控品牌资产，不是生图素材。原文件保持只读，不重绘、不描摹、不让图片模型生成，也不放入共享视觉池。

把本次使用的授权版本复制到项目私有目录，并改成稳定、无哈希的文件名：

```text
output/<project>/brand/brand-a.svg
output/<project>/brand/brand-b.png
```

预检至少包括：

```bash
file <logo-a> <logo-b>
xmllint --noout <logo-a.svg>             # SVG 时
sips -g pixelWidth -g pixelHeight <logo-b.png>  # macOS 位图检查
shasum -a 256 <logo-a> <logo-b>
```

检查标准：

- 文件能被解析，PNG 透明通道有效，SVG 的 `viewBox`/尺寸有效。
- 使用原始宽高比；渲染必须 `object-fit: contain`，禁止拉伸、裁切或压扁。
- 不把两枚 Logo 预先拼成一张新图。由 `coBrand` 组件统一排版和插入分隔符。
- Logo 周围保留安全留白。原文件自带异常大透明边距时，先取得品牌方许可再制作项目私有派生版本，并在审计文件记录变更。
- 不把客户 Logo、品牌字体或合作方原始素材提交到公共仓库。

项目同步由 `engine/scripts/sync_assets.sh` 完成。它会把项目 `brand/` 复制到本次独立渲染工作区，并在项目没有品牌目录时清理旧副本，防止跨项目串 Logo。

## 3. 标题与旁白

按 `brand-story-narration.md` 选择 2–3 分钟短片骨架或 4–7 分钟标准骨架，同时写 `title.txt` 与 `narration.txt`。

- 开头先给真实变化、结果或矛盾，不先解释两个品牌是谁。
- 正文逐步发现联合价值：人物遇到具体任务，使用联合方案，过程产生可观察变化，结果回到人的工作。
- 两个品牌都要有清晰且事实支持的角色，不把其中一个降成结尾贴 Logo。
- 产品名直接使用官方名称。除非来源材料明确支持，不用相邻平台、生态或渠道名称代替产品名。
- 不自动加入销售案例栏目开场、结尾和 `销售不复杂`字幕标签。

生成 TTS：

```bash
scripts/case-video tts output/<project> --gender female --single-voice --force
```

## 4. Schema-v2 分镜中的联合品牌声明

在 `storyboard_plan.json` 顶层声明两枚、且只能两枚 Logo：

```json
{
  "coBrand": {
    "logos": [
      {"src": "brand/brand-a.svg", "alt": "Brand A"},
      {"src": "brand/brand-b.png", "alt": "Brand B"}
    ],
    "separator": "×"
  }
}
```

约束：

- `src` 必须指向项目内 `brand/` 的相对路径，不引用 `input/`、共享目录或外部 URL。
- 两枚 Logo 的顺序由合作署名规范决定，不能在场景间调换。
- `CoBrandBug` 位于整条成片的顶层，默认从第 0 帧常驻到片尾，包括封面、转场和结尾。
- 竖屏默认使用移动画布安全区：右上角 Chrome 基线 `top: 310`、横向边距 `64`；不得与平台操作栏、封面标题或字幕碰撞。
- 横屏同样由共享组件负责定位，不在单个场景手写 Logo 图层。

## 5. 联合品牌视觉主题与图片 Prompt

项目可以从授权规范提取两个品牌的主色、辅助色和明度关系，写入项目私有 `visualTheme` 与 `image_prompts.json.stylePrefix`。公共引擎只保留通用的 `partner-co-brand-watercolor` 分支，不写入客户专属色值。

项目 Prompt 模板：

```text
Bright editorial watercolor and gouache illustration, <CANVAS_COMPOSITION>,
dominant <BRAND_A_PRIMARY> and <BRAND_A_SECONDARY> palette with
<BRAND_B_ACCENT> highlights, high-key lighting, light and airy tonality,
cream paper visible throughout, crisp dark-light separation, generous negative
space, broad translucent washes, clean flat shapes, light dry-brush edges,
modern business magazine style, clear foreground subject and semi-abstract
low-detail background, optimistic atmosphere, no deep dark background, no
heavy shadows, no large dark areas, not photorealistic, no logos, no brand
marks, no readable text, no numerals, no letters, no watermark, no detailed
faces, no UI screenshot, no source-document screenshot.
```

每张图再追加具体场景 Prompt。Logo、产品字标、二维码、UI、可读文字和数字始终由 Remotion 图层负责，绝不要求图片模型“画出来”。人物肖像继续遵守中国人物、纯白背景、半身构图三项硬要求。

### 人物头像艺术脱敏合同

人物头像必须在生图阶段直接完成艺术化身份保护：使用剪影、水彩、丙烯、版画、剪纸、丝网印刷或同类非写实手法，保留人物的姿态、服装、发型轮廓、职业物件和画面关系，但不画出可识别的眼睛、鼻子、嘴、瞳孔、皮肤纹理或完整面部解剖。

- 禁止“先生成真实头像，再打马赛克/高斯模糊/椭圆模糊/涂抹脱敏”。
- Prompt 必须同时写出艺术媒介和负向约束：`no photorealistic face`, `no recognizable facial anatomy`, `no eyes/nose/mouth/pupils`, `no mosaic`, `no Gaussian blur`, `no censor smudge`。
- 每个对话人物仍需是单人、Chinese person、纯白背景、1024×1024、半身/胸像，并在项目内保持稳定 ID。
- 生图后先看原始像素；如果仍像真实照片或“被打码的照片”，退回 Prompt 重新生成，不用后处理补救。

竖屏背景声明 `864x1536`；肖像保持 `1024x1024`。不要裁切横屏图充当竖屏背景。

视觉可读性规则：

- 明亮水彩应保持原始亮度，`treatmentColor` 默认透明，不用整屏深色遮罩修补文字。
- 白色或浅色文字需要对比度时，给文字所在的局部卡片使用深色半透明 `glass` 表面。
- 封面、字幕和信息卡分区解决冲突；不要靠全画面压暗来兜底。
- 竖屏封面使用半透明全画面 veil，当前共享基线约为两段 cream stop `0.68`/`0.56` alpha；底图必须仍能看出主要构图和色块。标题可读性由局部深色 `glass` 卡承担，禁止近不透明的米黄色全屏遮罩。

## 6. 构建、质检门与渲染

```bash
scripts/case-video build output/<project>
scripts/case-video ready output/<project> --stage plan
scripts/case-video images output/<project> --force
scripts/case-video typecheck output/<project>
scripts/case-video ready output/<project> --stage render
scripts/case-video render output/<project>
```

失败时回到直接来源修复：旁白问题改旁白，Logo 问题改项目品牌资产或 `coBrand` 声明，图片问题改 `image_prompts.json`，不要在成片上叠临时补丁。

## 7. Logo 专项 QA

除常规 ffprobe、关键帧和字幕 QA 外，必须抽查：

1. 第 0 帧：两枚 Logo、`×` 和承载胶囊完整可见。
2. 封面结束附近、至少两个正文场景、一次转场和最后一帧：Logo 都持续存在。
3. 两枚 Logo 未变形、未裁边、未换序，透明背景和品牌色正确。
4. Logo 高度视觉平衡；长宽差异由固定高度加 `contain` 消化，不通过拉伸补齐。
5. Logo 胶囊不遮挡人物脸、标题、关键词、字幕或平台 UI 安全区。
6. 生图背景中没有伪 Logo、伪字标或近似品牌符号。
7. 没有跨项目残留的第三方 Logo。
8. 封面首帧同时满足：底图结构可辨、米黄色 veil 不压平画面、标题卡清晰；不能只看文字是否可读。
9. 受保护人物的头像是艺术剪影/绘画抽象，不是经过模糊或马赛克处理的真实脸。

Logo QA 失败即阻断发布。

## 8. 发布与生产审计

主片通过 QA 后：

```bash
scripts/case-video publish output/<project>
```

每个联合品牌项目应在项目私有目录保存 `production_audit.md`，至少记录：

- 编排 Agent/CLI、模型和运行日期；
- 用户原始制作指令及后续关键反馈；
- 两枚 Logo 的授权来源、项目内文件名和 SHA-256；
- 最终 `stylePrefix`、Prompt 文件路径和视觉主题；
- 实际执行的 `scripts/case-video` 命令；
- 与本工作流不同的项目特例及审批依据。

Agent/CLI 可以替换；`scripts/case-video`、schema-v2、项目私有品牌资产和本工作流的质量门才是可复现生产合同。

## 9. 下次任务的推荐 Agent 指令

```text
使用 produce-brand-story-video Skill 和 workflows/co-branded-brand-story-video.md，
为 <Brand A> × <Brand B> 制作 <平台/画布/时长> 的联合推广视频。
从具体人物和具体事件发现联合价值，不按销售案例写，也不加入销售栏目包装。
使用已授权的 <logo-a> 与 <logo-b>，复制到项目 brand/，通过顶层 coBrand
从第 0 帧到片尾常驻；保持原宽高比，不重绘，不进入图片生成 Prompt 或视觉池。
视觉色板只从授权品牌规范或 Logo 读取，项目私有保存；背景图禁止 Logo、文字、
数字、UI 和水印。明亮画面不加整屏深色遮罩，浅色文字使用局部 glass 承载。
按 plan/images/render 三阶段质量门执行，并完成 Logo 专项关键帧 QA 与 production_audit.md。
```
