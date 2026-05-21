# Uniang Redesign — Enhancement Report (v3.4)

**Source design:** `uniang_redesign.zip` (Industrial Atelier — forest green + bronze)
**This revision:** Social icons (Facebook, Instagram)
**Date:** 4 May 2026

---

## v3.4 changes (this revision)

Added Facebook and Instagram links, integrated into both the global footer
and the contact-page HQ card.

### Where they appear

**1. Footer (every page, all 17 HTML files).** A new `.footer-social` block
sits in the brand column directly below the certification pills. Two
bronze pill icons with a small "FOLLOW US" eyebrow label that uses the
same mono-caps treatment as the column headers ("PRODUCTS", "COMPANY",
"CONTACT") — keeps the visual rhythm consistent with the rest of the
footer.

**2. Contact page HQ card.** A new `<dt>Social</dt>` row in the
existing `<dl>` definition list, between the Careers email and the
registration footnote. Uses the same icon component but with the
light-card variant of `.social-link` (bronze on cream rather than
copper-glow on forest).

### Links

- **Facebook:** `https://www.facebook.com/p/Uniang-Plastic-Industries-Sdn-Bhd-100069367759065/`
- **Instagram:** `https://www.instagram.com/uniangplastic/`

Both open with `target="_blank"` and `rel="noopener noreferrer"` for
security.

### Icon implementation

SVG paths inlined directly in the HTML — no external font, no extra
HTTP request, perfectly crisp at any size. The brand-mark glyphs are
from simple-icons (MIT licensed, viewBox 0 0 24 24). Icon color is
driven by `currentColor` so it picks up the link's `color` token,
which means a single CSS variable swap themes both icons.

### Component pattern

```html
<a class="social-link" href="..." target="_blank" rel="noopener noreferrer"
   aria-label="Uniang on Facebook">
  <svg viewBox="0 0 24 24" aria-hidden="true">…path…</svg>
</a>
```

Two CSS variants:
- `.social-links` (default) — adapts to the surrounding theme. Used on
  the contact card (cream surface, bronze icon).
- `.social-links--on-dark` — locked to forest/copper-glow palette.
  Used in the footer (always dark, regardless of theme).

### Accessibility

- `aria-label` on every link names the destination by service
  ("Uniang on Facebook" / "Uniang on Instagram") — screen readers
  read the label, not the icon
- `aria-hidden="true"` on the SVG so it's not announced separately
- `target="_blank" rel="noopener noreferrer"` for safe new-tab open
- Visible focus ring (`outline: 2px solid var(--metallic)`)
  with 2px offset on `:focus-visible` for keyboard users
- Hover and focus produce a `translateY(-1px)` micro-lift so the
  interactive state is visible to all users, not just sighted ones

### Contrast

| Context | Foreground | Background | Ratio |
|---|---|---|---|
| Contact card icon | Bronze `#8B5A2B` | Bone `#FBF8F2` | **5.51:1** |
| Footer icon (light + dark theme) | Copper-glow `#D89055` | Dark forest `#1F3A2E` | **4.72:1** |
| Hover state (footer) | Bone `#FBF8F2` | Dark forest `#1F3A2E` | **11.63:1** |

WCAG 2.1 only requires 3:1 for non-text icon content (criterion
1.4.11). All states clear the stricter 4.5:1 normal-text bar anyway,
with hover hitting AAA.

---

## What was kept from v3.3

All of the previous v3.x improvements remain in place: the cast-film
hero, the five client-supplied product images (BOPP, CPP, PET Nylon,
Stand-Up, 3-Side Seal, Metalised, Laminate Roll, plus the Datuk Alan
portrait), the WCAG token fixes (`--on-dark`, callout backgrounds,
metallic+slate remap), and the layout fixes.

---

## WCAG audit unchanged

```
LIGHT THEME — 15 pairs tested, 0 fail
DARK THEME  — 13 pairs tested, 0 fail
FINAL: 0 contrast issues across both themes.
```

