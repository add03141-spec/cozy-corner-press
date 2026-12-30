# Cozy Corner Press — Website

Single-file static site for **Cozy Corner Press**, an independent cozy-lifestyle
publishing brand (gentle morning routine books + coffee/cat/book-lover gifts).
Built to sit alongside the existing sister sites and cross-link with them.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site: hero, books, merch designs, free lead magnet, sister-site links, affiliate disclosure, privacy & refund sections, SEO meta / Open Graph / JSON-LD |
| `sitemap.xml` | Sitemap for search engines |
| `robots.txt` | Crawler rules + sitemap pointer |

No build step, no dependencies, no JavaScript framework. Open `index.html`
in a browser to preview locally.

## Deploy to GitHub Pages (suggested repo name: `cozy-corner-press`)

1. On GitHub (account `add03141-spec`), create a new **public** repository
   named `cozy-corner-press`. Do not initialize it with a README if you plan
   to push these files as the first commit.
2. Push the contents of this `website/` folder to the repo root
   (`index.html`, `sitemap.xml`, `robots.txt`, and this README).
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Branch: `main`, folder: `/ (root)`. Save.
6. Wait 1–3 minutes. The site will be live at:
   `https://add03141-spec.github.io/cozy-corner-press/`
7. (Optional, later) Add a custom domain under Settings → Pages and update
   the canonical URL, Open Graph URL, `sitemap.xml`, and `robots.txt` to match.

## Before going live — replace the placeholders

Search `index.html` for `TODO` and `#` links. Nothing on the page claims a
product is already for sale; every buy button is a placeholder until the real
listing exists:

- [ ] Book "View on Amazon" button → real KDP product URL
- [ ] Four merch "Shop the design" buttons → real Merch on Demand URLs
- [ ] "Send me the free kit" button → real email signup form URL
      (MailerLite / ConvertKit / a free Gumroad product all work)
- [ ] Contact email `hello@example.com` → a real inbox
- [ ] Confirm sister-site URLs still resolve after any repo renames

## Design notes

- Palette: cream, coffee brown, sage, blush — warm and calm, matching the
  cozy morning brand and sitting comfortably next to Kettle & Skillet and
  Page & Ink without copying them.
- Typography: Playfair Display (with Georgia fallback) for headings,
  Georgia for body text. No webfont is loaded by default, so the page is
  fast and works offline; add a Google Fonts link if you want the exact
  Playfair look everywhere.
- The book cover in the hero is pure CSS — swap it for the real cover image
  once the KDP cover is final.
