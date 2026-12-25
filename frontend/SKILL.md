---
name: frontend
description: >-
  Use this skill when designing or reviewing UI layouts, Tailwind CSS styling,
  semantic HTML, intent-driven user flows, spacing/typography scales, Iconify
  CSS icons, media accessibility, or i18n-ready text separation across any web
  or desktop frontend.
---

# Frontend UI, Design System & Accessibility

Framework-agnostic standards for clean utility interfaces, Tailwind CSS styling, semantic HTML, intent-driven UX, and translation-ready structure.

## 1. Intent-Driven UX & Semantic HTML

- **Map user intents first:** Before designing a screen or component, identify the concrete actions the user wants to accomplish there (e.g., search, filter, create, review, confirm, export) and make the primary path obvious with minimal friction.
- **Progressive disclosure:** Show what serves the primary intent upfront; keep secondary or advanced controls inside drawers, modals, or menus.
- **Action feedback & safety:** Give immediate feedback for every action (inline button loading, useful empty states, actionable sanitized errors, and confirmation before destructive actions).
- **Strict semantic HTML:** Always use semantic landmarks and native interactive elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<form>`, `<label>`, `<button>`, `<a>`). Never use generic `<div>` or `<span>` for clickable controls or structural landmarks, and keep heading levels sequential (`h1` to `h2` to `h3`).

## 2. Styling, Visual Hierarchy & Clean Utility UI

- **Tailwind CSS by default:** Use Tailwind CSS utility classes for layout, spacing, typography, and colors instead of ad-hoc custom CSS.
- **Clean Utility aesthetic:** Use neutral surfaces with crisp `1px` low-contrast borders (`border-slate-200` on light, `border-white/10` on dark) rather than heavy drop shadows or excessive gradients, differentiating hierarchy via font weight and contrast.
- **60-30-10 / Golden Ratio color balance:** Keep ~60% neutral dominant background/whitespace, ~30% secondary surfaces (cards, sidebars, borders), and ~10% primary accent color reserved strictly for primary CTAs and active states.
- **Single focal point per section:** Give each screen or fold one clear primary focus and at most one solid primary CTA per block so actions never compete.
- **Geometric consistency:** Keep border-radius values consistent across sibling controls (inputs, buttons, cards).
- **Eyebrow labels instead of tag pills:** Never use decorative pill-shaped tag badges (`rounded-full` tag stacks). Use a clean uppercase eyebrow label with wide letter-spacing above headings when categorization is needed.
- **Icons via Iconify CSS:** Never use generic/decorative emojis or ad-hoc inline SVGs. Use **Iconify CSS classes** (e.g., `heroicons--*`, `lucide--*`, `devicon-plain--*` from `iconify.css`) styled with `currentColor` and size utility classes.

## 3. Spacing, Typography & Responsive Polish

- **Mathematical spacing rhythm:** Use a consistent spacing scale (Fibonacci `8, 13, 21, 34, 55, 89` px or a strict `4/8px` grid) for padding, gaps, and margins instead of arbitrary ad-hoc values.
- **Typographic scale & measure:** Maintain a clear ratio (`1.25x` to `1.618x`) between body text, subheadings, and headings, and cap body paragraph width around `60ch`–`75ch` for readability.
- **Grid alignment & mobile-first:** Align sections to a consistent container grid, enforce minimum `44x44px` touch targets on mobile, and prevent accidental horizontal overflow.
- **Complete UI states & crisp transitions:** Always design `hover`, accessible `focus-visible`, `disabled`, `loading`, and clean `empty` states with fast, subtle transitions (`150ms`–`200ms`).

## 4. Copy & Localization Separation

- **Separate UI text for translation (i18n-ready):** Keep user-facing strings decoupled from UI layout/components (in dedicated locale dictionaries, copy modules, or message maps) so the interface can be translated cleanly without hunting through markup.
- **Prevent browser auto-translate interference:** When configuring app-level i18n, set `<html lang="...">` to match the active locale and include `<meta name="google" content="notranslate">` (and/or `translate="no"` on i18n-managed containers) so Chrome's automatic translator does not override translated copy or corrupt reactive DOM nodes.
- **Copy style:** Follow the `writing` skill for all user-facing strings (no em-dashes, no internal tech jargon, no redundant copy).

## 5. Media Accessibility

- **Images (`<img>`):** Always provide a clear, descriptive `alt` attribute (or `alt=""` strictly for purely decorative images).
- **Videos (`<video>`):** Always include accessible metadata/labels (`aria-label` or `title`), fallback text, and captions/subtitles (`<track>`) or a short text description when conveying information.
