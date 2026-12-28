# Doral Art Poster (`Doral-art-poster`)

**22 tested art-poster prompt styles with smart style routing for your photos.**

> 极简城市、风景与生活艺术海报 AI Skill 与 22 套提示词案例库

中文 | [English](./README.en.md) | [完整 22 套提示词手册](./references/prompts-catalog.md) | [Skill 定义文件](./SKILL.md)

**`Doral-art-poster`** 收录了 **5 大类、共 22 套** 经过实测的艺术海报生成提示词与 Agent Skill 规范，覆盖上下双分区摄影插画、独立摄影 Zine 明信片、手撕纸/手帐/布艺拼贴、纯粹极简版画与水粉重绘，以及 19 世纪博物图鉴、蜡笔涂鸦与 35mm 电影剧照。可直接用于 **Google Flow / Nano Banana、Gemini、ChatGPT、Midjourney、Claude、豆包、即梦** 等主流平台。

## 快速安装与使用

### 作为 Agent Skill 使用

```bash
git clone https://github.com/Doral2026/Doral-art-poster.git
```

将仓库中的 `SKILL.md` 与 `references/prompts-catalog.md` 导入支持 Agent Skills 规范的客户端（**Trae CN · Qoder · WorkBuddy · Claude Code · Codex · Cursor** 等任意支持 Skills 的 Agent 客户端均可使用），之后直接发图并说：

- 「帮我把这张城市夜景做成 **#01 水粉双分区海报**」
- 「给这张雪山照推荐 3 个最适合的极简海报风格」
- 「按 **#07 复古 Riso 双步工作流** 生成海报」
- **智能发图自动路由（无需记编号）**：直接丢进 1–3 张照片说「帮我做成海报」，Skill 会自动识别题材与画面干净度，直接匹配最佳风格出图；如果只问「适合什么风格」，最多只给你 **3 个精选选项**，绝不抛出 22 个选项让你犯选择困难症。

### 直接复制提示词使用

打开 [references/prompts-catalog.md](./references/prompts-catalog.md)，按编号复制对应提示词并上传参考原图即可。

---

## 测试原图一览（5 张参考底图）

下方全部 22 套实测案例均基于以下 5 张真实摄影原图生成：

| 原图 A · 山谷石屋 | 原图 B · 山城立交 | 原图 C · 四姑娘山 | 原图 D · 睡梦熊猫 | 原图 E · 重庆夜景 |
| :---: | :---: | :---: | :---: | :---: |
| <img src="./examples/originals/orig-a-valley.jpg" width="160"/> | <img src="./examples/originals/orig-b-overpass.jpg" width="160"/> | <img src="./examples/originals/orig-c-mountain.jpg" width="160"/> | <img src="./examples/originals/orig-d-panda.jpg" width="160"/> | <img src="./examples/originals/orig-e-chongqing.jpg" width="160"/> |

---

## 22 套风格完整案例画廊

### 一、上下双分区对比海报（上实景摄影 × 下艺术重构）

| #01 极简城市与风景水粉插画（2:3） | #02 现代水彩与色块诗意转译（3:4） | #03 极简解构东方水墨构成（3:4） |
| :---: | :---: | :---: |
| <img src="./examples/posters/01-gouache-split-chongqing.jpg" width="260"/> | <img src="./examples/posters/02-watercolor-split-chongqing.jpg" width="260"/> | <img src="./examples/posters/03-ink-deconstruct-valley.jpg" width="260"/> |
| 柔和北欧/日式水粉概括 + 英文衬线排版 | 下半部水彩晕染 + 右下角 4 主色块 | 远东建筑事务所概念草图般淡墨构成 |