No CSS color tokens were modified in v3.4 — the new `.social-link`
rules use existing tokens (`--metallic`, `--copper-glow`, `--on-dark`).

---

## v3.3 changes (this revision)

The client supplied six new high-quality images for product cards. After
reviewing each one, five were integrated into specific product slots; the
sixth (a Windows screenshot/collage labeled "master hero") was set aside in
favor of keeping the existing v3.2 cast-film hero, which is stronger as
editorial industrial photography.

### Image-to-product assignments

| Slot | Image | Notes |
|---|---|---|
| **Agricultural Film** | `agricultural-extrusion.jpg` (640×640) | Atmospheric extrusion-line shot with chrome rollers producing white agricultural film. Replaces the v3 `stretch-hood.png` which was actually pallet-wrap, not agricultural. |
| **Stand-Up Pouches** | `standup-pouches.jpg` (1024×1024) | Sabah Tea (textbook stand-up zipper pouch with mountain print) + Fatt Choi 2-in-1 coffee + Kopi'O Yit Foh on editorial backdrop. Sharper than v3 `cat-flexible-pouches.png`. |
| **3-Side Seal Pouches** | `three-side-pouches.jpg` (1600×900) | Four blank stand-up zipper pouches on minimalist studio gradient. Premium editorial minimalism — exactly the right tone for the "premium pouches" positioning. |
| **Flexible Laminates in Roll** | `laminate-film-roll.jpg` (1600×900) | Single cinematic close-up of clear/translucent flexible laminate film roll. High-end product photography. |
| **Metalised Bags & Sheets** | `metalised-tkc.jpg` (1024×1024) | Three TKC bags — purple Beras Wangi Sabah, green Beras Siam Super, orange Kelisa Emas. Vibrant metalized PET packaging that visually communicates "high barrier with full-color print." |

### Images that were NOT used for the hero

`master-hero.png` (1365×768) was supplied as the intended new homepage hero.
On inspection, the file is a Windows desktop screenshot containing a manual
collage:
- Rotogravure print rollers in the upper-left and upper-right
- Rice bag products (SunRice Double Dragon, Golden Peonies, Fatt Choi)
  pasted in the center with hard-edge cut-out artifacts
- Clear film rolls in the lower-right (sourced from the existing v3.2 CPP photo)
- Coffee beans, rice grains, sachet bags scattered as decorative filler
- A Windows taskbar at the bottom (Start, Search, Edge, Chrome, File Explorer
  icons; system tray "10:46 / 04/01/2026"; "ENG INTL" indicator)

As a senior design call: shipping this as a hero would be a regression.
The current v3.2 cast-film hero (`hero-castfilm.jpg` — the chrome roller
pulling clear cast polypropylene film) is genuinely cinematic, atmospheric,
and shows Uniang's *actual* flexible packaging production process.
The collage is best read as a mood-board / direction-setting reference
that informed which products and processes mattered to the client — not as
a finished editorial asset.

The client was offered the choice (Option A: ship as-is with taskbar cropped;
Option B: rebuild the composition cleanly; Option C: keep current hero)
and chose Option C.

### Image processing

| File | Source size | Final size | Treatment |
|---|---|---|---|
| `agricultural-extrusion.jpg` | 640×640 | 640×640 | as-is (smallest acceptable for retina @ 4:3 product card) |
| `standup-pouches.jpg` | 1024×1024 | 1024×1024 | as-is, JPEG q=88 |
| `three-side-pouches.jpg` | 2816×1584 | **1600×900** | downsized for web; q=88 (~75 KB final) |
| `laminate-film-roll.jpg` | 2816×1584 | **1600×900** | downsized for web; q=88 (~100 KB final) |
| `metalised-tkc.jpg` | 1024×1024 | 1024×1024 | as-is, JPEG q=88 |

Total size of new assets: ~670 KB combined.

### Sweep across pages

19 `<img>` tag swaps applied across 17 HTML files via `swap_v33.py`. The
swap is alt-text-keyed (case-insensitive, & vs &amp; both handled), so each
product slot gets its new image consistently across:

