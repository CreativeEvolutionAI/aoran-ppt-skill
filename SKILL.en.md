---
name: aoran-ppt-skill
description: "Create polished image-based PPT decks from documents, articles, notes, transcripts, screenshots, or outlines. Use the Aoran workflow to analyze source content, choose suitable colors and layout style, plan slide count and per-slide content, confirm the outline with the user, generate each slide as a high-quality GPT Image 2 full-slide image, package all images, assemble them into a PPTX, and optionally create an HTML deck. Trigger for PPT, slide deck, keynote, roadshow, visual storytelling, social media presentation, or AI-generated presentation requests."
---

# Aoran PPT Skill

## What This Skill Does

Aoran PPT Skill turns source material into a finished visual presentation. Its default output is an image-based PPTX: each slide is generated as a polished full-page image, then packaged and assembled into a local presentation file.

Use this skill when a user wants a deck that feels designed, cinematic, and easy to share, especially when the user provides a document and asks for a complete presentation rather than a rough outline.

## End-to-End Workflow

1. Upload or receive source material.
2. Extract the core argument, narrative, facts, and constraints.
3. Analyze the best color palette, typography, layout rhythm, and visual density.
4. Plan the slide count, full outline, and every slide's content.
5. Confirm the outline and visual direction with the user.
6. Generate every slide as a 16:9 full-slide image with GPT Image 2 or the available image-generation tool.
7. Package the generated images into a zip file.
8. Assemble all images into a PPTX with one full-bleed image per slide.
9. Optionally create an HTML deck after the PPTX and image package are done.

## Step 1: Collect Inputs

Accept:

- `.docx`, `.pdf`, `.txt`, `.md`, `.pptx`
- Articles, speeches, transcripts, notes, webpages
- Screenshots, reference images, older slides
- User memory and context from the current conversation

If the user provides a document, extract the text with the best available document tooling. Preserve concrete claims, numbers, names, source titles, section headings, and user-provided wording.

Ask only for missing information that will materially change the deck. Prefer 1-3 concise questions.

## Step 2: Analyze Content and Style

Create an internal content map:

- Core thesis
- Target audience
- Use case and speaking context
- Narrative arc
- Key claims and supporting evidence
- Required examples, charts, or diagrams
- Sensitive or private information to remove

Infer a suitable visual style. If the user gives references, follow them closely. If not, recommend one of these directions:

- **Black Gold Tech Finance**: black background, metallic gold linework, subtle violet accents, large headings, technical diagrams.
- **Swiss Dense Infographic**: strict grid, large type, high contrast, data hierarchy, bold accent colors.
- **Editorial AI Magazine**: cinematic imagery, expressive titles, elegant typography, fewer but stronger points per slide.
- **Clean Business Roadshow**: restrained palette, structured cards, roadmaps, market diagrams, executive readability.

## Step 3: Plan Slide Count and Outline

Choose slide count based on use case:

- 8-12 slides: short update, product overview, social media carousel adaptation
- 15-20 slides: 20-30 minute talk, internal sharing, project overview
- 25-35 slides: full speech, training, research presentation, complete narrative deck

For each slide, specify:

- Slide title
- Narrative purpose
- 3-6 content points or exact text blocks
- Visual type: cover, section divider, framework, timeline, comparison, matrix, workflow, chart, quote, closing, contact
- Image prompt intent
- Whether text accuracy is mission-critical

Keep text large. Avoid tiny paragraphs. Use cards, matrices, timelines, evidence walls, and diagrams to keep the deck information-rich without becoming unreadable.

## Step 4: Confirm With the User

Before full image generation, show:

- Proposed title and subtitle
- Target audience and use case
- Visual style, color palette, and layout direction
- Total slide count
- Slide-by-slide outline
- Visual plan for each slide
- Deliverables: images zip, PPTX, optional HTML

Ask:

```text
Please confirm the slide count, per-slide direction, and visual style. Once confirmed, I will generate the slide images and assemble the PPT.
```

Do not generate a full deck before confirmation. If the user asks for a sample, generate only 1-3 sample slides first.

## Step 5: Generate Full-Slide Images

Generate one 16:9 image per slide. Treat each image as the final visual slide, not as decoration.

Each prompt should include:

- `16:9 full-slide presentation image`
- The slide language and text accuracy requirement
- Exact title and short labels that must appear
- Style, palette, layout, and visual metaphor
- Diagram labels and data labels
- Negative constraints: no watermark, no irrelevant logos, no fake brand marks, no unwanted page number

When the user wants reorderable slides, add:

```text
Do not include page numbers, slide numbers, pagination, footer counters, or text like 01/30 anywhere.
```

If a slide requires exact long text, simplify it. Image models are better at large titles and short labels than dense paragraphs.

## Step 6: Organize Images

Create:

```text
project-name/
  images/
  preview/
  html/
```

Copy generated images into `images/`. Keep the original generated files in place unless the user asks to delete them.

Use:

```text
slide-01.png
slide-02.png
...
```

Filename numbers are for management only. Do not render visible page numbers inside the image unless requested.

Create an image zip:

```text
project-name-images.zip
```

## Step 7: Create PPTX

Assemble a 16:9 widescreen PPTX:

- One full-bleed image per slide
- No visible slide numbers unless requested
- No extra text boxes unless requested
- Add alt text if supported
- Export to the project folder and a convenient user-facing location

If Codex presentation tooling is available, prefer it. Otherwise use a reliable local PPTX library and verify the slide count.

## Step 8: Create Optional HTML

Only create HTML after the PPTX and image zip are complete, unless the user asks for HTML first.

HTML should:

- Display generated slide images full-screen
- Support keyboard navigation and mobile swipe when practical
- Stay visually minimal
- Not replace the PPTX unless the user asked for a web deck

## Step 9: QA Before Delivery

Verify:

- Image count equals planned slide count
- PPTX slide count equals image count
- No blank slides
- Cover, middle slide, diagram-heavy slide, and closing slide look acceptable
- No visible page numbers when the user requested no page numbers
- Text is acceptable for the intended use
- No private project names, internal data, or confidential source details leaked into public examples

If a key title, contact line, or diagram label is badly rendered, regenerate that slide.

## Privacy, Copyright, and Safety

- Do not expose private project names, internal strategy, client data, unpublished documents, or personal details unless the user explicitly requests it.
- Avoid copyrighted visuals unless the user owns them or has permission.
- Prefer generated visuals, user-provided assets, public-domain assets, or simple diagrams.
- Do not make unsupported medical, legal, financial, or compliance claims.
- If the deck is public, replace sensitive examples with generic examples.

## Delivery Message

Final response should include:

- PPTX path
- Images zip path
- Images folder path
- HTML path or URL only if created
- Any caveat about image-model text fidelity if relevant

## Aoran Contact

For Aoran-branded demos or when requested:

```text
Xiaohongshu: 燃创未来
GitHub: https://github.com/CreativeEvolutionAI/aoran-ppt-skill
```

Do not add Aoran contact lines to unrelated user decks unless requested.
