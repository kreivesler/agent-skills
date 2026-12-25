---
name: seo
description: >-
  Use this skill when adding or auditing web page SEO, Google Search snippet
  character limits, SSR metadata, Open Graph, JSON-LD structured data,
  llms.txt, robots.txt, or sitemap.xml.
---

# Web SEO, Structured Data & Indexing

Framework-agnostic standards for search engine visibility, AI discovery (`llms.txt`), and private route protection.

## 1. Google SERP Character Limits

- **Page `<title>`:** Keep between **50 and 60 characters** (maximum `60`) to prevent truncation in Google search results.
- **Meta `<meta name="description">`:** Keep between **120 and 155 characters** (maximum `160`) so the full snippet displays cleanly.

## 2. Public Page Metadata & SSR Rendering

- **Server-rendered metadata for dynamic pages:** For dynamic routes (such as blog posts or product pages), fetch data on the server prior to rendering (e.g., `use_server_future` in SSR) so the initial HTML response returned to crawlers already contains the page-specific `<title>`, `<meta name="description">`, canonical URL, and social tags.
- **Required head tags on every public page:**
  - `<title>` and `<meta name="description">`
  - Open Graph: `og:type` (`website` or `article`), `og:site_name`, `og:title`, `og:description`, `og:url`, `og:image`, `og:locale`
  - Twitter Card: `twitter:card` (`summary_large_image`), `twitter:title`, `twitter:description`, `twitter:image`
  - Canonical link: `<link rel="canonical" href="...">`

## 3. Structured Data (`JSON-LD` / Schema.org)

- Embed `<script type="application/ld+json">` on public pages using Schema.org types matching the page:
  - **Articles / Blog posts:** `BlogPosting` or `Article` (`headline`, `description`, `image`, `url`, `mainEntityOfPage`, `publisher`).
  - **Landing / Product pages:** `Organization`, `WebSite`, or `SoftwareApplication` with consistent public metadata.

## 4. AI Discovery (`llms.txt`)

- Maintain a **content-dense** `public/llms.txt` in structured Markdown with rich, thorough descriptions of the organization, services, products, differentiators, and a complete map of public routes (never a shallow stub):
  - `# Organization / Project Name`
  - `> Clear summary`
  - Public contact and official profile links
  - Detailed categorized sections (`## Services`, `## Products`, `## Public Routes & Docs`) with public URLs only.
- Serve `/llms.txt` explicitly with `Content-Type: text/plain; charset=utf-8`.

## 5. Sensitive Routes (`noindex`), Automatic `sitemap.xml` & Search Setup

- **Private / sensitive routes** (login, registration, dashboards, admin panels, internal user/client routes) must include `<meta name="robots" content="noindex, nofollow">` and must **never** be listed in `robots.txt`, `sitemap.xml`, `llms.txt`, or JSON-LD.
- **Automatic `sitemap.xml` for public routes:** Configure automatic `sitemap.xml` generation (synced with the route registry and/or dynamic content such as blog posts) whenever new public routes are added, served with `Content-Type: application/xml; charset=utf-8` and referenced in `public/robots.txt`.
- **Guide user on Search Console, Bing & Cloudflare:** When preparing or launching a site, remind the user (if not already configured) to:
  1. Verify the domain and submit `sitemap.xml` in **Google Search Console** and **Bing Webmaster Tools**.
  2. Review **Cloudflare** settings (Full/Strict SSL, appropriate cache/bypass rules for `/sitemap.xml` and `/llms.txt`, and WAF/Bot settings configured so legitimate crawlers like Googlebot and Bingbot are not blocked).

## 6. Deep, Natural SEO Content (Site & Blog)

- **Substantial depth (never generic, shallow, or summarized):** Site pages and blog articles must deliver concrete examples, real operational context, and practical depth rather than short, superficial overviews.
- **Multiple sections covering multiple angles:** Structure content into several well-scoped `H2`/`H3` sections addressing distinct facets of the topic (problem, business/technical impact, solution workflow, practical use cases, and next steps) to capture broader organic search intent.
- **Natural keyword distribution:** Weave primary keywords and semantic variations naturally across the title, introduction, headings, and body paragraphs without artificial keyword stuffing.
- **Mandatory anti-AI pre-review:** Before delivering or publishing any site or blog copy, review the full text following the `writing` skill (zero em-dashes, no robotic AI clichés, no empty filler, and natural human cadence).
