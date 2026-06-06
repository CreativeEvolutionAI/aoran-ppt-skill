---
name: aoran-ppt-skill
description: "Create polished image-based PPT decks from documents, articles, notes, transcripts, screenshots, or outlines. Use the Aoran workflow to analyze source content, choose suitable colors and layout style, plan slide count and per-slide content, confirm the outline with the user, generate each slide as a high-quality GPT Image 2 full-slide image, package all images, assemble them into a PPTX, and optionally create an HTML deck. Trigger for PPT, slide deck, keynote, roadshow, visual storytelling, 小红书/公众号分享素材, or AI-generated presentation requests."
---

# Aoran PPT Skill

## Language

Use the user's language by default.

- English full version: `SKILL.en.md`
- 中文完整版本：`SKILL.zh-CN.md`

If you need a compact workflow, follow the bilingual rules below. If you need more detail, read the full version that matches the user's language.

## Core Workflow

1. Read the uploaded document or source material.
2. Extract the real argument, audience, structure, important facts, and sensitive constraints.
3. Analyze the best color palette, visual style, typography, and layout rhythm for the content.
4. Plan total slide count, narrative outline, and each slide's title, content, and visual type.
5. Confirm the full outline with the user before generating a full deck.
6. Generate each slide as a 16:9 full-slide image with GPT Image 2 or the available image-generation tool.
7. Copy generated images into a project folder and package them as a zip.
8. Assemble all images into a PPTX with one full-bleed image per slide.
9. Optionally create an HTML version after the PPTX and image package are complete.

## Mandatory Confirmation Gate

Before full image generation, show the user:

- Title and subtitle
- Audience and use case
- Visual style, color palette, and layout direction
- Total page count
- Slide-by-slide outline
- Visual plan for charts, diagrams, images, matrices, timelines, or workflows
- Deliverables: images zip, PPTX, optional HTML

Then ask:

```text
请确认：页数、每页标题/内容方向、视觉风格是否可以。我确认后再开始逐页生图并整合 PPT。
```

For English users:

```text
Please confirm the slide count, per-slide direction, and visual style. Once confirmed, I will generate the slide images and assemble the PPT.
```

Do not generate the full image deck before confirmation. If the user asks for a sample first, generate only 1-3 sample slides.

## Image Prompt Rule

Each slide prompt should include:

- `16:9 full-slide presentation image`
- Language and text accuracy requirement
- Exact title and short labels to render
- Style, palette, layout, and visual metaphor
- Diagram labels if relevant
- Negative constraints such as no watermark, no fake logo, no unwanted page number

When slides must be easy to reorder, include:

```text
Do not include page numbers, slide numbers, pagination, footer counters, or text like 01/30 anywhere.
```

## Output Rule

Create a project folder like:

```text
project-name/
  images/
  preview/
  html/
```

Use numbered filenames for management:

```text
slide-01.png
slide-02.png
...
```

The numbers are filenames only. Do not render them inside images unless the user explicitly wants visible page numbers.

Final delivery should include:

- PPTX path
- Images zip path
- Images folder path
- HTML path or URL only if created

## Privacy and Safety

- Do not expose private project names, confidential documents, client names, unpublished strategy, internal data, or personally identifying details unless the user explicitly wants them included.
- Avoid copyrighted visuals unless the user owns them or provides permission. Prefer generated visuals, user-provided assets, public-domain assets, or simple diagrams.
- Do not present AI-generated content as verified fact. Preserve source uncertainty and ask for confirmation when claims are sensitive.
- If a source contains regulated, medical, legal, financial, or compliance-sensitive content, keep outputs conservative and avoid making unsupported advice claims.

## Aoran Contact

For Aoran-branded demos or when the user requests it, the closing slide or README may include:

```text
小红书：燃创未来
GitHub: https://github.com/CreativeEvolutionAI/aoran-ppt-skill
```

Do not add Aoran contact lines to unrelated user decks unless requested.
