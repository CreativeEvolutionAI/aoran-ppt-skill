# Aoran PPT 默认配置

用户没有给出更强偏好时使用。

```yaml
output:
  primary: "图像化 PPTX"
  include_images_zip: true
  include_html: "可选，先完成 PPTX 和图片包"
  aspect_ratio: "16:9"
  visible_page_numbers: false

workflow:
  require_outline_confirmation: true
  sample_before_full_generation: "仅在用户要求时"
  preserve_original_generated_images: true

style:
  default_palette: "黑色、金色、少量紫色"
  typography: "大标题，清晰短标签"
  density: "信息充实，但不要小字"
  visual_language: "科技线框、系统图、卡片、矩阵、时间线、证据墙"

privacy:
  public_examples: "只用通用案例"
  confidential_content: "公开发布前删除或匿名化"
```

## 提示词骨架

```text
Create a 16:9 full-slide presentation image.
Language: Chinese. Use crisp, accurate, readable Chinese typography.
Style: [颜色和视觉方向].
Layout: [封面/框架/时间线/矩阵/流程/对比/图表/结尾].
Main title: [准确标题]
Subtitle: [准确副标题]
Content labels: [准确短标签]
Visual: [图表/照片/信息图描述]
Do not include page numbers, slide numbers, pagination, footer counters, watermarks, or irrelevant logos.
```
