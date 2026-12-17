<div align="center">

# 可灵极端表演 · Kling Extreme Performance

> **可灵 Kling 4.5 Preview 45 秒短片「极端表演」导演级提示词 Skill**
> 把一句话创意、首帧/首尾帧参考图或粗糙脚本，升级为带完整「演出系统」的 3–45 秒提示词——不只是结构正确，而是**碰撞有分级、色彩有铁律、表演有层次、战损会累积、声音会卡点**。

[![Agent Skill](https://img.shields.io/badge/AI-Agent%20Skill-1D1D1F)](SKILL.md)
[![45s Video](https://img.shields.io/badge/单次直出-3--45秒-2997FF)](references/model-architecture-and-guide.md)
[![Director System](https://img.shields.io/badge/演出系统-碰撞审计·微表情·首尾帧-FF375F)](references/director-playbook.md)
[![Draft Mode](https://img.shields.io/badge/生产工作流-480p%20样片%20→%201080p-30D158)](references/model-architecture-and-guide.md)
[![License](https://img.shields.io/badge/License-MIT-FF8C00)](LICENSE)

</div>

---

## 这是什么

**可灵极端表演**（`kling-extreme-performance`）是一套写给 AI 导演用的 Kling 4.5 Preview 提示词系统。它解决的痛点很直接：**"结构正确"的提示词只能跑出合格片，惊艳成片靠的是一套预先设计好的演出系统**。

同一组动作：
- 有没有**碰撞分级与慢镜配额**，决定是乱打还是动作设计；
- 有没有**色彩铁律**，决定冲击是"闪一下"还是"洗屏后缓慢回落"；
- 有没有**状态时间表**，决定服装会不会提前解锁、耳朵会不会一直藏在头发里；
- 有没有**战损账本**，决定场景会不会每段刷新。

本 Skill 把社区 7 条实测长片（古戏台双色打斗、赛博 2D 屋顶、微表情喜剧、日式反差喜剧、国风宽银幕长镜、羊毛毡首尾帧、真人穿越首尾帧）的技法，沉淀为可复用的**导演演出系统**，固化为五步出词法、四段式架构、17 项交付自检与已知边界规避写法；并用一条 **45 秒《景阳冈·三碗打虎》480p 真机实测**（7,472 字 / 90 灵感值）校准了洗屏时长、布幡伪字、终镜收账与道具状态回弹四类写法。

---

## 优秀作品画廊（Community Gallery）

持续收录 X 与社区实测惊艳的 Kling 4.5 Preview 优质作品与完整提示词拆解：

<table>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/01-skyebrows-sakuga-fight.md">
        <img src="assets/gallery/01-skyebrows-sakuga-cover.jpg" alt="01 剧场版手绘格斗作画" width="100%" />
      </a>
      <p>
        <strong>01 · 剧场版手绘格斗作画</strong><br />
        <sub>作者 <a href="https://x.com/Skyebrows">@Skyebrows</a> · 45s · 30 动作因果链</sub>
      </p>
      <p>持续物理战损与反作用力连招，零静帧格斗范本。</p>
      <p><a href="gallery/01-skyebrows-sakuga-fight.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Skyebrows/status/2132574470049255778">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/02-tennis-girl-45s.md">
        <img src="assets/gallery/02-tennis-girl-cover.jpg" alt="02 二维手绘网球女孩对决" width="100%" />
      </a>
      <p>
        <strong>02 · 二维手绘网球女孩对决</strong><br />
        <sub>作者 <strong>非叔的AIGC</strong> · 45s · 单首帧 480p 实测</sub>
      </p>
      <p>3 锚点多角色零漂移，撞网急停反差喜剧。</p>
      <p><a href="gallery/02-tennis-girl-45s.md">查看海报、首帧与提示词 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/03-red-vs-gold-sakuga-30s.md">
        <img src="assets/gallery/03-red-vs-gold-cover.jpg" alt="03 红与白的终焉战线" width="100%" />
      </a>
      <p>
        <strong>03 · 红与白的终焉战线</strong><br />
        <sub>作者 <strong>非叔的AIGC</strong> · 30s · 1080p 实测</sub>
      </p>
      <p>贴身近景 19 步短爆句，1.2s 子弹时间与碎玻璃雨定格。</p>
      <p><a href="gallery/03-red-vs-gold-sakuga-30s.md">查看海报、首帧与提示词 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/04-yellow-vs-white-sakuga-30s.md">
        <img src="assets/gallery/04-yellow-vs-white-cover.jpg" alt="04 尽头的骚乱狂想曲" width="100%" />
      </a>
      <p>
        <strong>04 · 尽头的骚乱狂想曲</strong><br />
        <sub>作者 <strong>非叔的AIGC</strong> · 30s · 24 步瞬移格斗</sub>
      </p>
      <p>高频折线瞬移对冲，1s 子弹时间与三柱连断塌顶。</p>
      <p><a href="gallery/04-yellow-vs-white-sakuga-30s.md">查看海报、首帧与提示词 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/05-elf-knight-forest-30s.md">
        <img src="assets/gallery/05-elf-knight-forest-cover.jpg" alt="05 白衣精灵骑士与活体森林" width="100%" />
      </a>
      <p>
        <strong>05 · 白衣精灵骑士与活体森林</strong><br />
        <sub>作者 <a href="https://x.com/imhealmachine">@imhealmachine</a> · 30s · 奇幻动作短片</sub>
      </p>
      <p>前 5 秒静动三连钩子，活体环境反派与快切转悬疑慢推。</p>
      <p><a href="gallery/05-elf-knight-forest-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/imhealmachine/status/2132610163685347562">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/06-ukiyoe-ronin-fox-45s.md">
        <img src="assets/gallery/06-ukiyoe-ronin-fox-cover.jpg" alt="06 浮世绘剑戟水月破金面" width="100%" />
      </a>
      <p>
        <strong>06 · 浮世绘剑戟：水月破金面</strong><br />
        <sub>作者 <a href="https://x.com/MANISH1027512">古一 @MANISH1027512</a> · 45s · 9:16 竖屏首尾帧</sub>
      </p>
      <p>运动中起止首尾帧，水滴静寂破月与迟到半拍巨浪轰鸣。</p>
      <p><a href="gallery/06-ukiyoe-ronin-fox-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/MANISH1027512/status/2132761462506663976">原帖视频 ↗</a></p>
    </td>
  </tr>
</table>

---

## 核心能力速览

| 维度 | Kling 4.5 Preview 能力边界 | 可灵极端表演对应策略 |
| :--- | :--- | :--- |
| **时长与分镜** | 单次连续生成 `3–45` 秒 | 按镜头类型动态配时：建立镜 `1.0–1.8s` 防静帧，核心动作 `2.0–3.5s`；动作片 10 段六字段、喜剧片 5–6 情绪层 |
| **剧情张力** | 长上下文 + 空间记忆 | **碰撞三级**（轻 `0.05s` / 重 `0.1s` / 大招 `0.15s` 抽帧）、慢镜配额、零站桩、命中必击飞并追击 |
| **视觉系统** | 强色彩与光影响应 | **调色板三段占比**（基底 60–70% / 主冲击 15–25% / 点缀 10–15%）、双角色主题色对抗、色彩铁律（过曝＋色相偏移，慢回不硬切） |
| **角色一致性** | 单首帧/首尾帧多角色易漂移 | 3 锚点新角色 + 固定空间坐标系 + **状态时间表**（解锁秒 / 解锁动作 / 锁定态表现）+ 隐藏时序 |
| **表演与喜剧** | 细腻微表情、口型与停顿 | **五层微表情**（幅度逐层放大）、含糊发音标注、急停冷场 1.2–1.5s、延迟反应、配乐→情绪映射 |
| **首尾帧桥接** | 首帧/尾帧/首尾帧 | 三窗口：首帧启幕 `0–3.5s`、中段过渡 `≥2.5s`（过渡介质＋中间态）、尾帧归位末 `3–4s`；同色系换装保脸 |
| **声音** | 原生环境音、拟音、配乐、台词 | 声纹卡 + 四层声轨 + 抽空点（`0.05–0.15s`）+ 递进法则（音高递增、间隔递减）+ 台词气口防吞字 |
| **成本控制** | 480p 样片 / 1080p 正片 | 样片验节奏（约 4 元/45s，可灵账号连接器实测 90 灵感值），锁定 `draftId` 再出正片（约 13.5 元/45s），每轮只改一类变量 |

---

## 端到端创作工作流

五步闭环：**立高概念 → 判形态与镜头预算 → 搭导演系统八件套 → 写时间轴 → 收尾自检**；生产上先用 `480p 样片` 验证动作链、空间轴与卡点，确认结构后锁 `draftId` 升 `1080p 正片`。

<p align="center">
  <img src="assets/diagrams/workflow-draft-to-1080p.svg" alt="可灵极端表演端到端创作工作流" width="100%" />
</p>

---

## 导演系统八件套（决定"精彩"的临界点）

| # | 系统 | 一句话配方 |
| :--- | :--- | :--- |
| 1 | 色彩铁律 | 基底/主冲击/点缀三段占比 + 双主题色强分离 + 冲击只用主题色过曝与色相偏移（2D 手绘允许 1–2 帧黑白冲击帧） |
| 2 | 碰撞分级 | 轻：`0.05s` 抽帧＋单帧爆闪＋拉丝火星；重：`0.1s`＋放射冲击波＋色相偏两格＋三层流体；大招：`0.15s` 定格＋洗屏＋鱼眼＋Bloom＋环形波 |
| 3 | 状态时间表 | 每个会变元素写「初始 → 解锁秒 → 解锁动作 → 锁定态表现」；隐藏特征解锁前写明不出现 |
| 4 | 帧率分层 | 60fps 真人 vs 12fps 皮影/定格；手绘一拍一/二/三；纸片平面性；手工片特效材质化（棉花团、毛线球） |
| 5 | 微表情五层 | 45 秒 5–6 层，每层 4–8s：触发 → 眼部 → 面部 → 身体代偿 → 声音；幅度每层 ×1.5 |
| 6 | 战损记忆 | 每段写环境反馈，≥4 处地标战损可跨段点名，终镜大远景一次收账 |
| 7 | 转场遮镜链 | 前段末元素 = 后段首元素，覆盖全屏 `0.3–0.6s`；幕布/雨帘/瓦片/碎木/水珠/影线等 12 法 |
| 8 | 声音系统 | 声纹卡 + 四层声轨 + 冲击前 `0.05–0.15s` 抽空 + 冷场全停 + 配乐四段走向 |

完整配方、七案例骨架与七类题材时间模板见 [`references/director-playbook.md`](references/director-playbook.md)。

---

## 四段式提示词架构与控时红线

整篇提示词按「**素材绑定 → 全局导演设定 → 时间轴分镜 → 稳定尾缀与全局开关**」展开；正文审美类否定词全部正向转译，硬约束（不散开/不流血/不出现文字）集中成短禁止句。

<p align="center">
  <img src="assets/diagrams/prompt-architecture.svg" alt="四段式高信噪比提示词架构与控时红线" width="100%" />
</p>

---

## 已知边界与规避写法

| 边界 | 规避写法 |
| :--- | :--- |
| 非焦点小字乱码 | 书页/招牌/屏幕只写抽象几何、格线、发光色块；不写"写满字的…"；结尾 `无画面文字` |
| 布幡长出伪字 | 旗幡/酒旗/布幌即使写"纯色无字"也会长出模糊伪字；定义成"完全空白素麻布幡，只有布纹、折痕与磨边，无任何文字、图案、纹样、暗纹"，写在场景段首次出现处 |
| 爆闪/洗屏被拉长 | 轻/重碰撞爆闪实落 `0.1–0.4s`（其间不塞台词）；"0.15s 洗屏"会变成 `1.5–2.0s` 纯色底＋黑影剪影段并替掉实体命中帧——按 1.5–2.0s 写预算与剪影画面，退场写"0.25s 退色硬切"；命中拍要实体画面就别挂洗屏 |
| 极速高燃台词吞字 | 句前 `0.3–0.5s` 气口，单句 ≤ 8–12 字，句后 `0.3s` 停顿，不与爆炸音效峰值同拍 |
| 大跨度首尾帧过渡偏急 | 中段留 `2.5–3s` 过渡＋过渡介质（光波/水幕/烟尘/门/织物）＋1 个中间态；尾帧前 `0.5–1s` 稳定 |
| 长片中后段并景/缠斗 | 每个场景配材质锚＋色温差；中后段每段只留 1 个必须清楚入画的地标动作（占 `≥1.2s`）；终镜收账写"横移依次扫过 N 处"或"回环＋母题物"二选一 |

---

## 成本与生产模式

| 模式 | 分辨率 | 用途 | 45 秒单条估算 |
| :--- | :--- | :--- | :--- |
| 样片模式 | 480p | 验创意、节奏、运镜、口型 | ≈ 4 元（LibTV 约 0.40 元/秒）；**可灵账号连接器实测 90 灵感值（2 灵感值/秒）** |
| 正片模式 | 1080p | 方向确认后交付成片 | ≈ 13.5 元（约 1.50 元/秒，年卡更低） |

实测 480p 输出：`848×480` · `24fps` · H.264 ~4.9 Mbps ＋ AAC 44.1kHz 立体声 · `45.04s`。可灵会员积分走连接器/CLI，开发者平台 `api-key` 走资源包，两者额度不互通。

迭代纪律：每轮样片只改一类变量；确认分镜与卡点后锁 `draftId` 升 1080p，不在样片上磨画质。

---

## 仓库目录结构

```text
kling-extreme-performance/
├── SKILL.md                                     # 主入口：五步出词法 + 导演系统八件套 + 四段式骨架 + 17 项自检
├── README.md                                    # 项目说明与快速上手
├── LICENSE                                      # MIT
├── 优化参考.md                                   # 7 条 Kling 4.5 Preview 实测长片与技法参考（原始资料）
├── assets/
│   ├── diagrams/                                # 工作流与架构图（SVG）
│   └── gallery/                                 # 作品海报与真首帧
├── gallery/                                     # 6 篇社区与实测案例拆解
│   ├── 01-skyebrows-sakuga-fight.md
│   ├── 02-tennis-girl-45s.md
│   ├── 03-red-vs-gold-sakuga-30s.md
│   ├── 04-yellow-vs-white-sakuga-30s.md
│   ├── 05-elf-knight-forest-30s.md
│   └── 06-ukiyoe-ronin-fox-45s.md
├── references/
│   ├── director-playbook.md                     # 演出系统全套配方：碰撞/色彩/状态表/帧率/微表情/喜剧/首尾帧/7 案例骨架
│   ├── model-architecture-and-guide.md          # 模型边界、四段式架构、18 项检查清单、排错与成本
│   ├── camera-motion-audio-vocab.md             # 正向替代词表、极端运镜、冲击粒子、材质与拟音词典
│   ├── field-report-06-wusong.md                # 45s 480p 武松案例真机复盘：逐秒对表与 7 条校准结论
│   └── sources-and-references.md                # 资料来源与案例出处
└── examples/
    ├── 01-tennis-duel-45s-firstframe.md         # 45s 二维手绘网球对决（单首帧优化）
    ├── 02-narrative-drama-30s.md                # 30s 雨夜便利店叙事（微表情与口型）
    ├── 03-product-commercial-15s.md             # 15s 手工咖啡机产品片（物理机械细节）
    ├── 04-snow-station-clash-45s.md             # 45s 国风 3D 动作《雪驿·铜铃劫》（六字段段块 · 碰撞分级 · 色彩铁律）
    ├── 05-immortal-cat-comedy-45s.md            # 45s 国风 3D 微表情喜剧《洁癖小仙君第一次撸猫》（五层情绪 · 状态时间表）
    └── 06-wusong-tiger-45s.md                   # 45s 国风 3D 动作喜剧《景阳冈·三碗打虎》（已真机 480p 生成 · 附实测记录）
```

---

## 安装与触发

将本仓库克隆到你的 Agent Skills 目录即可：

```bash
# 示例：安装到项目级 skills 目录
git clone https://github.com/liangdabiao/kling-extreme-performance.git .workbuddy/skills/kling-extreme-performance
```

安装后在任意对话中直接触发：
- 「用**可灵极端表演**写一条 45 秒古风打斗，要碰撞分级和色彩铁律」
- 「按 kling-extreme-performance 优化这条提示词，补上状态时间表和首尾帧过渡」
- 「帮我做一条 45 秒微表情喜剧，五层情绪递进，末尾社死冷场」

---

## 资料来源

技术参数与社区方法论出处见 [`references/sources-and-references.md`](references/sources-and-references.md)，包含：
1. [Kling 4.5 Preview 官方发布公告](https://kling.ai/blog/kling45preview-is-now-live-subscribers-get-early-access)
2. [Runware · Kling 4.5 Preview 提示词指南](https://runware.ai/docs/models/klingai-video-4-5-preview/guides/prompting)
3. [fal.ai · Kling v4.5 Preview 文档](https://fal.ai/models/kling/v4.5-preview/image-to-video)
4. 社区创作者实测与项目内《优化参考.md》7 条 45 秒/30 秒长片案例

---

## 致谢与继承

本项目继承并参考了：[liangfeiiiii/feis-kling45-preview-prompt](https://github.com/liangfeiiiii/feis-kling45-preview-prompt)。

同时学习了：**甲木未来派**。

特别致谢 [linux.do](https://linux.do) 社区的支持。

---

## 许可证

基于 [MIT License](LICENSE) 开源，允许自由使用、修改与分发（含商业用途），请保留版权声明与许可声明。

Copyright © 2026 FS Design
