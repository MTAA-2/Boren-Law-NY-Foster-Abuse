# Boren Law — N.Y. Foster Care Justice landing page

Static HTML/CSS landing page (no PHP), built Dec 9, 2026 on the current framework
(index-12 / style-14) and modeled on https://www.nyfostercarejustice.com/ as
rendered live that day. New York City foster home care abuse claims for
**Boren Law, P.C. / Taylor Boren, Esq.**

## Contents

- `index.html` — the page (stylesheet `css/style.css?v=1`)
- `css/style.css` — framework CSS recolored to the sample palette, form-card flex
  fix applied, Boren slots in a marked block at the end
- `images/` — the supplied images (see below)

## Framework carried over

- MTAA CIPA block first in head; Meta Pixel `1238664640565416` + ViewContent
- MTAA form embed `nf_3270a8a1b0e4425cb70e9f97f2fa5a3c` (formId 18) as the form
  placeholder, in the overflow form card with the flex fix (iframe has no CSS
  height; 520px floor)
- Section order adapted to the sample: hero → facilities → deadline/compensation
  → survivor → courthouse CTA band → responsible parties → vulnerability →
  why-choose + closing CTA → footer

## Palette (sampled from the rendered sample, Dec 9, 2026)

Dark skyline hero with slate overlay `#27323C`; near-black header `#1C1C1C`/`#090808`
with gold rule; metallic gold `#C6A16C` / `#9A7C4E` / `#7C633A` (phone pills use the
sample gradient, framework buttons solid `#9A7C4E`); pale gold accent `#FFDD90`;
steel blue `#6A8FAC`; pale blue-grey facilities band `#FCFDFD`→`#ECEFF3`→`#D8DEE7`;
beige why band `#B5A89C`→`#A49485` with black card; footer deep navy `#0C1F3D`;
red `#B02A1E` for "100% Confidential" / "PLEASE NOTE" (sample red, approximated).
Serif headlines (Georgia), Inter body.

## Branding and content (from the sample)

- Boren Law logo (supplied) in header and footer; header right line "Foster Care
  Abuse Survivors / You May Be Entitled to Compensation" as on the sample
- Phone **(855) 600-8456** in gold pills in the hero, mid-page CTA band, and
  closing CTA, plus the footer — the sample displays it there and not in the
  header, so the header carries no phone
- Sponsor block and disclaimer verbatim from the sample footer:
  Boren Law, P.C. / Taylor Boren, Esq., 700 S. Flower St., Ste. 1000,
  Los Angeles, CA 90017
- Disclaimer / Privacy Policy links point to the sample's own URLs
  (fostercarejustice.com/disclaimer/ and /privacy-policy/). Those pages name no
  firm — they refer generically to "the Firm" — so there is no sponsor conflict.
- 28-facility list verbatim, with the ACS please-note and the
  "listing does not mean wrongdoing has been established" line
- **No deadline date and no statute named** — the sample gives none ("recent
  legislative changes", "time limits may apply"), so the page invents none
- Compensation language as the sample states it ("in some instances, survivors
  have recovered hundreds of thousands, or even MILLIONS of dollars")
- **No FAQ section** — the sample has none

## Images (supplied, in `images/`)

- `boren-law-logo.webp` — header + footer logo (as supplied)
- `skyline.jpg` — hero parallax background (web-sized copy of skyline1.jpg)
- `halls-of-justice.jpg` — mid-page CTA parallax band (web-sized copy)
- `ny-map.webp` — five-boroughs map in the facilities section (converted from PNG)
- `concerned-woman.jpg` / `concerned-man.jpg` — survivor section portraits (as supplied)

## Flags / differences from the sample

- The sample header's circular CONFIDENTIAL graphic badge is rendered as a gold
  "Confidential" pill (no badge image supplied; hidden on mobile)
- The sample hero inset graphic (woman and girl at sunset, "Foster Care Justice."
  with three icons) is omitted — no image supplied; trust badges carry the line
- The sample why-choose scales/gavel photo is omitted — no image supplied; the
  black checklist card sits on the beige band as on the sample
- Hero intro paragraph is hidden on mobile (framework behavior), keeping the
  phone pill, badges, and form near the top
- A copyright line is included in the footer base (the sample renders none)

## Form placeholder

The MTAA embed is a placeholder. The sample form is single-page with these fields,
ready to build as a multi-step config on request: who the survivor is
(Self / My Child / Other Loved One); when the abuse occurred (decade, 1960s–2026);
name of the abuser(s) if known (optional); borough (Manhattan / Queens / Brooklyn /
the Bronx / Staten Island / outside NYC); what happened (optional); name; email;
phone; consent naming Boren Law, P.C. Do not swap the embed out until a lead
endpoint is wired, or leads will be lost.
