# Doral Art Poster (`Doral-art-poster`)

English | [中文](./README.md)

> Minimalist City, Landscape & Lifestyle Art Poster Agent Skill and 22-Style Prompt Gallery

[Full 22-Style Prompt Catalog](./references/prompts-catalog.md) | [Skill Definition](./SKILL.md)

**`Doral-art-poster`** packages **22 curated art poster styles across 5 categories** into a reusable Agent Skill and visual showcase library, compatible with **Google Flow / Nano Banana, Gemini, ChatGPT, Midjourney, Claude, Doubao, and Jimeng**.

## Installation & Usage

```bash
git clone https://github.com/Doral2026/Doral-art-poster.git
```

Load `SKILL.md` and `references/prompts-catalog.md` into any Agent Skills-compatible client (**Trae CN, Qoder, WorkBuddy, Claude Code, Codex, Cursor**, etc.), then upload a photo and ask:

- "Turn this cityscape photo into **Style #01 (Gouache Split Poster)**."
- "Recommend the 3 best poster styles for this mountain photo."
- "Run the **#07 Vintage Riso Two-Step Workflow** on this image."
- **Smart Photo Auto-Routing**: Just drop 1–3 photos without naming a style ID — the Skill automatically routes to the best-fit style on direct generation requests, or narrows the 22 styles down to **at most 3 tailored options** when you want to pick.

## Reference Photos (5 Source Inputs)

| A · Valley & Stone House | B · Mountain Overpass | C · Snow Peak & Stream | D · Sleeping Panda | E · Chongqing Night |
| :---: | :---: | :---: | :---: | :---: |
| <img src="./examples/originals/orig-a-valley.jpg" width="160"/> | <img src="./examples/originals/orig-b-overpass.jpg" width="160"/> | <img src="./examples/originals/orig-c-mountain.jpg" width="160"/> | <img src="./examples/originals/orig-d-panda.jpg" width="160"/> | <img src="./examples/originals/orig-e-chongqing.jpg" width="160"/> |

## Complete 22-Style Gallery

### 1. Split-Screen Comparison (Photo x Art Reconstruction)

| #01 Gouache Split (2:3) | #02 Watercolor & Swatches (3:4) | #03 Oriental Ink Wash (3:4) |
| :---: | :---: | :---: |
| <img src="./examples/posters/01-gouache-split-chongqing.jpg" width="260"/> | <img src="./examples/posters/02-watercolor-split-chongqing.jpg" width="260"/> | <img src="./examples/posters/03-ink-deconstruct-valley.jpg" width="260"/> |

| #04 Silkscreen & Halftone (3:4) | #05 Korean Naive Flat (3:4) | #06 Travel Riso Inverted (3:4) |
| :---: | :---: | :---: |
| <img src="./examples/posters/04-halftone-silkscreen-mountain.jpg" width="260"/> | <img src="./examples/posters/05-korean-flat-overpass.jpg" width="260"/> | <img src="./examples/posters/06-travel-riso-mountain.jpg" width="260"/> |

| #07 Riso Two-Step Final (3:4) | #08 Abstract Memory Panel (3:4) | #09 Photo Relic Print (3:4) |
| :---: | :---: | :---: |
| <img src="./examples/posters/07-step2-riso-final-chongqing.jpg" width="260"/> | <img src="./examples/posters/08-abstract-memory-chongqing.jpg" width="260"/> | <img src="./examples/posters/09-photo-relic-panda.jpg" width="260"/> |

### 2. Independent Photography Zine & Archival Postcards

| #10 Archival Zine Postcard (CN Spec, 2:3) | #11 Archival Zine Postcard (EN Universal, 2:3) |
| :---: | :---: |
| <img src="./examples/posters/10-zine-postcard-cn-valley.jpg" width="320"/> | <img src="./examples/posters/11-zine-postcard-en-mountain.jpg" width="320"/> |

### 3. Torn-Paper, Journal & Fabric Collages

| #12 Gathered Scenes Zine (Deep, 2:3) | #13 Gathered Scenes Zine (Practical, 2:3) |
| :---: | :---: |
| <img src="./examples/posters/12-gathered-scenes-deep-chongqing.jpg" width="320"/> | <img src="./examples/posters/13-gathered-scenes-practical-mountain.jpg" width="320"/> |

| #14 Multi-Layer Travel Journal (3:4) | #15 Rustic Fabric Patchwork (3:4) |
| :---: | :---: |
| <img src="./examples/posters/14-handmade-journal-mountain-valley.jpg" width="320"/> | <img src="./examples/posters/15-fabric-patchwork-mountain.jpg" width="320"/> |

### 4. Pure Minimalist Illustration & Printmaking (Full-Bleed)

| #16 Gouache Editorial Illustration (3:4) | #17 Paper-Art Emotional Metaphor (2:3) |
| :---: | :---: |
| <img src="./examples/posters/16-gouache-editorial-overpass.jpg" width="320"/> | <img src="./examples/posters/17-paper-metaphor-mountain.jpg" width="320"/> |

| #18 Duotone Riso Print Poster (3:4) | #19 Warm Paper Light-Ink Wash (3:4) |
| :---: | :---: |
| <img src="./examples/posters/18-duotone-riso-mountain.jpg" width="320"/> | <img src="./examples/posters/19-warm-ink-flat-valley.jpg" width="320"/> |

### 5. Scientific Plates, Crayon Doodles & Cinema Stills

| #20 19th-Century Vintage Plate (3:4) | #21 Childlike Crayon Doodle Split (3:4) |
| :---: | :---: |
| <img src="./examples/posters/20-vintage-plate-panda.jpg" width="320"/> | <img src="./examples/posters/21-crayon-doodle-panda.jpg" width="320"/> |

#### #22 35mm Film 21:9 Widescreen Cinema Still

<p align="center">
  <img src="./examples/posters/22-35mm-cinema-still-chongqing.jpg" width="760"/>
</p>

## License

MIT License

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

## About the Author

**Doral (`多乐Doral`)** — builds practical AI agent workbenches, RAG knowledge bases, business ledgers and reusable Agent Skills for office teams and business owners.

- GitHub: [https://github.com/Doral2026](https://github.com/Doral2026)
- WeChat: `DORAL2026`

---

<!-- Crafted by Doral (多乐) · github.com/Doral2026 · 搬运请保留本署名与 LICENSE / Keep this attribution and the LICENSE when mirroring. -->
<p align="right"><sub>Crafted with ♥ by <a href="https://github.com/Doral2026">Doral</a></sub></p>
