# Accord Watertech & Infrastructure — Site Notes

Eleventy (11ty) static site. Content source of truth: the client-supplied
content brief ("Accord Watertech & Infrastructure — Website Content Brief").

## Status

The site is a single-scroll page: Home, About, Products, Projects, Careers,
and Contact are all sections on `index.md`, navigated via in-page anchor
links (`#about`, `#products`, etc.) rather than separate routes. Content per
section is built out per the brief. **Visual design is a placeholder scaffold** —
neutral, unbranded styling in `styles.css` — pending the client's Direction
A/B reference file (Newsreader + Hanken Grotesk, deep marine navy + water-teal
palette, premium corporate style referenced against Xylem/Veolia/Jacobs).
Do not treat current colors/fonts as final; replace the tokens below once
that reference is provided.

## Design tokens (placeholder — TBD pending Direction A/B file)

```css
--color-bg: #ffffff;
--color-surface: #f5f6f7;
--color-text: #1c1f22;
--color-text-muted: #55606a;
--color-border: #dfe3e6;
--color-accent: #2b4d5e;      /* stand-in for "water-teal" — replace with brand value */
--color-accent-dark: #17242b; /* stand-in for "marine navy" — replace with brand value */

--font-heading: system-ui, sans-serif; /* replace with Newsreader */
--font-body: system-ui, sans-serif;    /* replace with Hanken Grotesk */

--step-sm: 0.9rem;
--step-base: 1rem;
--step-lg: 1.25rem;
--step-xl: 1.75rem;
--step-2xl: 2.5rem;

--space-1: 0.5rem;
--space-2: 1rem;
--space-3: 1.5rem;
--space-4: 2.5rem;
--space-5: 4rem;

--content-max-width: 72rem;
```

## Content rules carried over from the brief

- Do not invent facts, certifications, testimonials, team photos, or figures
  not present in the content brief. Flag anything needing verification with
  an `<!-- VERIFY -->` HTML comment in the page source.
- Client explicitly asked to **omit all numeric figures** (order book value,
  per-project values, counts like "5 regions"/"3 business lines", phone
  numbers, street-address digits) rather than show them with VERIFY flags.
  Keep it that way unless the client says otherwise.
- No booking/scheduling functionality anywhere — this is a showcase/
  credibility site for tender evaluators and prospective employees, not a
  service-booking site. The contact form is a static enquiry form with no
  backend wired up yet (flagged with VERIFY).
- Client logos are not displayed (no confirmed permission); client names are
  listed as plain text.
- Reuse the values band ("Engineering-led · Full lifecycle accountability ·
  Compliance by default") consistently on Home, About, and Careers.
- The NB-IoT valve-metering pre-qualification claim gets a dedicated,
  prominent placement (Home callout + Products page), not a footnote.

## Structure

- `_includes/layout.njk` — shared header/nav/footer, with nav links pointing
  to in-page anchors (`#home`, `#about`, `#products`, `#projects`,
  `#careers`, `#contact`).
- `_data/metadata.json` — site title/description used as defaults.
- `styles.css` — single shared stylesheet (passthrough-copied by `.eleventy.js`),
  includes `scroll-behavior: smooth` for anchor navigation.
- `index.md` — the entire site. Former standalone pages (About, Products,
  Projects, Careers, Contact) are now stacked `<section>` blocks in this one
  file, each carrying the anchor `id` the nav/footer link to. Sub-anchors
  used by the footer's "Capabilities"/"Products" columns (`#structure`,
  `#super-sucker`, `#metering`, `#scada`) live on nested sections within
  those blocks. Do not reintroduce separate page files for these sections —
  add new content as sections within `index.md` instead.