- `index.html` (homepage product grid — 6 cards)
- `products.html` (full product directory — 10 cards)
- 10 individual product detail pages, each with one hero image and four
  "related products" cards in a carousel

The Consumer Bags and Industrial Bags slots — for which the client has not
yet supplied images — retain the v2 Unsplash CDN URLs with their local v3
photo onerror fallbacks. (9 Unsplash references remain across the site,
all on those two product types.)

---

## What was kept from v3.2

- Hero (`hero-castfilm.jpg`) — cast-film calendering line
- BOPP card (`bopp-rice-bags.jpg`) — SunPine rice bag composite
- CPP card (`cpp-rolls.jpg`) — clear cast film rolls
- PET Nylon card (`pet-shrink-bottles.jpg`) — sea of shrink-wrapped bottles
- MD portrait (`datuk-alan-portrait.jpg`) with the black-bg-respecting
  `.md-portrait-frame.has-photo` styling
- All v3.x WCAG, layout, and typography fixes

---

## WCAG 2.1 AA contrast — final audit unchanged

```
LIGHT THEME — 15 pairs tested, 0 fail
DARK THEME  — 13 pairs tested, 0 fail
FINAL: 0 contrast issues across both themes.
```

No CSS color tokens were modified in v3.3 — only image references — so
the audit is unchanged.

---

## v3.2 changes (this revision)

The client supplied five new high-quality images. All were integrated, with
careful editing where needed to fit the design system.

### 1. Homepage hero — cast-film calendering line

**Source:** `uniang_machine.png` (1920×1081, RGB) — a real cast-film calendering
line, with chrome rollers, brushes, and clear cast polypropylene film flowing
across the rollers. A "CAST POLYPROPYLENE" cardboard box visible at right.

**Processing.** Cropped vertically from 1081 to 797 to remove the white
padding above the photographic content. Saved as `assets/hero-castfilm.jpg`
at 88% JPEG quality (1920×797, ~150 KB).

**New `.is-photo-hero` modifier.** The previous `.is-transparent-hero` (built
for the Meccanoplastica PNG with transparency) doesn't fit edge-to-edge
photography. New modifier:
- 5:4 aspect ratio (`object-fit: cover` crops the wide source to the visible center)
- `filter: saturate(0.92) contrast(1.04)` — gentle photographic grading to
  align the cool industrial blues with the warm cream-and-bronze palette
- Three-layer `::after` scrim: vignette + bottom-darkening + bronze warm wash
  — these guarantee callout legibility on any photo content underneath
- Bronze registration frame and corner crosshairs retained
- Callouts (`STRUCTURE / PET / AL / PE`, `BARRIER / O₂ < 1 cc/m²/day`,
  `PROCESS / Rotogravure · 10-colour`) repositioned over the chrome roller
  for max contrast

This is a more authentic hero than the v3.1 Meccanoplastica image — it shows
Uniang's actual flexible packaging production process, not a generic catalog
machine shot. The composition is genuinely cinematic.

### 2. BOPP product card — premium rice packaging brand photography

**Source:** `bopp.png` (1536×1024, RGB) — three SunPine rice bag products
(Cap Naga Emas, Golden Peonies, Cap Roda) photographed in a warm-lit setting
with rice grains and bamboo. Studio-quality brand shot.

**No editing required.** Saved directly as `assets/bopp-rice-bags.jpg`. Used
on every BOPP card across the site (homepage, products grid, product detail
pages, related-products carousels) — 12 placements via the swap script.

This replaces the v3 Unsplash CDN URL + v3-composite fallback with actual
brand-quality product photography.

### 3. CPP product card — clear cast film rolls

**Source:** `cpp2.png` (1402×1122, RGB) — a marketing infographic with three
clear cast film rolls in the right two-thirds and a feature pill rail on the
left.

