# Rockin D Gunworks, LLC

Static single-page website for **Rockin D Gunworks, LLC** (`rockindgunworks.com`), a licensed FFL gunsmith in Palmer, Texas.

## Structure

- `index.html` — Main landing page, SEO/Open Graph metadata, `LocalBusiness` JSON-LD, and inline UI script.
- `CNAME` — Custom domain configuration for GitHub Pages (`rockindgunworks.com`).
- `robots.txt` & `sitemap.xml` — Search engine crawling metadata.
- `images/` — Active images referenced by `index.html`:
  - `dwayne-bench-hero.jpg` (hero background)
  - `dwayne-bench.jpg` (about section)
  - `dwayne-door-portrait-graphite.jpg` (contact card)
  - `og-share-graphite.jpg` (social share preview, 1200×630)

## Notes & Next Steps

- **Higher-resolution photos:** When higher-res originals are available, swapping `dwayne-bench-hero.jpg` (currently 600×424) and `dwayne-door-portrait-graphite.jpg` (currently 410×337) will sharpen desktop/retina rendering.
- **Online quote form:** The `#contact` section uses direct Call, Text, and Directions links so visitors don't lose messages before a shop inbox is connected. To re-enable a form later, connect it to a static form endpoint (e.g., Formspree, Web3Forms, or Basin).
- **Tailwind CSS:** Styles currently load via the Tailwind Play CDN for zero-build simplicity. If traffic grows, compiling a minimal static CSS bundle removes the runtime CDN overhead.
