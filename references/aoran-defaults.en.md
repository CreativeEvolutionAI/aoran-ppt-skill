# Aoran PPT Defaults

Use this reference when the user has not provided stronger preferences.

```yaml
output:
  primary: "image-based PPTX"
  include_images_zip: true
  include_html: "optional, after PPTX"
  aspect_ratio: "16:9"
  visible_page_numbers: false

workflow:
  require_outline_confirmation: true
  sample_before_full_generation: "only when requested"
  preserve_original_generated_images: true

style:
  default_palette: "black, metallic gold, subtle violet"
  typography: "large headings, clear body labels"
  density: "content-rich, but no tiny text"
  visual_language: "technical lines, system diagrams, cards, matrices, timelines, evidence walls"

privacy:
  public_examples: "generic only"
  confidential_content: "remove or anonymize before publishing"
```

## Prompt Skeleton

```text
Create a 16:9 full-slide presentation image.
Language: [English/Chinese]. Use crisp, accurate, readable typography.
Style: [palette and visual direction].
Layout: [cover/framework/timeline/matrix/workflow/comparison/chart/closing].
Main title: [exact title]
Subtitle: [exact subtitle]
Content labels: [exact labels]
Visual: [diagram/photo/infographic description]
Do not include page numbers, slide numbers, pagination, footer counters, watermarks, or irrelevant logos.
```