**Editorial decision.** The infographic chrome (header text, blue feature
pills with diamond/shield icons, bottom benefit bar) would create
"infographic inside an infographic" with the Uniang design system, fighting
the visual hierarchy. Cropped to just the photographic content of the rolls:
extracted x=530..1402, y=280..950, yielding a clean 872×670 product shot of
three clear cast film rolls catching the light.

Saved as `assets/cpp-rolls.jpg`. Used on every CPP placement across the site.

### 4. PET Nylon Multilayer card — shrink-wrapped bottle production

**Source:** `PET_Nylon.jpg` (1024×683, RGB) — densely-packed shrink-wrapped
water bottles. Identical to the existing v3 `assets/shrink-bottles.png`
asset, but the client renamed/repurposed it explicitly for the PET Nylon
slot. Honored as `assets/pet-shrink-bottles.jpg`.

This is a stronger fit for PET Nylon Multilayer than the original v3
`cat-rice-bags.png` — PET barrier film's signature use case is
shrink-wrapped beverage palletizing, and a sea of bottles communicates the
high-volume, high-barrier reality of the product.

### 5. About-us — new MD portrait

**Source:** `DatukAlan.png` (1024×1536, RGB) — a sharper, higher-resolution
professional studio portrait of Datuk Alan on a black background.

**Treatment.** Saved as `assets/datuk-alan-portrait.jpg`. The v3
`.md-portrait-frame.has-photo` CSS used a forest-green gradient backdrop
designed for the previous transparent-cut portrait — that would clash with
the new photo's intentional black studio background. Updated the frame to:
- Near-black gradient backdrop (`#14181A → #050708`) so the photo's edges
  blend seamlessly into the frame surface
- Subtle bronze rim-light glow from the upper-right corner (radial gradient
  at 18% opacity) — gives the editorial leadership-portrait feel without
  fighting the subject
- `object-position: center 18%` to keep the face in the optical center of
  the 3:4 frame (source is 2:3)
- Bronze hairline frame strengthened to 55% opacity for crisp definition
  against the dark surface

This is the editorial standard for senior leadership pages on enterprise
sites (Bloomberg, McKinsey, etc.) — the black studio portrait is honored
as intended rather than cut out and floated.

---

## What was kept from v3 / v3.1

- WCAG `--on-dark` token + the nine fixed bone-token-flip rules
- Stock Unsplash + onerror fallback strategy for the *other* product cards
  (Agricultural, Consumer, Industrial, Stand-Up, 3-Side Seal, Metalised, Laminates Roll)
- Logo coin-frame removal + `logo-transparent.png` swap
- WCAG token swap (`--metallic` → bronze, `--text-soft` → slate) for light theme
- Factory band, sustainability/careers figures
- `.md-feature:has(.md-portrait)` layout fix
- Hero callout dark-forest fixed background

---

## WCAG 2.1 AA contrast — final audit unchanged

```
LIGHT THEME — 15 pairs tested, 0 fail
DARK THEME  — 13 pairs tested, 0 fail
FINAL: 0 contrast issues across both themes.
```

No CSS color tokens were modified in v3.2 — only image references and the
MD portrait frame surface color (which has no text overlay, so it doesn't
participate in the WCAG audit).

---

## File map

```
uniang_v3/
├── index.html            ← hero updated to .is-photo-hero + cast-film image
├── about-us.html         ← MD portrait src updated
├── products.html         ← BOPP/CPP/PET cards updated (3 swaps)
├── products/             ← all 10 product detail pages updated where they reference these (BOPP, CPP, or PET)
├── style.css             ← new .is-photo-hero modifier; updated .md-portrait-frame.has-photo
└── assets/
    ├── hero-castfilm.jpg          ← NEW (1920×797, 150 KB)
    ├── bopp-rice-bags.jpg         ← NEW (1536×1024, ~280 KB)
    ├── cpp-rolls.jpg              ← NEW (872×670, ~120 KB, cropped from infographic)
    ├── pet-shrink-bottles.jpg     ← NEW (1024×683, ~80 KB)
    ├── datuk-alan-portrait.jpg    ← NEW (1024×1536, ~140 KB)
    └── (all v3 assets retained for fallback / on other pages)
```

