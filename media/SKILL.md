---
name: media
description: >-
  Use this skill whenever generating, exporting, or preparing media and
  document files (images, photos, videos, PDFs) for delivery or publication,
  to enforce clean filenames, Fibonacci-based color palettes, and stripped
  AI/tool metadata.
---

# Media, Visual Assets & Metadata Hygiene

Standards for clean file naming, Fibonacci color harmony, and metadata sanitization on all deliverable assets.

## 1. File Naming Rules

- Use clean, professional, descriptive filenames reflecting the organization/project (when defined in the local `AGENTS.md`) and the topic (e.g., `Organization_Topic_Subject.pdf`).
- Never leave random hashes, UUIDs, temporary timestamps, or generic placeholder names (`output.png`, `image_1.jpg`, `untitled.pdf`).

## 2. Metadata Sanitization & Attribution

1. **Strip tool and AI traces:** Remove all traces of generation tools, intermediate editors, or AI models from embedded metadata (`EXIF`, `XMP`, `IPTC`, `PDF Info`, `MP4`/video tags).
2. **Apply project-defined ownership:** Populate Author/Creator and Rights/Copyright fields exclusively with the official details defined in the current project's `AGENTS.md` (or project config). Never hardcode unrelated organization names or leave third-party tool signatures.
3. **Verify before delivery:** Inspect the final file's metadata tags to confirm no tool/AI remnants remain.

## 3. Fibonacci & Golden Ratio Color Palettes

- **Respect brand palettes first:** Follow the project's official palette when defined in the local `AGENTS.md`, using Fibonacci ratios to balance surface proportions and contrast.
- **Color distribution by Fibonacci / Golden Ratio (~62% / 24% / 14% or ~55% / 34% / 11%):**
  - **Dominant base / background (~60–62%):** Clean, breathable primary surface.
  - **Secondary / structural (~24–34%):** Cards, panels, borders, and supporting elements.
  - **Accent / focal (~10–14%):** Reserved strictly for key metrics, highlights, or primary CTAs.
- **Harmonic hue progression (`137.5°` golden angle):** When building a new palette from scratch for media assets, derive hue or tonal steps using Fibonacci intervals or the golden angle (`137.5°`) to achieve natural visual balance and clear contrast.

## 4. Fibonacci Visual Composition & Layout

- **Phi Grid (`38.2% / 23.6% / 38.2%`):** Place primary focal elements (subject, product UI, key metric, or headline) along golden-ratio intersections rather than dead center.
- **Golden Spiral flow:** Guide the viewer's eye naturally by anchoring the focal hook in the dense curve of the spiral and leaving the outer area clean.
- **Negative-space ratio (`~61.8%` open / `~38.2%` content):** Keep most of the canvas breathable so graphics scan cleanly in feeds and thumbnails.
- **Fibonacci spacing rhythm (`8, 13, 21, 34, 55, 89` px):** Use Fibonacci numbers for padding, gaps, margins, and corner radii to maintain consistent visual proportion.

## 5. Typography Scale, Contrast & Safe Margins

- **Proportional type scale:** Use a clear ratio between headings and body text (e.g., `1.5x`–`1.618x`) to keep visual hierarchy scannable.
- **Safe margins:** Keep generous padding around edges so text and key elements are never clipped in thumbnails, social previews, or mobile crops.
- **WCAG contrast:** Maintain readable contrast (`>= 4.5:1` for normal text and `>= 3:1` for large headings), especially over dark backgrounds, gradients, or photos.

## 6. Formats, Optimization & Visual QA

- **Web & Open Graph images:** Export as `WebP` (or lightweight `PNG`) in standard ratios (`1200x630` for OG or `16:9`), compressed without losing sharpness.
- **Videos:** Export `MP4` (`H.264` + `AAC`) with `faststart` enabled for fast web playback.
- **Documents:** Export `PDF` with embedded fonts and crisp vector/image resolution.
- **Final visual review:** Inspect the exported asset before delivery to confirm there is no clipped text, generation artifact, misaligned layout, or blur on small screens.
