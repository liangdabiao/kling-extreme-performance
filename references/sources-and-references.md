# 资料来源与参考出处（Sources & References）

本技能的所有参数、提示词架构与演出系统，均来自 **Kling 4.5 Preview 官方发布信息、平台接入文档**、**一线创作者社区实测** 与 **项目内 7 条实测长片拆解** 的交叉整理，明确区分官方规格与实战技法。

---

## 一、官方发布与平台接入文档

1. **Kling AI 官方发布公告（Kling 4.5 Preview 上线博客）**
   - [https://kling.ai/blog/kling45preview-is-now-live-subscribers-get-early-access](https://kling.ai/blog/kling45preview-is-now-live-subscribers-get-early-access)
   - 核实：45 秒单次连续生成、约 16,000 tokens 提示词理解、480p Draft Mode 与 1080p 渲染、原生多语种音频与口型同步。
2. **Runware 官方 · Kling 4.5 Preview 提示词指南**
   - [提示词指南](https://runware.ai/docs/models/klingai-video-4-5-preview/guides/prompting) · [模型总览](https://runware.ai/docs/models/klingai-video-4-5-preview/guides)
   - 核实：3–45 秒时长、文生/图生（单首帧 / 单尾帧 / 首尾帧）、`draftId` 从 480p 升频到 1080p、时间戳分镜写法与内嵌原生音频示例。
3. **fal.ai 官方 · Kling v4.5 Preview Image-to-Video**
   - [https://fal.ai/models/kling/v4.5-preview/image-to-video](https://fal.ai/models/kling/v4.5-preview/image-to-video)
   - 核实：接口字段、提示词上限、分辨率与原生音频开关。

---

## 二、官方兼容结构与社区实测方法论

4. **官方兼容提示词框架（日文 / 中文社区整理版）**
   - 结构：`素材职责 → 全局设定 → 时间轴分镜（0–Xs）→ 声音规范`。
   - 要点：正向具体描写替代审美类否定词；参考素材写明职责；台词入 `「」` 并标声线、语速、停顿。
5. **15 项长视频分镜检查清单（社区重度创作者实测）**
   - 覆盖场景出场、参考职责、空间关系、首帧衔接、镜头数与秒数、焦段与透视、主导运镜、动作时间分配、物理重量、光线、音画同步、微表情、色彩占比、易崩坏部位、否定词合规。
   - 已融入 `references/model-architecture-and-guide.md`（19 项清单）与 `SKILL.md`（19 项交付自检）。

---

## 三、项目内《优化参考.md》：7 条实测长片与技法来源

`优化参考.md` 记录了 Kling 4.5 Preview 在 LibTV 上的 7 条 45 秒 / 30 秒实测，本技能据此提炼出「导演演出系统」，逐条对应如下：

| 案例 | 类型 / 模式 | 提炼进本技能的技法 |
| :--- | :--- | :--- |
| 《无面 vs 柳影娘》45s | 国风 3D 打斗 · 纯文生 | 三级碰撞配方（抽帧/画面/色彩/声音）、色彩铁律与分屏对峙、慢镜配额两处、60fps 真人 vs 12fps 皮影帧率分层、服装按秒剥落时间表、战损跨段与终镜收账、转场遮镜链、纯物理拟音 |
| 《霓虹雨夜屋顶》30s | 2D 手绘赛博动作 · 纯文生 | 长角色锚点锁定、FPV 穿缝与极速跟拍、1–2 帧黑白冲击帧作画语汇、空间单向动线、日语台词与气口、灯牌禁文字 |
| 《傲娇小狐妖喝珍珠奶茶》45s | 国风 3D 微表情喜剧 · 纯文生 | 五层微表情递进、隐藏特征时序（解锁前不出现 + 解锁动作 + 持续状态）、鼓腮含糊台词、急停冷场、配乐—情绪映射、拟音与真实声音混搭 |
| 《学霸少女的大脑过载》45s | 2D 日式反差喜剧 · 纯文生 | 抽色留白＋豆豆眼石化 1.5s、配乐全停＋单品掉落、三连重复升级、延迟崩溃、画外音与关门的节奏断点 |
| 《青衣女剑仙》45s | 2.39:1 国风史诗长镜 · 纯文生 | 2.39:1 构图、360° 贴身环绕、单线纵深动线、色彩母题（青绿山水 vs 朱砂阵）、四段式配乐走向、巨物尺度对比 |
| 《毛球小猫驯服毛线龙》30s | 羊毛毡定格 · 首尾帧 | 首帧启幕 / 尾帧归位窗口、手作 12fps 韵律、材质化特效（棉花团龙息、毛线、纽扣）、首尾双向锚定 |
| 《现代博物馆穿越盛唐》45s | 真人实拍穿越 · 首尾帧 | 三窗口过渡、同色系换装不换脸、过渡介质（水波光门）、三色演进（冷白→暖金→朱红）、千灯齐明的大场面声音高潮 |
| 附：Preview 边界 | 实测限制 | 非焦点小字乱码、极速喊叫吞字、大跨度首尾帧过渡偏急（及对应规避写法） |
| 附：成本 | LibTV 价格表 | 480p 样片约 0.40 元/秒（45s ≈ 4 元）、1080p 正片约 1.50 元/秒（45s ≈ 13.5 元），年卡另有折扣 |

**沉淀位置**
- 演出配方 → `references/director-playbook.md`
- 架构、清单、排错、成本 → `references/model-architecture-and-guide.md`
- 词汇与正向替代 → `references/camera-motion-audio-vocab.md`
- 45s 480p 真机复盘 01 · 文生（洗屏时长 / 布幡伪字 / 终镜收账 / 断棒回弹）→ `references/field-report-06-wusong.md`
- 45s 480p 真机复盘 02 · 单首帧（首帧角标继承 / 满屏爆闪 / 球形能量罩 / 场景复制）→ `references/field-report-07-jiangmenshen.md`
- 完整成品范例 → `examples/04-snow-station-clash-45s.md`（动作系统）、`examples/05-immortal-cat-comedy-45s.md`（微表情系统）、`examples/06-wusong-tiger-45s.md`（文生 · 已真机生成）、`examples/07-wusong-jiangmenshen-45s-firstframe.md`（单首帧 · 已真机生成）

---

## 四、社区案例资产

6. **45 秒二维手绘网球对决**（`gallery/02-tennis-girl-45s.md`）：去否定词、镜头合并、单首帧新角色 3 锚点、时间轴内嵌音效。
7. **@Skyebrows 45s 剧场手绘格斗**（`gallery/01-skyebrows-sakuga-fight.md`）：大时间段运镜 × 编号动作链（01–30）、`Each recoil launches the next move`、`Damage persists`。
8. **非叔的 AIGC 30s《红与白的终焉战线》/《最果ての騒乱ラプソディ》**（`gallery/03`、`gallery/04`）：60%+ 贴身近景、19–24 步短爆句、硬边粒子替代大火浓烟、1–1.2s 子弹时间。
9. **@imhealmachine 30s 精灵骑士与活体森林**（`gallery/05`）：前 5 秒静动三连钩子、活体环境反派、快切转悬疑慢推。
10. **古一 45s 竖屏浮世绘剑戟**（`gallery/06`）：运动中起止首尾帧、三层纵深视差、静寂视听延迟与迟到半拍的巨浪轰鸣。

> 成本数字与 Preview 限制均来自《优化参考.md》记录的平台当前状态，随版本与活动可能变动，以 LibTV / Kling 页面实际显示为准。