---

## v3 changes (this revision)

Two new issues addressed, plus a related token cleanup.

### 1. Dark-mode WCAG bug — bone token flip

The OUR VISION / OUR MISSION cards (and several other always-on-dark contexts)
were rendering body text at **1.06:1 contrast** in dark mode — effectively
invisible. The user reported this with a screenshot showing fragments like
"To be the leading [bright italic] and Preferred Business Partner in ASEAN"
where everything except the italics had disappeared.

**Root cause.** The redesign defines `--bone` two different ways:

```css
:root                  { --bone: #FBF8F2; }  /* near-white — for text on dark bands */
[data-theme="dark"]    { --bone: #1B2820; }  /* dark surface — for panel backgrounds */
```

Nine CSS rules used `var(--bone)` to mean "near-white text on always-dark band":
hero-callout text, hero-callout values, vision-band h2, vision-card h3,
btn-outline-on-dark, product-card-num, .industry hover, .industry hover h4,
footer-brand-name. In light mode they got #FBF8F2 (correct). In dark mode
they got #1B2820 — dark on dark. Invisible.

**Fix.** Added a new fixed token that does *not* flip:

```css
:root, [data-theme="dark"] {
  --on-dark: #FBF8F2;  /* stays near-white in both themes */
}
```

Pointed all nine rules at `--on-dark` instead of `--bone`. `--bone` keeps its
existing dual meaning for legitimate panel-surface uses (which are correct).

### 2. Hero-callout background — same flip-bug, different token

In dark mode the callouts were also unreadable (1.44:1) because their bg was
`color-mix(in srgb, var(--forest) 92%, transparent)` and `--forest` flips
from `#1F3A2E` (dark) in light theme to `#D5E4CF` (pale sage) in dark theme.
Pale-sage callouts behind copper-glow text gave 1.12:1.

**Fix.** Hard-coded the callout background to `rgba(31, 58, 46, 0.92)` so
it stays dark forest in both themes. The callout text and eyebrow now hit
**11.63:1** and **7.23:1** in dark mode respectively (both AAA).

### 3. Homepage hero — Meccanoplastica HE800D blow molding machine

Per the user's request, replaced the homepage hero with the supplied machine
image. Three-stage process:

**Background removal.** The source image (1043×804 RGB) had a white studio
background. Used a flood-fill-from-edges + smoothed-alpha-ramp approach:
1. Build "is-whitish" mask (any pixel with `min(R,G,B) ≥ 240`).
2. Flood-fill from the image border to find white regions *connected to the edge*.
3. Apply a smooth 235→250 alpha ramp only inside that bg mask.
4. Feather the alpha edge with a 0.6px Gaussian blur to remove jaggies.
5. Trim to bbox + 16px margin.

This preserves the machine's interior white cabinet panels (which don't connect
to the image edge) while making the studio backdrop transparent. Output:
`assets/machinery.png`, 981×783 RGBA.

**Studio backdrop card (v3.1 refinement).** First pass put the transparent PNG
directly on the page background — but the user (correctly) flagged that it
looked weightless: the machine was floating with too much empty space, and
the transparent windows showed the page bg through, reading as "holes" rather
than depth. Refined the treatment to a **studio backdrop card**:

- Two-stop gradient: a warm radial highlight from the upper-right (key light)
  layered over a subtle vertical "floor" gradient that deepens toward the
  bottom. Light theme uses cream family (`#ECE4D0 → #D2C7AE`); dark theme uses
  deep forest with a bronze-tinted highlight (`#1A2820 → #0E1813`).
- Bronze registration frame (12px inset, restored)
- Four corner crosshair markers (engineering-drawing motif, restored)
- Soft contact-shadow ellipse underneath the machine — plants it on the floor
- `filter: drop-shadow` on the image itself (silhouette-following shadow)
- 5-6% inset padding so the machine breathes inside the frame