| #04 极简丝网版画与 Halftone 网点（3:4） | #05 真实摄影 × 韩式稚拙扁平插画（3:4） | #06 朋友圈旅行 Riso 明信片（3:4） |
| :---: | :---: | :---: |
| <img src="./examples/posters/04-halftone-silkscreen-mountain.jpg" width="260"/> | <img src="./examples/posters/05-korean-flat-overpass.jpg" width="260"/> | <img src="./examples/posters/06-travel-riso-mountain.jpg" width="260"/> |
| 2-3 专色丝网网点 + 定制中文主副文案 | 微抖黑线 + 高明度纯色 + 手写标注 | 上留白 Riso 小插画 + 下 100% 原图 |

| #07 复古 Riso 双步工作流 · 成品（3:4） | #08 极简照片抽象记忆符号（3:4） | #09 纸上留影：版画记忆印痕（3:4） |
| :---: | :---: | :---: |
| <img src="./examples/posters/07-step2-riso-final-chongqing.jpg" width="260"/> | <img src="./examples/posters/08-abstract-memory-chongqing.jpg" width="260"/> | <img src="./examples/posters/09-photo-relic-panda.jpg" width="260"/> |
| [查看第一步黑白线稿](./examples/posters/07-step1-riso-lineart-chongqing.jpg) | 纯平象牙白面板 + 几何线索提炼 | 墨咬纸纹 + 极小朱红印痕点缀 |

---

### 二、独立摄影 Zine 与档案明信片

| #10 档案记录式旅行 Zine 明信片 · 中文规范版（2:3） | #11 档案记录式旅行 Zine 明信片 · 英文通用版（2:3） |
| :---: | :---: |
| <img src="./examples/posters/10-zine-postcard-cn-valley.jpg" width="320"/> | <img src="./examples/posters/11-zine-postcard-en-mountain.jpg" width="320"/> |
| 严格 5 项档案字 + 3 手绘圆颜料点 + 右下墨线淡彩 | 适配超清放大，左下 3 小方色块 + 右下主/副手绘元素 |

---

### 三、手撕纸、手帐与布艺拼贴风格

| #12 手撕纸重构「拾景纸刊」· 深度版（3:5 / 2:3） | #13 手撕纸重构「拾景纸刊」· 实用版（3:5 / 2:3） |
| :---: | :---: |
| <img src="./examples/posters/12-gathered-scenes-deep-chongqing.jpg" width="320"/> | <img src="./examples/posters/13-gathered-scenes-practical-mountain.jpg" width="320"/> |
| 轮廓顺应手撕纤维边 + 跨界高饱和朱红笔触 | 左上 25% 水彩极简图标 + 跨撕口钴蓝线条 |

| #14 多图层手工旅行手帐拼贴（3:4） | #15 扁平质朴布艺拼布拼贴（3:4） |
| :---: | :---: |
| <img src="./examples/posters/14-handmade-journal-mountain-valley.jpg" width="320"/> | <img src="./examples/posters/15-fabric-patchwork-mountain.jpg" width="320"/> |
| 双图紧凑版心 + 10-14 层描图纸、棉线与曲别针 | 粗亚麻底布 + 毛边格纹拼布与线迹英文小字 |

---

### 四、纯粹极简插画与版画重构（全幅艺术重绘）

| #16 极简水粉编辑插画（3:4） | #17 情绪隐喻与大留白纸艺（3:5 / 2:3） |
| :---: | :---: |
| <img src="./examples/posters/16-gouache-editorial-overpass.jpg" width="320"/> | <img src="./examples/posters/17-paper-metaphor-mountain.jpg" width="320"/> |
| 上方 25-30% 大留白 + 哑光水粉 + 左下衬线排版 | 70-85% 纸面留白 + 剪纸墨山 + 单一高饱和钴蓝溪流 |

| #18 单色 / 双色极简编辑版画（3:4） | #19 暖纸淡墨水墨扁平重构（3:4） |
| :---: | :---: |
| <img src="./examples/posters/18-duotone-riso-mountain.jpg" width="320"/> | <img src="./examples/posters/19-warm-ink-flat-valley.jpg" width="320"/> |
| 深蓝 + 朱红双专色 Riso 网点 + 网格与裁切线 | 米白特种纸 + 松弛块面平涂与淡墨晕染 |

