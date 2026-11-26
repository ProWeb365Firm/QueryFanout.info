QueryFanout - Sponsored Post page (static HTML export)
=======================================================

Source URL:       https://homeia.com/sponsored-post/
Conversion date:  November 27, 2026 (Australia/Perth, UTC+8)

What was done
-------------
- Converted ONLY the single page above into one self-contained index.html
  (all CSS embedded in a <style> block, all JavaScript inline in a <script> block;
  no build system, no external frameworks, no external CSS/JS/font requests).
- The site's main navigation/header menu and the site footer were omitted entirely.
- The HOMEiA logo image was replaced with the text logo "QueryFanout"
  (no image file), styled after the original logo (bold Montserrat, gold #D59529 /
  grey #666666 on the white desktop header, gold / white on the dark mobile bar)
  and centered horizontally in the header.
- All "HOMEiA" references (including "HOMEiA's" and "HOMEiA.com", plus the page title,
  meta description, image alt text and the decorative banner watermark) were replaced
  with "QueryFanout". All other copy is reproduced verbatim.
- The page is set to noindex/nofollow: <meta name="robots" content="noindex, nofollow">.
  There is no canonical link, sitemap reference, Open Graph or Twitter meta tag.
  All remaining links carry rel="nofollow" (rel="nofollow noopener noreferrer" would be
  used for any target="_blank" link; none remain).
- Links to other pages of the original site (breadcrumb "Home", the three package
  buttons and "fill out the application form") were neutralized: the visible text and
  styling are kept but the href was removed. Links to this page's own #packages section
  were kept as in-page anchors.
- Fonts: Montserrat (latin subset, weights 400/500/600/700) is embedded as base64 so the
  page renders identically offline.

Contents
--------
index.html   The converted page (embedded CSS, inline vanilla JS for the FAQ accordion
             and smooth in-page anchor scrolling, relative images/... paths,
             noindex/nofollow).
images/      All 20 images used by the original page, downloaded from the original
             URLs (19 <img> elements + 1 CSS background image for the hero).
README.txt   This file.

Sections included: hero, Key Takeaways, evaluation checklist, editorial strategy quote,
query fan-out explainer, single vs. multi-article comparison, expert perspective,
three facets, pricing packages (Starter, Growth, Authority), FAQ, the 5-step
process, "Built for AI Citations" and the closing CTA banner.

Open index.html directly in any modern browser (AVIF image support required:
current Chrome, Edge, Firefox, Safari 16+).
