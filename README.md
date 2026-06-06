# Aoran PPT Skill

Turn any document into a cinematic, image-based PPT deck.

**Aoran PPT Skill** is a workflow for Codex and agent builders who want to create beautiful presentations from real source material: documents, notes, articles, transcripts, screenshots, or outlines.

Instead of stopping at a text outline, this skill helps an agent plan the deck, confirm the story with the user, generate each slide as a polished GPT Image 2 visual, package all images, assemble them into a PPTX, and optionally create an HTML deck.

中文说明见下方。

## Why People Use It

- Make decks that look designed, not templated.
- Turn long documents into clear visual stories.
- Generate full-slide AI visuals instead of generic stock images.
- Keep the user in control with a required outline confirmation step.
- Deliver both a PPTX and a zipped image pack.
- Support optional HTML output after the PPTX is complete.

## What It Produces

```text
project-name/
  images/
    slide-01.png
    slide-02.png
  preview/
  html/
  project-name-images.zip
  project-name.pptx
```

## One-Line Install

```bash
mkdir -p ~/.codex/skills && git clone https://github.com/CreativeEvolutionAI/aoran-ppt-skill.git ~/.codex/skills/aoran-ppt-skill
```

## One-Line Invocation

```text
Use $aoran-ppt-skill to turn my document into a polished image-based PPT deck. First confirm the outline with me, then generate the slides, package the images, create a PPTX, and optionally create HTML.
```

## Privacy and Safety

This public repository does not include private project materials, client work, internal strategy, unpublished documents, or personal project details. The skill tells agents to anonymize sensitive examples and avoid copyrighted visuals unless the user owns or authorizes them.

## 中文介绍

**Aoran PPT Skill** 可以把文档、文章、笔记、访谈稿、截图或大纲，变成一套图像化、电影感、信息密度充实的 PPT。

它不是简单生成文字大纲，而是让 agent 按完整流程工作：

1. 上传或读取文档。
2. 分析内容主线和适合的颜色/排版风格。
3. 规划整体页数、大纲和每页内容。
4. 先让用户确认大纲和视觉方向。
5. 调用 GPT Image 2 或可用生图工具，逐页生成 16:9 整页图片。
6. 打包全部图片。
7. 把图片整合成 PPTX。
8. 可选创建 HTML。

## 一键安装

```bash
mkdir -p ~/.codex/skills && git clone https://github.com/CreativeEvolutionAI/aoran-ppt-skill.git ~/.codex/skills/aoran-ppt-skill
```

## 一句话调用

```text
使用 $aoran-ppt-skill 把我的文档做成一套精美的图像化 PPT。请先确认大纲，再逐页生成图片，打包图片，创建 PPTX，并可选创建 HTML。
```

## 关注 Aoran

欢迎关注小红书：**燃创未来**

GitHub: <https://github.com/CreativeEvolutionAI/aoran-ppt-skill>
