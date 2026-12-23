# DRIGO — Five-page static digital studio website

A bilingual (Persian/English), responsive static website for DRIGO. No backend, database, form submission, account system or build step is required.

## Pages
- `index.html` — Positioning, service paths, benefits, process preview and portfolio CTA
- `services.html` — Service descriptions, scope examples and deliverables
- `portfolio.html` — Selected project capabilities and project discussion CTA
- `about.html` — Studio overview, collaboration process and team
- `contact.html` — FAQ and direct contact details

## Conversion improvements
- Consistent direct Telegram contact CTA across all pages
- Clear service pathways and calls to action
- Benefits and collaboration steps on the homepage
- Deliverable examples to help visitors understand each service
- Contact preparation checklist (no form)
- Portfolio context to help visitors describe similar needs
- Responsive fixed contact shortcut, keyboard focus and reduced-motion support

## SEO and sharing
- Page-specific titles and meta descriptions
- Open Graph and Twitter card metadata
- Organization structured data
- `robots.txt`, a published `sitemap.xml`, canonical URLs and absolute Open Graph image URLs
- Semantic headings, descriptive internal links and responsive assets

## Deploy
Upload the **contents** of this folder to the root of your static hosting project. Keep all five HTML files, `sitemap.xml`, `robots.txt` and the `assets` folder together. No build command or server-side runtime is required.

## Contact behavior
The site links directly to email, Telegram and Karlancer. The quick-contact CTA opens Telegram. No visitor data is collected or stored by the website.

## SEO configuration in this package
- Public base URL configured: `https://npardis41-lgtm.github.io/drigo-portfolio/`
- `sitemap.xml` lists the five published HTML pages.
- `robots.txt` allows crawling and points to the sitemap.
- Each HTML page has a canonical URL and an absolute `og:url`.
- Open Graph image URLs are absolute.

## Google Search Console — owner action required
The site owner must sign in to [Google Search Console](https://search.google.com/search-console), add the GitHub Pages URL-prefix property, complete Google's ownership verification, then submit `sitemap.xml` and inspect the five page URLs. This package cannot verify ownership or submit the sitemap on the owner's behalf.

## English-language indexing limitation
The language switch currently replaces page text with JavaScript on the same URL and stores the preference in local storage. Search engines therefore do not have a distinct, crawlable English URL for each page. No `hreflang` tags were added because they must point to genuinely separate language URLs. To make English pages independently indexable, create separate English URLs (for example `/en/`, `/en/services.html`, etc.) with matching canonical and reciprocal `hreflang` links. This package intentionally does not restructure the site or change its appearance.

Search ranking is not guaranteed by metadata alone.

## Before public launch
- Verify the listed team names and roles.
- Confirm every portfolio description reflects a real, shareable project and current capabilities.
- Verify email, Telegram and Karlancer links.
- Publish only genuine testimonials and measurable results; none have been invented here.
- Test the site on mobile and desktop after uploading.
