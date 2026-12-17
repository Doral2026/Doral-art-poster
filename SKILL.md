---
name: doral-art-poster
description: Automatically route any uploaded photo to the best-fit minimalist art poster style (or offer 3 curated choices) and generate posters or production-ready prompts across 22 curated styles in 5 categories (split-screen photo x illustration, Zine archival postcards, torn-paper/journal/fabric collages, full-bleed editorial illustration/printmaking, and vintage botanical plates, crayon doodles, and 35mm cinema stills). Use whenever the user uploads a photo asking to turn it into an art poster, asks which poster style fits their photo, or requests minimalist cityscape posters, Zine postcards, Riso prints, torn-paper collages, editorial illustrations, vintage specimen plates, crayon doodles, or 35mm cinema stills for Google Flow, Nano Banana, Midjourney, ChatGPT, Gemini, Doubao, or Jimeng.
author: Doral
source: https://github.com/Doral2026/Doral-art-poster
---

# Doral-art-poster

> ⚙️ Client-agnostic: works in Trae CN / Qoder / WorkBuddy / Claude Code / Codex / Cursor — any client supporting the Agent Skills spec.

Automatically match uploaded photos or creative ideas to the best-fit art poster style among 22 curated editorial styles, either by auto-routing directly or offering at most 3 tailored choices, then outputting copy-ready prompts or generating the artwork directly.

## When to Use

- The user uploads one or more photos (city, architecture, landscape, pet, plant, or street) and asks to turn them into an art poster, Zine postcard, collage, or editorial illustration.
- The user drops a photo without specifying a style and wants smart auto-routing or a few curated style choices.
- The user requests ready-to-use art poster prompts (for Google Flow, Nano Banana, Midjourney, ChatGPT, Gemini, Doubao, or Jimeng) or direct image generation.

## Smart Photo Auto-Routing (Never Dump All 22 Styles)