---

### 五、动植物图鉴、童趣涂鸦与电影感叙事

| #20 19世纪复古科学图鉴标本（3:4） | #21 稚拙童真彩色蜡笔涂鸦对比（3:4） |
| :---: | :---: |
| <img src="./examples/posters/20-vintage-plate-panda.jpg" width="320"/> | <img src="./examples/posters/21-crayon-doodle-panda.jpg" width="320"/> |
| 古典石版画雕刻线稿 + 斜体拉丁双名法学名 | 上原图 × 下暖白底彩色蜡笔与油画棒涂鸦 |

#### #22 35mm 胶片电影感 21:9 宽幅剧照

<p align="center">
  <img src="./examples/posters/22-35mm-cinema-still-chongqing.jpg" width="760"/>
</p>

*基于原图 E（重庆千厮门大桥与洪崖洞夜景）转译：2.39:1 宽银幕构图、雨夜江船窗框前景遮挡、物理单光源与 35mm 胶片颗粒质感。*

---

## 目录结构

```text
Doral-art-poster/
├── SKILL.md                       # Agent Skill 主指令与 22 风格路由矩阵
├── references/
│   └── prompts-catalog.md         # 22 套完整中文/英文提示词原稿
├── examples/
│   ├── originals/                 # 5 张实测参考原图
│   └── posters/                   # 23 张统一风格实测成品图（完整覆盖 #01–#22 及 #07 双步）
├── README.md                      # 中文说明与完整图文画廊
├── README.en.md                   # English README
└── LICENSE                        # MIT License
```

## License

MIT License

## 🧰 更多顺手工具（Doral 出品）
## 🧰 More handy tools (by Doral)

| Repo | What it does |
|---|---|
| [Doral-pdf-to-pptx](https://github.com/Doral2026/Doral-pdf-to-pptx) | Turn NotebookLM-style AI slide PDFs into fully editable PPTX |
| [Doral-slides](https://github.com/Doral2026/Doral-slides) | One prompt → fully editable .pptx deck (python-pptx) |
| [Doral-plain-voice](https://github.com/Doral2026/Doral-plain-voice) | Strip AI tone, rewrite like a human (Chinese & English) |
| [Doral-art-poster](https://github.com/Doral2026/Doral-art-poster) | 22 tested art-poster prompt styles, auto-routed |
| [cailun-skill](https://github.com/Doral2026/cailun-skill) | Distill course videos into searchable notes & docs |
| [paoding-skill](https://github.com/Doral2026/paoding-skill) | Distill messy folders & docs into SOP skills |
| [Doral-Addictive-Storytelling](https://github.com/Doral2026/Doral-Addictive-Storytelling) | Audit & rewrite short-video scripts |
| [Doral-ai-daily-gzh](https://github.com/Doral2026/Doral-ai-daily-gzh) | AI news → WeChat article, automated pipeline |
| [Doral-colab-model-suite](https://github.com/Doral2026/Doral-colab-model-suite) | WAV2LIP & IndexTTS suites on Google Colab |

> 全套索引见 [doral.asia](https://doral.asia) · 官网首页 [github.com/Doral2026](https://github.com/Doral2026)

## 关于作者

**多乐Doral** — 专注为办公人群与企业老板打造顺手的 AI 智能体工作台、RAG 知识库、业务台账与实用 Agent Skills。

- GitHub：[https://github.com/Doral2026](https://github.com/Doral2026)
- 微信：`DORAL2026`

---

<!-- Crafted by Doral (多乐) · github.com/Doral2026 · 搬运请保留本署名与 LICENSE / Keep this attribution and the LICENSE when mirroring. -->
<p align="right"><sub>Crafted with ♥ by <a href="https://github.com/Doral2026">Doral</a></sub></p>