The transparent cabinet windows now show the studio backdrop tone — reading
as "interior depth of the cabinet" instead of "hole in the page." The card
sits in the same color family as the page so it doesn't look like a separate
panel; just enough differentiation to ground the subject.

**`.is-transparent-hero` modifier.** The class name is retained for the HTML
hook even though the implementation is no longer fully transparent — it just
means "hero containing an alpha-channel PNG that needs studio treatment."

---

## What was kept from v2

- All the v2 Unsplash-CDN product card images (with onerror fallback to local v3 photos)
- Logo coin-frame removal + transparent-PNG swap
- WCAG token swap (`--metallic` → bronze, `--text-soft` → slate) for light theme
- Real Datuk Alan portrait, factory band, sustainability/careers figures
- `.md-feature:has(.md-portrait)` layout fix

---

## WCAG 2.1 AA contrast — final audit

```
LIGHT THEME — 15 pairs tested, 0 fail. Lowest 5.19 (bronze on paper, AA).
DARK THEME  — 13 pairs tested, 0 fail. Lowest 7.04 (bronze on dark paper, AAA).
FINAL: 0 contrast issues across both themes.
```

The previously-broken on-dark text now hits **11.63:1 (AAA)** for near-white
text on fixed dark forest, and **17.35:1 (AAA)** for vision-card / footer
text against dark mode paper.

Run `python3 wcag_v3.py` to reproduce.

---

## v2 changes (this revision)

After reviewing the previous packshot-based output, four issues were fixed:

### 1. Logo no longer rendered as a "coin badge"

The redesign's CSS wrapped `.nav-logo-img` with `border-radius: 50%`, a layered
box-shadow, padding and a bone background — turning the brand shield into a
small circular coin. Removed all of that. The logo now displays as the actual
brand mark — a shield/badge — with no extra framing.

```css
.nav-logo-img {
  width: 44px; height: 44px;
  object-fit: contain;
  /* Logo displays as-is, no badge framing */
}
```

All 17 logo references across the site were also switched from `logo.png`
(which has an opaque dark background) to `logo-transparent.png`, so the
shield sits cleanly on any nav background.

### 2. Hero callouts no longer cut off

The three hero callouts (`STRUCTURE / PET / AL / PE`, `BARRIER / O₂ < 1 cc/m²/day`,
`PROCESS / Rotogravure · 10-colour`) were positioned with negative offsets
(`left: -5%`, `right: -8%`) intended to bleed past the hero card edge — but
combined with the `.hero-visual { overflow: hidden }` rule, the overflow was
clipped, cutting the labels.

Fixed by moving each callout inside the visible card area:

```css
.hero-callout-1 { top: 6%;    left: 4%;  ... }
.hero-callout-2 { top: 42%;   right: 4%; ... }
.hero-callout-3 { bottom: 8%; left: 4%;  ... }
```

All three callouts are now fully inside the card and readable.

### 3. Hero image — switched from local packshot to stock plastic-industry photo

The homepage hero now points to an Unsplash plastic-industry stock photo
(`photo-1607346256330-dee7af15f7c5`) instead of the local `hero-composite.png`.
Same `object-fit: cover` treatment as the original redesign intended.

### 4. All product card images — switched to stock plastic-industry photos

All 10 product card images and every related-product mini-card now point to
Unsplash plastic-industry stock photos. The `.is-packshot` modifier was
stripped from every container (it was needed only for transparent-background
packshots; full-bleed stock photos use `object-fit: cover` directly).

### 5. Built-in resilience — onerror fallback to local v3 photos

Every Unsplash `<img>` tag has an `onerror` attribute that falls back to a
local v3 photo if the stock image fails to load (network blocked, image
removed, CDN outage). Pages stay functional offline.

```html
<img src="https://images.unsplash.com/photo-XXX?w=1600&q=85"
     alt="..."
     onerror="this.onerror=null;this.src='assets/cat-flexible-pouches.png'">
```

