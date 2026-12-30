# Rockin D Gunworks, LLC

Static single-page website for **Rockin D Gunworks, LLC** (`rockindgunworks.com`), a licensed FFL gunsmith in Palmer, Texas.

## Structure

- `index.html` — Main landing page, custom **Rockin' D** inline SVG brand mark, SEO/Open Graph metadata, `LocalBusiness` JSON-LD, and lightweight menu script.
- `styles.css` — Custom vanilla CSS design system (aged parchment, blued-steel iron, rust/copper, weathered brass). Zero CSS/JS frameworks or icon CDNs required.
- `CNAME` — Custom domain configuration for GitHub Pages (`rockindgunworks.com`).
- `robots.txt` & `sitemap.xml` — Search engine crawling metadata.
- `images/` — Active images referenced by `index.html`:
  - `dwayne-bench-hero.jpg` (framed hero photo, 600×424)
  - `dwayne-bench.jpg` (workbench photo, 768×1024)
  - `dwayne-door-portrait-graphite.jpg` (shop sign portrait, 410×337)
  - `og-share-graphite.jpg` (social share preview, 1200×630)

## Notes & Next Steps

- **Higher-resolution photos:** The hero and contact photos are currently framed at their native dimensions so they stay crisp. Swapping higher-res originals later would allow even larger crops.
- **Online quote form:** The `#contact` section uses direct Call, Text, and Directions links so visitors don't lose messages before a shop inbox is connected. To re-enable a form later, connect it to a static form endpoint (e.g., Formspree, Web3Forms, or Basin).
