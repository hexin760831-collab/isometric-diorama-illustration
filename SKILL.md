---
name: isometric-diorama-illustration
description: 将实景照片转换为极简等距微缩景观手绘插画（带暖米白留白背景、浮空建筑或风景剖面底座，以及杂志风居中标题排版）。适用于所有支持参考图生图的 AI 平台（Gemini、ChatGPT、支持生图插件的 Claude/Cursor 等）。当用户上传照片并要求转绘成微缩插画、等距切片图、手绘风景卡片、建筑插画海报或同款处理效果时触发。
---

# Isometric Diorama Illustration

Transform real-world photos of architecture, gardens, terraces, interiors, or landscapes into refined isometric miniature diorama illustrations styled like minimalist editorial study cards.

## When to Use

- The user uploads a photo and asks to convert it into an isometric diorama, miniature architectural illustration, or study-card style poster.
- The user asks for the "photo to miniature hand-drawn slice illustration" effect.
- The user wants a cohesive series of travel, architecture, home, or landscape study illustrations from their photos.

## Steps

1. **Analyze the uploaded photo**
   Identify the core focal subject (e.g., a house, terrace furniture, flower slope, room corner, tree canopy, or coastline) and 1-3 supporting environmental elements that define the mood (e.g., dappled tree shadows, distant mountain ridge, morning mist, a small moon, or a slice of ocean). Mentally strip away visual clutter such as background buildings, messy foliage edges, stray power lines, or full-bleed skies.

2. **Craft the editorial typography**
   Unless the user provides custom text or asks to omit text/numbering, compose a two-line centered caption matching the scene's mood:

   - **Main Title**: 2-3 poetic English words in all-caps classic serif font with wide letter spacing (e.g., `UNDER THE CANOPY`, `ALPINE PAUSE`, `LAST LIGHT HOME`).
   - **Subtitle**: A clean study label in smaller all-caps sans-serif font with wide letter spacing, following the pattern `01 / [THEME] STUDY` (e.g., `04 / GARDEN STUDY`, `05 / TERRACE STUDY`, `03 / COAST STUDY`). If the user asks to omit numbers, use `[THEME] STUDY` only (e.g., `GARDEN STUDY`). If the user requests Chinese text or no text at all, follow their preference.

3. **Generate the illustration (Platform-Agnostic)**
   Use the platform's native image generation / image-to-image capability with the user's uploaded photo as the visual reference (if the current environment has no image generation tool available, output the complete, ready-to-paste image prompt below for the user to run in their preferred generator). Build a clear, structured prompt that enforces all visual pillars of this style:

   - **Composition**: A floating 3/4 isometric miniature diorama slice of the scene from the reference photo, resting on a neat, thin rectangular or diamond-shaped terrain or room cross-section base with clean edges. Centered on a solid warm off-white / cream paper background (`#F8F6F0`) with generous whitespace all around. (Specify `3:4` vertical aspect ratio by default unless the user requests another ratio.)
   - **Subject Fidelity & Simplification**: Faithfully preserve the architecture, furniture, people/pets, terrain slope, and key trees/mountains from the photo, but simplify complex textures into clean geometric planes and stylized foliage. If the photo has distant mountains, ocean, or a twilight horizon, crop them cleanly to rise directly behind or align with the back edges of the isometric base.
   - **Art Style**: 2D hand-drawn minimalist editorial architectural illustration combining crisp, thin dark-brown ink linework with soft, flat-to-gouache cel shading. Use a cohesive, muted, low-saturation natural color palette. Preserve signature lighting details like gentle dappled shadows on walls, floor, or grass.
   - **Typography**: Place the crafted Main Title and Subtitle neatly centered below the diorama in muted dark charcoal/warm gray, with generous breathing room. Do not render hex color codes or quotation marks around the title.
   - **Clean Output**: No watermarks, no outer frames or borders, no photorealistic 3D rendering, and no full-bleed background sky.

4. **Deliver and offer light iteration**
   Present the generated image directly. Briefly note the title used and offer quick adjustments (such as removing the series number, switching to Chinese typography, keeping or removing a specific element, or changing the aspect ratio).

## Gotchas

- **Avoid full-bleed backgrounds**: The signature look comes from isolating the scene onto a floating isometric base against a clean warm-ivory canvas. Never keep the original full sky or surrounding clutter.
- **Avoid 3D-render plastic look**: Keep the rendering firmly in 2D hand-drawn ink-and-gouache editorial illustration rather than glossy 3D clay or CGI.
- **Keep text clean and understated**: Typography should feel like a quiet magazine print (small, tracked-out, centered, no stray quotes), never oversized or flashy.
