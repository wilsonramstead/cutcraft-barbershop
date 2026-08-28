# Cutcraft Barbershop — demo site

Single-page demo built for **Cutcraft Barbershop**, a barbershop at 5968 Clark Center Ave,
Sarasota, FL 34238 (Sarasota County, in the low commercial row off Clark Center Ave).
Live at <https://wilsoninnovations.net/cutcraft-barbershop/>.

## Provenance

- **Wave:** 84, lead `index` 8 (`wave84_manifest.json` — matched on the `index` **field**, plus
  business name and slug).
- **Built:** 2026-08-28
- **Tier:** 1 — clean slate.
- **Source of facts:** Google Business Profile, captured in the wave manifest and **re-verified live
  against the Places API** (`places.googleapis.com/v1/places:searchText`) at build time. The pull
  matched the manifest on every field:
  `Cutcraft Barbershop | (407) 435-3038 | 5968 Clark Center Ave, Sarasota, FL 34238, USA |
  5.0 / 30 | businessStatus: OPERATIONAL | websiteUri: none`. Place ID
  `ChIJWdT0LQBBw4gRabQKbj5PEAk`. All five review strings and all seven hours rows came back
  identical to the manifest.
- **Website status:** none — confirmed **none at build time** by the live Places pull, not just by
  the manifest. Re-check on the call.