When the user uploads a photo without naming a style ID (#01-#22), inspect 3 visual signals silently (photo count, primary subject, and background cleanliness/mood) and map it using this routing table:

| Photo Signal | #1 Auto-Route Default | Option 2 (Tactile / Editorial) | Option 3 (Contrast / Twist) |
| :--- | :--- | :--- | :--- |
| **2-3 travel/life photos** | #14 Handmade Travel Journal Collage | #10 Archival Zine Postcard (pick best hero shot) | #06 Travel Riso Postcard (pick best hero shot) |
| **City skyline / bridge / nightscape** | #01 Gouache Split Poster | #12 Torn-Paper Zine (Deep) | #07 Vintage Riso Two-Step (or #22 35mm Cinema Still) |
| **Mountain / valley / river / village** | #03 Oriental Ink Wash Split | #04 Halftone Silkscreen (CN Copy) | #10 Archival Zine Postcard (or #19 Warm Ink Wash) |
| **Animal / pet / bird / flower / plant** | #20 19th-Century Vintage Plate | #21 Crayon Doodle Comparison | #09 Photo Relic Ink Print |
| **Colorful street / overpass / food / daily** | #05 Korean Naive Flat Split | #06 Travel Riso Postcard (Inverted) | #16 Minimalist Gouache Editorial |
| **Cluttered background / "rescue" shot** | #15 Flat Rustic Fabric Patchwork | #17 Paper-Art Metaphor (drops messy photo) | #13 Torn-Paper Zine (Practical) |
| **Dramatic light / lone figure / moody scene** | #22 35mm 21:9 Cinema Still | #18 Duotone Riso Print | #08 Abstract Memory Panel |

### Choosing Between Auto-Route vs. 3-Option Picker

- **Auto-Route Directly**: If the user asks to generate immediately (for example, "帮我做成海报", "直接生成", "make this a poster"), pick the **#1 Auto-Route Default**, state the chosen style in one brief sentence, execute immediately, and optionally mention the other 2 style IDs at the end in case they want another variation.
- **Offer At Most 3 Choices**: If the user asks for suggestions, seems undecided, or only uploads a photo with an open question (for example, "这张图适合什么风格", "帮我选个海报风格"), never list all 22 styles. Present **only the 3 matched options** from the table above (using a structured 3-option picker when available, or 3 crisp one-line bullets showing style name + 1-phrase visual vibe), then execute as soon as they pick one.

## Complete 22-Style Index

Always read the full verbatim prompt for the selected style from `references/prompts-catalog.md` before delivering prompts or generating images.

### Category 1: Split-Screen Comparison (Photo x Art Reconstruction)

- **#01 Minimalist City & Landscape Gouache Split** (2:3): Soft Nordic/Japanese gouache bottom + classic serif title.
- **#02 Modern Watercolor & Color Block Poetic Split** (3:4): 50/50 loose watercolor washes + 4 small square swatches in corner.
- **#03 Oriental Deconstructivist Ink Wash Split** (3:4 or 2:3): Architectural concept-sketch ink wash + large warm paper negative space.
- **#04 Minimalist Silkscreen & Halftone Split** (3:4): 2-3 spot colors, halftone dot gradients + curated Chinese title & subtitle.
- **#05 Real Photo x Korean Naive Flat Illustration** (3:4): Wobbly broken black lines + bright flat colors + handwritten English notes.
- **#06 Travel Photo Riso Postcard - Inverted Split** (3:4): TOP ivory space + small Riso motif + 3 keywords, BOTTOM untouched photo.
- **#07 Vintage Riso Two-Step Workflow Split** (3:4): Step 1 B&W line art -> Step 2 five-color Riso ink + 1-3px misregistration.
- **#08 Minimalist Photo Abstract Memory Panel** (3:4 or 2:3): Flat untextured ivory panel, 1-3 geometric cues, vertical marks for people.
- **#09 Photo Relic Ink-Print Memory Split** (3:4 or 2:3): Ink-bite textured ivory paper + one tiny vermilion/gold accent.

### Category 2: Independent Photography Zine & Archival Postcards

- **#10 Archival Travel Zine Postcard - CN Spec** (2:3): Strict 5 text items + 3 round hand-painted dots + right ink/watercolor study.
- **#11 Archival Travel Zine Postcard - EN Universal** (2:3 or 3:4): Upscale-ready framed photo + lower-left 3 tiny square swatches + lower-right color-rich motif.

### Category 3: Torn-Paper, Journal & Fabric Collages

- **#12 Gathered Scenes Zine Torn-Paper Collage - Deep** (3:5 or 2:3): Contour/dynamic/focal hand-torn fibers + 1 high-chroma hue crossing the tear.
- **#13 Gathered Scenes Zine Torn-Paper Collage - Practical** (3:5 or 2:3): 30-50% real photo + top-left 25% watercolor mini-icon & typewriter notes.
- **#14 Multi-Layer Handmade Travel Journal Collage** (3:4): 1-3 photos centered (<50% canvas) over 10-14 paper, tracing, thread, and paperclip layers.
- **#15 Flat Rustic Patchwork Fabric Collage** (Match photo): Raw linen canvas, frayed horizontal fabric base, stitched plaid cotton shapes breaking borders.

### Category 4: Pure Minimalist Illustration & Printmaking (Full-Bleed)

- **#16 Minimalist Gouache Editorial Illustration** (Match photo): 20-30% blank ivory top, matte muted gouache, bottom-left classic serif title.
- **#17 Emotional Metaphor & High-Negative-Space Paper Art** (3:5 or 2:3): No embedded photo, 68-85% warm paper, cut-paper mass + 0.8-3% single accent hue.
- **#18 Monochrome / Duotone Editorial Print Poster** (3:4): Daring crop/zoom, max 2 spot colors, halftone dots, grid & registration marks.
- **#19 Warm Paper Light-Ink Flat Wash Illustration** (Match photo): Loose layered flat wash + soft ink bleed on matte paper, centered bottom typography.

### Category 5: Scientific Plates, Crayon Doodles & Cinema Stills

- **#20 19th-Century Vintage Biological/Botanical Plate** (3:4): Antique lithograph/engraving on aged cream paper + cursive Latin binomial name.
- **#21 Childlike Colorful Crayon Doodle Comparison** (3:4): Top original photo + bottom naive flat crayon/oil-pastel doodle on warm white.
- **#22 35mm Film 21:9 Widescreen Cinema Still** (21:9): Live-action anamorphic frame-within-frame occlusion, single physical light source, 35mm grain.

## Execution Workflow

1. **Route the style**: If the user named a style ID, go straight to Step 2. Otherwise apply **Smart Photo Auto-Routing** above (auto-route directly on action requests, or offer at most 3 choices on open/exploratory requests).
2. **Load the verbatim prompt**: Read the exact prompt from `references/prompts-catalog.md`. Never paraphrase from memory when a style has strict compositional or typography guardrails.
3. **Adapt dynamic slots**:
   - Fill visible-fact placeholders (`[TITLE]`, `[word1 / word2 / word3]`, scene focus, or Latin binomial name for #20) directly from the photo.
   - For #04, #10, and #11, never fabricate shooting dates, GPS coordinates, locations, or serial numbers unless provided by the user.
   - For #07 (Vintage Riso Two-Step), run Step 1 (B&W line art) first, then pass the Step 1 image as the sole reference for Step 2 (five-color Riso ink fill).
4. **Deliver**:
   - **Prompt mode**: Output the ready-to-copy prompt block, locked aspect ratio, and optional negative prompt (`3D render, CGI, glossy, neon, artificial rim light, plastic skin, watermark`).
   - **Image generation mode**: Pass the user's reference photo and adapted prompt using the style's locked aspect ratio.

## Gotchas

- **Never overwhelm the user with all 22 choices**: Always narrow to 1 auto-routed pick or at most 3 tailored options based on the uploaded photo.
- **Avoid filter-style outputs**: Styles #01-#04, #08-#09, and #16-#19 require genuine visual distillation and simplification, not applying a filter over original pixels.
- **Respect inverted and two-step layouts**: Style #06 puts the Riso illustration on TOP and the untouched photo on the BOTTOM; Style #07 must run in two sequential passes.
- **Respect aspect ratios**: Use 2:3, 3:4, 3:5 (2:3 fallback if unsupported), or 21:9 (for #22) so negative space and typography breathe properly.
