# Content guide

How to edit the website without breaking anything. Every change follows the same loop:
edit a file in `site/`, commit, push to `main`, and the site redeploys itself.

## Editing text

All page text lives directly in the four HTML files:

| Page     | File                 |
|----------|----------------------|
| Home     | `site/index.html`    |
| Services | `site/services.html` |
| About    | `site/about.html`    |
| Contact  | `site/contact.html`  |

Open the file, find the sentence you want to change, and edit the words between the
tags (e.g. between `<p>` and `</p>`). Don't delete the tags themselves. The pipeline
validates HTML on every push, so if something breaks, the deploy stops and tells you
where.

### Placeholders to personalize before launch

- **About page** — the founder bio paragraph is marked with
  `[Founder bio and photo go here ...]`. Replace it with the real story.
- **Home page testimonial** — swap in a real client quote (with permission).
- **Contact form** — needs a Formspree ID (see `docs/SETUP.md`, step 4).
- **Email address** — the site uses `hello@graceempowerconsulting.com` throughout.
  If your professional address is different, search-and-replace it in all four HTML
  files.

## Adding a founder photo

1. Save the photo as `site/assets/img/founder.jpg` (a square crop around 800×800px
   works well).
2. In `about.html`, add inside the "Our story" column:

```html
<img src="assets/img/founder.jpg" alt="Founder of GraceEmpower Consulting"
     style="border-radius: 10px; margin-bottom: 1rem;">
```

## Brand colors and fonts

Everything is defined once at the top of `site/assets/css/styles.css`:

```css
--evergreen: #16302b;  /* deep green — headers, footer */
--gold:      #b9902f;  /* accent — the "ascent" color  */
--paper:     #f7f4ec;  /* warm page background         */
```

Change a value there and it updates across the entire site. Fonts (Marcellus for
headlines, Figtree for body text) load from Google Fonts in each page's `<head>`.

## Adding a new page

1. Copy `about.html` to a new file, e.g. `site/testimonials.html`.
2. Replace the content between `<main>` and `</main>`.
3. Add a link to it in the `nav-links` list and the footer of every page.
4. Add the URL to `site/sitemap.xml`.
