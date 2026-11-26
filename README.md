# Hours Calculator Page

Target keyword: **hours calculator**

## Files

| File | Purpose |
|------|---------|
| `index.html` | Single-file landing page with luxury gold theme, animations, and a 1,000+ word SEO article |
| `robots.txt` | Allows all crawlers and points to the sitemap |
| `sitemap.xml` | Lists the page URL for search engines |
| `README.md` | This guide |

## Deployment

1. Upload `index.html` to the folder `/hours-calculator/` on your server, so the file is served at `https://sumhours.com/hours-calculator/`.
2. Upload `robots.txt` and `sitemap.xml` to the site root (`https://sumhours.com/robots.txt` and `https://sumhours.com/sitemap.xml`).
3. Open Google Search Console, add the property, and submit `https://sumhours.com/sitemap.xml`.

If your domain or folder differs, search and replace `https://sumhours.com/hours-calculator/` in `index.html`, `sitemap.xml` and the `robots.txt` sitemap line.

## Design Notes

- Dark luxury theme with gold accents (`#d4af37`) and serif headings.
- Animated hero clock, floating gold particles, shimmering headline, and scroll-reveal sections.
- All images are inline SVG, so they load instantly with no external requests.
- Respects `prefers-reduced-motion` for users who want less animation.

## SEO Notes

- One `<h1>` with the target keyword, and descriptive `<h2>` and `<h3>` sections.
- Meta title, description, canonical URL, Open Graph tags, and Article schema (JSON-LD).
- Semantic HTML: `<main>`, `<figure>`, `<figcaption>`, `<table>` with scoped headers, and `role="img"` with `aria-label` on SVGs.
- The only link on the page is the anchor text **"Click Here"** in the second paragraph, pointing to `https://sumhours.com/hours-calculator/`.
- No phone number or call button is included.
