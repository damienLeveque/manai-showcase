# Manai — Proprietary AI Localization Suite

Manai is a private engineering build focused on automating manga, manhwa, and webtoon localization workflows using AI-assisted image processing, OCR, translation, inpainting, and typesetting.

> Source code is private. This repository acts as a public technical showcase of the project architecture and engineering direction.

![Manai Showcase](./assets/manai-cover.png)

## Engineering Scope

Manai is designed as an end-to-end localization workflow platform:

- OCR and text detection
- Speech bubble / text region processing
- AI-assisted translation
- Image cleaning and inpainting
- Typesetting and text styling
- Export-ready localized pages
- Distributed backend orchestration

## Architecture

The system is built around a distributed AI pipeline where multiple services handle specialized tasks:

```txt
Upload Page
   ↓
Text Detection / OCR
   ↓
Image Cleaning / Inpainting
   ↓
Translation
   ↓
Typesetting & Styling
   ↓
Rendered Localized Page
   ↓
Export
```
