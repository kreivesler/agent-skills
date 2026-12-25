---
name: frontend
description: >-
  Use this skill when designing or reviewing UI layouts, visual hierarchy,
  spacing/typography scales, Iconify CSS icons, media accessibility, or
  i18n-ready text separation across any web or desktop frontend.
---

# Frontend UI, Design System & Accessibility

Framework-agnostic standards for minimalist, mathematically consistent interfaces, Iconify icons, accessible media, and translation-ready UI structure.

## 1. Visual Hierarchy, Color & Proportions

- **60-30-10 / Golden Ratio color balance:** Keep ~60% neutral dominant background/whitespace, ~30% secondary surfaces (cards, sidebars, subtle borders), and ~10% primary accent color reserved strictly for primary CTAs and active states.
- **Single focal point per section:** Give each screen or fold one clear primary focus and at most one solid primary CTA per block so actions never compete.
- **Subtle surfaces & geometric consistency:** Prefer crisp `1px` low-contrast borders and gentle layer contrast over heavy drop shadows or excessive gradients. Keep border-radius values consistent across sibling controls (inputs, buttons, cards).
- **Eyebrow labels instead of tag pills:** Never use decorative pill-shaped tag badges (`rounded-full` tag stacks). Use a clean uppercase eyebrow label with wide letter-spacing above headings when categorization is needed.
- **Icons via Iconify CSS:** Never use generic/decorative emojis or ad-hoc inline SVGs. Use **Iconify CSS classes** (e.g., `heroicons--*`, `lucide--*`, `devicon-plain--*` from `iconify.css`) styled with `currentColor` and size utility classes.

## 2. Spacing, Typography & Responsive Polish

- **Mathematical spacing rhythm:** Use a consistent spacing scale (Fibonacci `8, 13, 21, 34, 55, 89` px or a strict `4/8px` grid) for padding, gaps, and margins instead of arbitrary ad-hoc values.
- **Typographic scale & measure:** Maintain a clear ratio (`1.25x` to `1.618x`) between body text, subheadings, and headings, and cap body paragraph width around `60ch`–`75ch` for readability.
- **Grid alignment & mobile-first:** Align sections to a consistent container grid, enforce minimum `44x44px` touch targets on mobile, and prevent accidental horizontal overflow.
- **Complete UI states & crisp transitions:** Always design `hover`, accessible `focus-visible`, `disabled`, `loading`, and clean `empty` states with fast, subtle transitions (`150ms`–`200ms`).

## 3. Copy & Localization Separation

- **Separate UI text for translation (i18n-ready):** Keep user-facing strings decoupled from UI layout/components (in dedicated locale dictionaries, copy modules, or message maps) so the interface can be translated cleanly without hunting through markup.
- **Copy style:** Follow the `writing` skill for all user-facing strings (no em-dashes, no internal tech jargon, no redundant copy).

## 4. Media Accessibility

- **Images (`<img>`):** Always provide a clear, descriptive `alt` attribute (or `alt=""` strictly for purely decorative images).
- **Videos (`<video>`):** Always include accessible metadata/labels (`aria-label` or `title`), fallback text, and captions/subtitles (`<track>`) or a short text description when conveying information.