- **Owner:** Jesus, evidenced by customers in three of the five reviews ("*Jesus has been cutting my
  hair for ~4 years*"). Per standing rules there is **no owner-personality section** — Jesus appears
  **only inside verbatim customer quotes**, never as a claim the site makes in its own voice.
- No facts were invented: no founding year, no email, no prices, no service menu beyond what the
  shop's own photographs show, no staff count, no walk-in promise, no years-in-business.

## The phone number — present exactly as listed

**(407) 435-3038 is an Orlando-area cell**, not a 941 Sarasota line. It is presented **exactly as
Google lists it**, everywhere on the page, with no attempt to localize it or dress it up.
`tel:` and `sms:` both point at it — texting is appropriate because it is a cell. The 407 area code
is a transplant tell and a **rapport nugget for the call**, not site copy.

## The two proofs the build is organized around

**1. Wedding-day trust — the differentiator, and the design story.** Carla G. wrote: *"They really
delivered when they cut my husbands hair for our wedding."* There is exactly one haircut a person
cannot afford to get wrong, and it is booked weeks ahead for a specific Saturday. That proof gets
the single walnut band on the page — see Design below.

**2. Appointment-first, not walk-in.** Two independent reviews establish it: *"Don't forget to make
your appt with them!"* and *"Needed a last minute appointment."* The whole site therefore sells a
**booking**, not a queue — H1 "By appointment. By hand.", CTAs "Call" and "Text for a slot", and
**no walk-in promise anywhere**. This also cleanly separates it from the walk-in barber siblings.

Supporting angles, all evidenced: four-year loyalty (*"Customer for life!"*), friend-chain referrals
(*"all of them have been going to Jesus"*), and being greeted at the door.

## Design

**Palette — three flat materials, no metals, no gradients.** Off-white shop paper `#F6F2EA`,
matte black ink `#141110`, and solid walnut `#5A3520` (with `#3B2213` / `#7C4E31` / `#E0CFBE`).
Walnut is **wood, not metal** — the barber lane's brass, bronze, gold and gold-foil sisters are
untouched. **Every surface on the page is one flat fill**: there is not a single `linear-gradient`
or `radial-gradient` used as a color wash anywhere in the stylesheet (grep-verified — the only two
occurrences of those words are inside the design comment saying so).

**THE DESIGN STORY — the page is a plank.** It runs on pale shop paper the whole way down, and
**once**, at the middle, a solid walnut band cuts across it for the wedding-day quote. One material
change, one time, for the one appointment nobody wants to get wrong. The material *is* the argument.

**Signature motif — the slat rule.** Hard-edged vertical walnut bars, used as the section divider,
the card accent, the list bullet and the favicon. It is drawn with `repeating-linear-gradient` and
**hard stops**, so it renders as stripes and never as a blend. It is not a decoration picked off a
moodboard: it is lifted from the **real walnut slat wall in the shop's own photographs**, visible in
`img/shop.jpg` and `img/work-3.jpg`.

**Collision check vs the full barber lane (31 siblings swept from the whole `websites/` tree, not
just recent manifests):**

| Sibling | Its lane | How this build clears it |
|---|---|---|
| `brandis-barber-beauty` | lavender `#9D91BA` on cream, **with a walnut bit-part** `#8A6244` | **Nearest risk — checked directly.** Brandis is lavender-led (14 `--lav` references against 1 `--walnut`); walnut is a support tone there and sits far lighter. Cutcraft's `#5A3520` is a much deeper, redder walnut used as the **primary**, with zero lavender and no second hue at all. |
| `rams-barbershop` | cream `#F4EEE3` + **bronze** `#C08A46` on dark ink | Bronze is a metal; this build has none. Rams is dark-paneled, Cutcraft is paper-ground throughout. |
| `vandyke-barbershop` | near-black + **brass** `#C8A065` | Metal lane. Zero metals here. |
| `siesta-cuts` | paper `#FBF6EE` + **teal/coral** `#57C2B0` `#FF8B5E` | Same county, same paper family, completely different accent hues. |
| `dixie-clippers` | paper `#FDF6E7` + brick/powder-blue | Two-hue Americana; Cutcraft is single-material. |
| `bruces-barber-shop` | cream + red/navy | Barber-pole red and navy; no browns. |
| `tnts-beauty-barber` | espresso browns on near-black + red spark | Brown family, but **dark-ground** and carried by a red accent. Cutcraft is light-ground with no accent hue. |
| `stay-faded` (w83) gradient/electric-blue, `black-label` gold-foil, `legendary-c` / `master-fade` / `platinum` / `jr-champions` gold, `sc` royal blue, `matts` red, `gabys` teal, `el-bori` red, `lux` aubergine, `smile` yellow | various | No hue, ground or motif overlap. |

**Fonts:** Kranky (display) + Karla (body), as assigned.
**Kranky was live-verified** on `fonts.googleapis.com/css2` (HTTP 200) and grep-verified **absent
from the entire portfolio** — the only occurrence of the string "Kranky" anywhere in
`websites/`, `templates/` or any manifest is this wave's own manifest entry. Karla is an approved,
reused-by-design body face. Kranky is confirmed as the **computed** font family at every tested
width, not a fallback.

**Kranky tuning (documented, because it is a fragile face).** Kranky was rendered as a specimen at
six sizes on both grounds *before* the build. It is a **hairline outline** face — hand-drawn, wide,
and drawn with strokes barely a pixel thick. The rules that came out of that:

1. **Never below 1.55rem.** Under ~25px the hairlines go spidery and the inline detail closes up.
2. **Never for functional strings.** Karla owns nav, buttons, labels, hours, review copy, the
   aggregate numbers and **every phone number on the page**.
3. **Headings capped at four words.** Kranky is wide; long lines eat the measure before they say
   anything. Hence "By appointment. By hand.", "Skill you can see.", "Wedding-day trust.",
   "The work itself.", "Straight off the chair.", "Thirty, all five.", "Off Clark Center."
   (One heading was drafted at five words and cut back to comply.)
4. **All-caps only at display size (≥2.4rem), and only for the footer wordmark**, which echoes the
   shop's real dimensional `CUTCRAFT` sign. Caps at 1.5–2rem turn the hairlines into a picket
   fence, so the sticky-header brand is sentence case.
5. **On walnut, `-webkit-text-stroke:.4px`.** A one-pixel outline face loses too much of itself
   against a mid-dark ground. On paper it gets no stroke at all — the hairline *is* the charm.
6. **Gradient and foil fills tried and rejected.** An outline face has almost no fill area to carry
   one; it reads as dirt on the letterform. Solid ink only.
7. **A vw-keyed H1 above 900px.** Once the hero splits into two columns the text column is narrower
   than the full-width mobile measure, and at the mobile clamp "By appointment." broke after "By"
   into three ragged lines. Caught in headless render, fixed with `min(6.1vw,4.4rem)` from 900px up.

## Photography — 100% the client's own

**No stock photography. Zero Unsplash IDs**, so overlap with every sibling build is **structurally
zero** — there are no IDs to collide with. The mandatory dedup grep was run **before** image work
and **again pre-commit** across `websites/*/index.html`, `websites/*/README.md` and
`templates/*/index.html`; the portfolio-wide unique-ID count moved during the build (parallel wave
builders live), which is exactly why the re-grep is mandatory — with zero stock IDs shipped here, no
race was possible either way.

All ten GBP photos were pulled via the Places API (`photos[].name` → `/media`, `maxWidthPx=2400`)
and **inspected individually at full resolution, plus zoom crops on every region containing text,
signage, a garment tag or a background figure**. Six shipped, re-encoded with PIL to **≤350KB** and
self-hosted in `img/`.

| File | GBP photo | Attribution | Use |
|---|---|---|---|
| `hero.jpg` | photo 6 | Cutcraft barbershop | Hero — the barber in Cutcraft cap and tee under the lit CUTCRAFT sign |
| `og-preview.jpg` | photo 6 | Cutcraft barbershop | 1200×630 link-preview slice of the same frame |
| `shop.jpg` | photo 4 | Cutcraft barbershop | "The craft" — the walnut slat wall and the chair |
| `work-1.jpg` | photo 9 | Cutcraft barbershop | Gallery — comb-over with a cut hard part, mid skin fade |
| `work-2.jpg` | photo 7 | Cutcraft barbershop | Gallery — swept-back cut, tapered clean at the neck |
| `work-3.jpg` | photo 1 | Cutcraft barbershop | Gallery — high temple fade with a shaped beard line |
| `work-4.jpg` | photo 2 | Cutcraft barbershop | Gallery — tight skin fade, beard squared at the jaw |

### Screening results

**PAINTED-PHONE CHECK: CAUGHT A MISMATCH — and it is not their number.** The only exterior frame in
the set shows the unit door at **5968**, and that door is lettered for **another business
entirely**: a `PP` monogram, the name **"Patrick Portela"**, a QR code and the phone
**941-924-4020**, beside a **"PATIENT PARKING ONLY"** sign. That is neither Cutcraft's name nor
Cutcraft's number **(407) 435-3038**. The frame was **rejected outright** on the foreign-brand rule
*and* the painted-phone rule; the only Cutcraft marker in it is a feather flag reading "BARBER SHOP"
that happens to be photographed from its mirrored side. **This is the top call item — see below.**
The site therefore ships **no storefront photo**, and **no shipped image contains a single phone
digit or any third-party business name.**

**Foreign-brand rule: one rejection, two crops, one documented judgment call.**

- *Rejected:* the exterior frame above (Patrick Portela branding).
- *Cropped out:* two work frames carried a small woven **cape-maker's tag** at the shoulder. Neither
  is a competing business, but both were cropped away rather than argued about — `work-1.jpg` and
  `work-4.jpg` are framed 4:5 specifically to exclude them.
- *Judgment call, kept:* the hero frame shows a **Dyson** wordmark on the dryer in the barber's
  hand. This was inspected and kept deliberately. The rule exists to stop *another company's photo*
  or a *stock-house watermark* from shipping; this is the shop's own professionally-shot photo, of
  its own barber, in its own branded cap and tee, under its own sign, holding a tool. The wordmark
  is roughly 30px in a 1200px frame and reads as a premium-tool signal, not as an advertisement.
  Flagged here so the decision is on the record rather than an oversight.

**GPS-watermark rule: passed.** No photo in the set — shipped or rejected — carries a location,
address, GPS or timestamp overlay.

**No identifiable minors: one frame rejected.** One photo has a small figure in the waiting area in
the near background who reads as a child. It is not used. That same frame also carried a
third-party-stamped snap on a loud printed cape, so it fails twice over.

**Also not used:** the interior room photo, because it is **attributed to a reviewer (Alberto Soto),
not to the business** — the own-photo set was strong enough without it. And one overhead beard frame
with no defect at all, simply surplus to a four-tile gallery.

Every person shown in a shipped frame is an adult, in the shop's own publicly posted client work.

## Standing rules — all applied

- **Reviews: 2-column grid on desktop, 1-column on mobile.** Never 3-column towers. Verified in
  headless render: `grid-template-columns` resolves to 1 track ≤768px and 2 tracks ≥900px.
- **Aggregate is a stat block, not a quotation** — four plain cells (5.0 / 30 / Mon–Sat / By appt)
  on a walnut panel. No quote marks, no italics, no `cite`, no attribution styling.
- **Quotes verbatim**, first name + last initial, **no dates**. Verified programmatically: all five
  review bodies match the manifest strings **character-for-character after entity decoding**,
  including the typos and casing left untouched (*"reccomend"*, *"my husbands hair"*, *"I been
  telling"*, lowercase *"jesus"* and *"cutcraft"*, the double spaces in Jameson's review) and
  including the trailing emoji, which are part of what the customers wrote. The walnut-band pull
  quote was verified to be an exact substring of Carla G.'s review.
- **No contact form** — zero `<form>`, `<input>` or `<textarea>` elements. `tel:` and `sms:` only.
- **No fixed/sticky bottom mobile call bar.** The sticky header CTA (icon-only at ≤600px) is the
  persistent contact affordance.
- **Base `img` rule includes `height:auto`** — the w81+ standing rule. Verified working: every
  image's rendered box ratio matches its natural ratio at every width, including `shop.jpg`, which
  carries `width`/`height` attributes and no `object-fit`.
- **`noindex` + DEMO comment** present; **exactly one** footer "Website by Wilson Innovations"
  credit → `https://wilsoninnovations.net`.
- OG/Twitter tags absolute; JSON-LD `BarberShop` with address, geo, hours and `aggregateRating`
  5.0 / 30.
- No British spellings and no meta-commentary — both grep-verified across the whole file.

## Hours

Google hours are used **verbatim**: Mon–Fri 9:30 AM–6:00 PM, **Sat 9:30 AM–5:00 PM**, **Sun closed**.
Today's row is highlighted client-side.

One discrepancy logged: the manifest's free-text note says *"HOURS: Mon-Sat 9:30-6"*, which
contradicts **its own `hours` array** (Saturday closes at 5). The array matches the live Places pull
exactly, so the array won.

## Verification

Headless puppeteer-core + Edge, `deviceScaleFactor: 1`, at 360 / 390 / 414 / 768 / 1024 / 1366 / 1440.

- **H1 breaks to exactly 2 lines at every width tested**, measured with `Range.getClientRects()`
  rather than by estimating from line-height. Kranky confirmed as the computed font family.
- **Horizontal overflow: zero** — `scrollWidth === innerWidth` at all seven widths.
- **Reviews grid: 1 column ≤768px, 2 columns ≥900px.** Gallery 1 / 2 / 4; service cards 1 / 2 / 2.
- **JS-off safe** — reveal styles are scoped under `html.js`, which only the inline script adds.
  With JavaScript disabled, **0 of 29** `.rv` elements are hidden.
- **No stretched images** — all six load, and every rendered box ratio matches its natural ratio.
- **Tap targets ≥44px** for every link and button (the skip link is a focus-only affordance). One
  43.6px footer credit link was caught in render and fixed.
- `prefers-reduced-motion` disables the reveals and the hover lifts.

## Call items for Wilson

1. **THE DOOR IS SOMEBODY ELSE'S — lead with this.** Their own Google photo of the building shows
   the 5968 door lettered **"Patrick Portela", 941-924-4020**, with a "PATIENT PARKING ONLY" sign.
   Ask which unit is actually theirs and whether the listing needs a suite number. A customer
   driving to 5968 today walks up to another business's door — that is a concrete, free win to hand
   Jesus on the call, and it explains why the site ships no storefront shot.
2. **Confirm the phone.** (407) 435-3038 is an Orlando cell on a Sarasota shop. Confirm it is the
   number he wants ringing. **The 407 is also the rapport opener** — he moved here from Orlando; ask
   about it.
3. **He has no exterior signage in any photo.** No Cutcraft sign, no window lettering, nothing but a
   generic "BARBER SHOP" feather flag. For a 5.0 × 30 shop, that is money left on the sidewalk and
   an easy thing to be genuinely useful about.
4. **Appointment-first is the pitch.** Two reviews say book ahead. A site that takes bookings is
   worth more to him than a site that lists hours — ask what he books with now (phone? Instagram
   DMs? an app?) and whether he wants a booking link in the header.
5. **The wedding-day review is the headline asset.** Occasion work — weddings, graduations, senior
   photos — is bookable months ahead and price-insensitive. Ask if he wants to go after it.
6. **Confirm the price list.** No prices are published here. A reviewer volunteers that the price is
   *"very fair for the work he puts into"* — that is a strength worth publishing.
7. **Confirm the service menu.** The four cards are read off his own photographs (fades, hard parts
   and line-ups, beard shaping, blow-dry finish). Confirm nothing is missing — and whether he does
   kids' cuts, which nothing in the current evidence establishes either way.
8. **Ask for more photos.** Nine own photos is thin for a shop this good, and one of the best
   interior shots on his profile was taken by a *customer*, not by him.
9. **Re-check website status at the call** — verified "none" today, but check again.
