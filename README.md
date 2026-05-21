# Uniang Plastic Industries — Redesign

**Aesthetic direction:** Industrial Atelier — a refined, editorial take on a 46‑year‑old flexible‑packaging manufacturer.

## Design decisions

**Colour.** The brief asked for green + bronze. I took a senior‑designer angle on it:

- **Deep forest green** (`#1F3A2E` → `#2D5540`) as the primary, not a generic eco‑green. This reads as heritage and confidence rather than "sustainability cliché".
- **Bronze / copper** (`#8B5A2B` → `#B87333` → `#D89055`) as the accent — and with intent. Uniang literally manufactures **metalised bags and sheets**. Using copper as the brand accent echoes your own product on every page of the site. It's aesthetic *and* meaningful.
- **Warm ivory** (`#F6F1E8`) as the paper surface — differentiates from every cold‑blue‑white competitor in the plastics space.

**Typography.**

- **Fraunces** for display — a variable serif with real character. Gives the brand editorial warmth no Inter deck ever will.
- **IBM Plex Sans** for body — industrial, humanist, open.
- **IBM Plex Mono** for technical labels, eyebrows, and spec values. Reinforces the "engineering spec sheet" language.

**Both themes.** Full dark‑mode support with a proper toggle (top nav), localStorage persistence, and `prefers‑color‑scheme` detection.

## File structure

```
uniang_redesign/
├── index.html                         — Homepage
├── about-us.html                      — Company, leadership, group structure
├── vision-mission.html                — Vision, mission, five values
├── products.html                      — Product catalogue (all 10)
├── sustainability.html                — Sustainability
├── careers.html                       — Careers
├── contact.html                       — Contact form + 5 locations
├── style.css                          — Complete design system (~2,800 lines)
├── logo.png
└── products/
    ├── bopp-film-bags.html            — Hand‑designed showcase page
    ├── cpp-film.html
    ├── pet-nylon-multilayer.html
    ├── agricultural-film.html
    ├── consumer-bags.html
    ├── industrial-bags.html
    ├── stand-up-pouches.html
    ├── three-side-seal-pouches.html
    ├── metalised-bags-sheets.html
    └── flexible-laminates-rolls.html
```

## How to preview

Just unzip and open `index.html` in any modern browser. No build step, no server needed — plain HTML + CSS.

For production deployment, upload as‑is to any static host (Netlify, Vercel, Cloudflare Pages, nginx, Apache, S3, etc.). All links are relative.

## Product image note

Product images currently point to Unsplash placeholders (same as the original). For production, replace the `src=""` values in the `<img>` tags with real Uniang product photography for a finished look.

## Customisation anchors

All design tokens live at the top of `style.css` under `:root` (light theme) and `[data-theme="dark"]` (dark theme). Changing the colour palette across the whole site is a single‑file edit.

Key tokens worth knowing:

```css
--forest:  #1F3A2E;   /* primary dark */
--moss:    #2D5540;   /* primary mid  */
--sage:    #4A7A5F;   /* primary bright */
--bronze:  #8B5A2B;   /* metallic primary */
--copper:  #B87333;   /* metallic bright */
--paper:   #F6F1E8;   /* warm ivory bg */
--ink:     #1A2218;   /* warm near-black text */
```