The local `assets/` folder is retained for this purpose.

---

## What was kept from v1

The non-imagery enhancements remain in place:

| Page | What stays | Why |
|---|---|---|
| about-us.html | Real Datuk Alan portrait + factory band | These are about the company itself — no stock equivalent |
| sustainability.html | Sustainable-packaging hero figure | Specific to Uniang's ESG positioning |
| careers.html | Gravure printing line photo | Specific to Uniang's facility |
| All pages | WCAG 2.1 AA token fix (`--metallic` → bronze, `--text-soft` → slate) | Required for compliance |
| about-us.html | `.md-feature:has(.md-portrait)` layout fix | Bug carried from redesign source |

---

## WCAG 2.1 AA contrast — still passing

Re-running `wcag_final.py` against the final CSS:

```
LIGHT THEME — 16 pairs tested, 0 fail
DARK THEME  — 11 pairs tested, 0 fail
FINAL: 0 contrast issue(s) across both themes
```

No regressions from the v2 changes. The token swap that fixed the original
five contrast failures (`--metallic` from `--copper` to `--bronze`,
`--text-soft` from `--mute` to `--slate`) is still in place.

Lowest light-theme ratio: 5.19 (.eyebrow bronze on paper) — AA pass.
Lowest dark-theme ratio: 7.04 (bronze text on dark paper) — AAA.

---

## Image inventory

### Stock images (Unsplash CDN — load over network)

11 unique Unsplash photo IDs covering all 10 product types + the homepage hero.
Free for commercial use, no attribution required, no API key needed.

| Slot | Unsplash ID | Subject |
|---|---|---|
| Homepage hero | `photo-1607346256330-...` | Flexible packaging materials |
| BOPP | `photo-1572584642822-...` | BOPP plastic film |
| CPP | `photo-1615485290382-...` | CPP cast film |
| PET Nylon | `photo-1607346256330-...` | Multilayer barrier film |
| Agricultural | `photo-1625246333195-...` | Agricultural film |
| Consumer Bags | `photo-1542838132-92c...` | Carrier bags |
| Industrial Bags | `photo-1504328345606-...` | Heavy-duty bags |
| Stand-Up | `photo-1612198188060-...` | Stand-up pouches |
| 3-Side Seal | `photo-1586611292717-...` | Sachet pouches |
| Metalised | `photo-1583244532610-...` | Metalised bags |
| Laminates Roll | `photo-1586611292717-...` | Roll-form film |

### Local fallback images (always shipped in `assets/`)

17 high-resolution photos kept locally — used for:
- The about-us, sustainability, careers company-specific figures (always)
- All product/hero slots if their Unsplash URL fails (resilience)

| File | Resolution |
|---|---|
| `hero-composite.png` | 1400×1000 |
| `cat-flexible-pouches.png` | 1200×900 |
| `cat-rice-bags.png` | 1200×900 |
| `cat-roll-form.png` | 1200×900 |
| `cat-tissue.png` | 1200×900 |
| `cat-surface-printing.png` | 1200×900 |
| `roll-wheat-flour.png` | 791×1100 |
| `rice-bag-tkc.png` | 826×1100 |
| `rice-roll-cap-anggur.png` | 738×1100 |
| `shopping-supersave.png` | 1100×773 |
| `tissue-breesy.png` | 399×1100 |
| `stretch-hood.png` | 1536×1024 |
| `shrink-bottles.png` | 1024×683 |
| `sustainable-packaging.png` | 1536×1024 |
| `uniang-factory.jpg` | **3840×2271 (4K)** |
| `gravure-line.jpeg` | 1280×960 |
| `datuk-alan-transparent.png` | 640×953 |

---

## How to preview

Unzip and open `index.html` in any modern browser **with internet access**
to see the stock plastic-industry photos. Without internet, the local v3
photos load as fallback and the page remains fully functional.

Drop the folder onto any static host (Netlify, Vercel, S3, nginx, Apache)
for production. All paths are relative.


---
