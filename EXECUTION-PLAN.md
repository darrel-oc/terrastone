# EXECUTION PLAN — Terrastone Hydraulic Hose & Repair LTD
# ==========================================================
# Prepared by: Claude Code (Opus 4.6)
# For review by: Rob Hole — Octopus Creative / Canadian AI Guy
# Date: 2026-03-08
# Status: REVISED per Rob's feedback (v2)
# ==========================================================

## Confirmation of Understanding

I have read and fully absorbed:
- [x] CLAUDE.md (all 10 matrices)
- [x] `/references/client-notes.md` — discovery call summary, email threads, agreed scope, PM notes
- [x] `/references/deep-research.md` — website audit, SEO keywords, competitor analysis, customer avatars, copy strategy
- [x] `/references/Onboarding Survey/Terrastone Onboarding Survey Submission.csv` — Tyson's raw form submission
- [x] `/references/Client Communications/Transcripts/` — discovery call transcript (41 min, Feb 24, 2026)
- [x] `/references/Brand Files/` — DESIGN 3 (full gear logo), DESIGN 4 (TS monogram), both in colour and B&W
- [x] `/references/Pictures/` — 46 photos reviewed (shop interior, Pulsar hose, fittings wall, equipment, job sites, Klondike oil)

### Two-Phase Build Understanding

**Phase 1 (My job):** Build 9 standalone HTML5 files (7 pages + 3 homepage options) as high-fidelity design blueprints. Each file uses HTML5, Tailwind CDN, Google Fonts, and inline CSS. Every `<section>` maps 1:1 to a CrewRM page builder section. Structural comments guide the designer.

**Phase 2 (Designer's job):** Rebuild each file section-by-section inside CrewRM (HighLevel) page builder. Forms swapped for native HL forms. Navigation rebuilt as HL nav element. Schema pasted into HL Header Tracking Code.

---

## Confirmed Sitemap (9 Files)

| # | File | Page | Build Priority |
|---|------|------|---------------|
| 1 | `index-option-a.html` | Home — Leary-Style Dark Industrial (Octopus Creative standard) | BUILD FIRST |
| 2 | `index-option-b.html` | Home — Warm/Open "Workshop Door Is Open" (earth tones, editorial) | BUILD SECOND |
| 3 | `index-option-c.html` | Home — Dark Slate Steel Blue (agency-polished, premium trades) | BUILD THIRD |
| — | *PAUSE — Send all 3 to Rob for direction selection* | | |
| 4 | `services.html` | Services | After homepage approval |
| 5 | `about.html` | About Tyson | After homepage approval |
| — | *PAUSE — Review gate* | | |
| 6 | `service-areas.html` | Service Areas (Local SEO) | After services/about approval |
| 7 | `products.html` | Products / Brands We Carry | After services/about approval |
| 8 | `faq.html` | FAQ (AI/GEO Fodder) | After services/about approval |
| 9 | `contact.html` | Contact | After services/about approval |

---

## Design System Summary

### Colour Palette
| Role | Hex | Usage |
|------|-----|-------|
| Forge Black | `#1A1A18` | Primary page background |
| Charcoal | `#222220` | Alternating sections |
| Dark Steel | `#2A2A27` | Cards, glassmorphic surfaces |
| Iron | `#3A3A36` | Borders, subtle dividers |
| Terrastone Amber | `#C8860A` | Primary accent — CTAs, icons, key words |
| Sand Yellow | `#D4B483` | Secondary highlights |
| Alert Red | `#C0392B` | Emergency CTAs only (sparingly) |
| Off-White | `#F0EDE8` | Text primary |
| Warm Grey | `#9A9590` | Muted/secondary text |

### Typography
| Element | Font | Weight | Treatment |
|---------|------|--------|-----------|
| H1 | Barlow Condensed | 800 | UPPERCASE, 48-72px, tight tracking |
| H2 | Barlow Condensed | 700 | UPPERCASE or title case, 32-42px |
| H3 | Barlow | 600 | Title case, 20-24px |
| Body | Inter | 400 | 16-18px, line-height 1.7 |
| Labels | Barlow | 600 | UPPERCASE, tracking-widest, 11-13px |
| CTA Buttons | Barlow Condensed | 700 | UPPERCASE, 16-20px |

### Design Direction
- **Vibe:** "The Midnight Foreman" — dark, punchy, real-photo-driven
- **Reference:** Leary Site Services (learysiteservices.ca)
- **Key patterns:** Massive condensed headlines with amber power words, real photography with dark overlays, alternating dark/light sections, asymmetric 2-col layouts, card-lift hover effects, pulsing emergency CTA

### Logo Usage
- **Header:** DESIGN 3 BW 2 (white version of full gear logo) — works on dark header
- **Footer:** Same, centred
- **Favicon:** DESIGN 4 (TS monogram) — works at small sizes
- **Option B (lighter direction):** DESIGN 3 colour version (gold on light background)

### Available Photography (mapped to pages)
| Photo | Subject | Best Use |
|-------|---------|----------|
| 1F3A1379.jpg | Fittings wall — massive blue bins | Hero BG, "Large Inventory" proof, Products page |
| 1F3A9884.jpg | Pulsar hose close-up with branding | Services (hydraulic), Products |
| 1F3A9898.jpg | Pulsar Carbonite hose rack | Services, Products |
| 1F3A9908.jpg | Chrome crimp fittings macro | Services, Products |
| 1F3A5482.jpg | Red Weidemann loader in shop | Services (farm equipment), About |
| IMG_0246.jpg | Service truck at job site with excavator | Hero, Service Areas |
| IMG_7165.jpg | Hydraulic fitting close-up on equipment | Services detail |
| 1F3A9915.jpg | Klondike Oil Tractor Fluid pail | Services (oil), Products |
| IMG_6108.jpg | Concrete pump truck at shop | About (shop exterior), Service Areas |
| FullSizeRender.jpg | Truck + trailer at gravel pit | Service Areas (background only — NOT featured per Tyson) |
| 1F3A5490.jpg, IMG_7159.jpg, etc. | Additional shop/equipment shots | Supporting imagery throughout |

---

## Page-by-Page Section Outline

### 1. index-option-a.html (DARK INDUSTRIAL)

**Avatar Priority:** The Logger (primary), The Farmer (secondary)
**Primary Goal:** Phone call or form submission
**H1:** `Blown Hose? We've Got the Fitting. Call Tyson — 24/7.`

| # | Section | Layout | Content Strategy |
|---|---------|--------|-----------------|
| 1 | **Hero** | Full viewport, BG image (fittings wall or job site, dark overlay), centred text | H1 in Barlow Condensed 800. Sub: "Custom hydraulic hose manufacturing and repair. Farm equipment. Oil sales. Serving Mission to Hope — day or night." Two CTAs: amber pulsing "Call (604) 302-9525" + outline "Get a Free Quote" |
| 2 | **Trust Strip** | 5 icons in horizontal row, dark surface BG | 24/7 Emergency / Large Inventory / Family Owned & Operated / Mobile Service Available / Fraser Valley — Maple Ridge to Hope |
| 3 | **The Knife Twist** | Single column, dark BG, no header | Jon Benson sequence: "Your machine is down..." → quantify downtime cost → most shops don't answer → "That's exactly why Terrastone exists." Then Tyson's voice: "I keep a large inventory..." |
| 4 | **Services Overview** | 4 cards in 2x2 grid (stacked on mobile) | Hydraulic Hoses / Farm Equipment / Klondike Oil / Millwright. Each: icon, title, 2-line desc, "Learn More" link. Card-lift hover. |
| 5 | **The Transformation** | 2-col: dark card left, amber-tint card right | BEFORE: machine down, shops not answering, crew idle. AFTER: hose made, machine running, back to work. |
| 6 | **Brands Strip** | Logo images in row, dark BG | Pulsar Hydraulics, Klondike Oil, Greenline reference |
| 7 | **Service Area Teaser** | Text with town list, link to service-areas.html | "We serve Maple Ridge to Hope and everywhere in between." |
| 8 | **Final CTA** | Full-width amber-bordered section | "Ready to get your machine back up and running?" + Call button + Message button |
| 9 | **Footer** | Standard footer per Matrix 7 | Logo, tagline, 3-col links, footer CTA row, copyright, social |

### 2. index-option-b.html (DISTINCT ALTERNATIVE DIRECTION)

**This is NOT a colour swap of Option A.** It's a genuinely different design with its own layout, visual language, and personality. Same core content and copy strategy, but a completely different visual approach.

**Design concept: "The Workshop Door Is Open"**
- Warm, inviting, photo-forward. Feels like stepping into a clean, well-run shop.
- Tyson's rust/sand colour preferences honoured here — warm earth tones, golden amber accents
- Primary BG: warm cream/off-white (`#F5F0E8`) with dark charcoal type (`#2A2A27`)
- Accent palette: Tyson's rust yellow (`#C8860A`) + sand yellow (`#D4B483`) + a warm brown (`#5C4A32`)
- The colour logo (DESIGN 3 gold) used — matches the warm palette

**Key layout differences from Option A:**
- **Hero:** Split-screen — massive photo on one half, text + CTA on the other. Not centred overlay text. More photo visibility. Feels editorial, not cinematic.
- **Trust Strip:** Horizontal badges with warm amber icon blocks on white cards (vs dark surface)
- **Services Overview:** Horizontal card strip with large photo backgrounds per service (vs grid of icon cards). Each card is a full-bleed photo with text overlay at bottom.
- **The Knife Twist:** Presented as a pull-quote / editorial block with a large dramatic photo alongside (vs single-column text-only)
- **Transformation:** Timeline/journey style — horizontal on desktop, vertical on mobile — with icons and connecting lines (vs two side-by-side cards)
- **Section rhythm:** White → warm cream → white → accent section (vs dark → charcoal → dark)
- **Typography:** Same Barlow Condensed headlines but in dark charcoal. Body text in dark warm grey. Feels more readable, less dramatic.
- **Cards:** White with subtle shadow and warm rust left-border accent. Rounded corners.
- **Overall feel:** Open, clean, approachable. Trades-authentic but less intense. Think: the Greenline "open looking, not crowded" feel that Tyson mentioned, merged with the Octopus Creative polish.

**Same content as Option A:** H1, copy, CTAs, phone numbers, sections — all identical in substance. The visual treatment and layout structure are what's different. Rob and Tyson are choosing a visual direction.

### 3. index-option-c.html (DARK SLATE STEEL BLUE)

**This is the "premium trades company that has their shit together digitally" option.** Sourced from CLAUDE-KICKOFF-PROMPT.md (Manus documentation).

**Design concept: "Precision Under Pressure"**
- Deep charcoal/slate background (`#1A2332`) — cooler than Option A's warm black
- Steel blue accent (`#2E7FD9`) — confident, technical, modern
- Secondary accent: warm amber (`#C8860A`) reserved for emergency CTAs only — the contrast between cool blue and hot amber signals "we're professional AND we're urgent when it counts"
- Typography: DM Sans or Outfit — clean modern sans-serif, NOT Inter. Still bold headlines but cleaner, more geometric feel.
- Geometric section dividers and subtle texture overlays
- Photography still prominent but with a cooler, more processed treatment (slight desaturation + blue-tint overlay)

**Key layout differences from A and B:**
- **Hero:** Angled/diagonal split — photo fills 60% at an angle, text overlays on the dark slate portion. Dynamic, not static. Geometric.
- **Trust Strip:** Horizontal with steel blue icon circles on dark slate cards. Clean geometric badges.
- **Services Overview:** Icon-forward cards with steel blue top border, dark card backgrounds. Grid layout but with more whitespace and geometric precision.
- **The Knife Twist:** Blue-bordered pull-quote block with geometric accent lines. Feels more "engineered" than raw.
- **Transformation:** Two panels with a dividing line — BEFORE in dark slate, AFTER with steel blue tint. Clean and structured.
- **Section rhythm:** Dark slate → slightly lighter slate → dark slate → blue accent section
- **Overall feel:** Premium, confident, technically precise. Like a high-end industrial equipment brand's website. Still trades-authentic but with a digital polish that says "these guys run a tight operation."

**Same content as A and B:** Identical copy, CTAs, phone numbers. Pure visual direction choice.

### 5. services.html

**Avatar Priority:** All three avatars (each service maps to a different avatar)
**H1:** `What We Fix. What We Make. What We Carry.`

| # | Section | Layout | Content Strategy |
|---|---------|--------|-----------------|
| 1 | **Hero/Intro** | Dark BG, H1, 3-line intro | "Here's what Tyson and the team do. No fluff, no upselling." |
| 2 | **Hydraulic Hoses** | 2-col: text left, photo right (Pulsar hose close-up) | H2: "Custom Hydraulic Hoses — Made While You Wait." Knife: "You don't know the fitting? That's fine. Bring the hose." What's included list. CTA: Call for Availability. |
| 3 | **Farm Equipment** | 2-col: photo left (Weidemann in shop), text right | H2: "Farm Equipment Repairs — Barn or Field." Knife: "Planting season doesn't care about your broken tedder." Equipment list. Brief mobile mention (one line, not featured). CTA: Book a Repair. |
| 4 | **Klondike Oil** | 2-col: text left, photo right (Klondike pail) | H2: "Klondike Oil — Pails, Drums, and Bulk." Factual, no knife. Authorized distributor. CTA: Call for Pricing. |
| 5 | **Millwright** | Single column, shorter section | H2: "Millwright Services & Gravel Pit Work." Brief. CTA: Get a Quote. |
| 6 | **How It Works** | 3-step horizontal (stacked mobile) | 1. Call/text Tyson → 2. Bring in hose or describe job → 3. Pick it up fixed, usually same day |
| 7 | **CTA + Footer** | Standard | Emergency CTA block + footer |

### 6. about.html

**Avatar Priority:** All three (trust-building page)
**H1:** `The Guy Who Actually Answers the Phone`

| # | Section | Layout | Content Strategy |
|---|---------|--------|-----------------|
| 1 | **Tyson's Story** | 2-col: text left, photo right (Tyson at work) | StoryBrand guide positioning. "I started Terrastone because I got tired of watching guys lose half a day..." Grounded, honest, no corporate fluff. |
| 2 | **Family-Owned** | Single column, dark BG, pull quote style | "When you call Terrastone, you're calling me. Not a call centre." |
| 3 | **The Inventory Advantage** | 2-col: photo left (fittings wall), text right | "Most guys don't know the exact fitting they need. I keep a large inventory so I can make your hose while you wait." |
| 4 | **Photo Gallery** | Grid of shop photos (3-4 images) | Shop interior, equipment, Tyson working, hose manufacturing |
| 5 | **CTA + Footer** | Standard | "Need a hose made? Call Tyson." |

### 7. service-areas.html

**Avatar Priority:** The Logger (SEO landing page)
**H1:** `We Cover the Fraser Valley — Maple Ridge to Hope`

| # | Section | Layout | Content Strategy |
|---|---------|--------|-----------------|
| 1 | **Intro** | Dark BG, H1, brief paragraph | "Our shop is in Deroche, but our reach goes from Maple Ridge to Hope." |
| 2 | **Area Cards** | Cards grid (1-col mobile, 2-col desktop) | Mission & Mission East, Dewdney/Deroche (home base badge), Agassiz/Harrison Hot Springs, Chilliwack, Hope & Surrounding, Maple Ridge (expanding). Each: area name, common customer types, brief note. |
| 3 | **Map** | Full-width section | Embedded Google Maps or static map placeholder with alt text |
| 4 | **Local SEO Paragraphs** | Single column, one paragraph per area | Natural keyword usage per area. Short, factual, specific. Each mentions phone number. |
| 5 | **CTA + Footer** | Standard | "In the valley? Give me a call." |

### 8. products.html

**Avatar Priority:** All three
**H1:** `What We Keep in Stock`

| # | Section | Layout | Content Strategy |
|---|---------|--------|-----------------|
| 1 | **Intro** | Dark BG, H1, brief paragraph | "I keep a large inventory on hand. If you're not sure what you need, bring the hose." |
| 2 | **Product Categories** | Cards or clean open layout (Greenline-inspired) | Hydraulic Hose (Pulsar), Hydraulic Fittings, Klondike Oil Products, Agricultural Hose & Fittings. Each with brief description and photo. |
| 3 | **Greenline Reference** | Callout/note block | "We source from Greenline Hose. For the full fitting catalog, visit greenlinehose.com. Call us to check availability." |
| 4 | **Availability CTA** | Amber section | "Not sure if we have your fitting? Call before you drive out." + phone CTA |
| 5 | **Footer** | Standard | |

### 9. faq.html

**Avatar Priority:** All three + AI search engines
**H1:** `Questions We Get All the Time`

| # | Section | Layout | Content Strategy |
|---|---------|--------|-----------------|
| 1 | **Intro** | Brief, dark BG | Short lead-in paragraph |
| 2 | **FAQ Accordion** | 10 Q&A pairs, expand/collapse | All 10 questions from Matrix 8. Each answer: 50-100 words, conversational, quotable by AI. FAQPage schema in head. |
| 3 | **Still Have Questions CTA** | Amber block | "Can't find your answer? Call Tyson." + phone CTA |
| 4 | **Footer** | Standard | |

### 10. contact.html

**Avatar Priority:** The Logger (fastest path to conversion)
**H1:** `Get in Touch — Every Way That Works for You`

| # | Section | Layout | Content Strategy |
|---|---------|--------|-----------------|
| 1 | **Contact Methods** | 3 large cards (stacked mobile) | Call/Text: (604) 302-9525 / Email: tyson@terrastoneltd.com / Visit: 41600 Dyke Rd, Deroche. Each with icon and brief note. |
| 2 | **Contact Form** | 2-col: form left, hours right (stacked mobile) | Name, Phone, Email, Message, Submit. HL FORM comment for designer. Hours table beside it. |
| 3 | **Map** | Full-width embedded Google Maps | 41600 Dyke Rd, Deroche, BC V0M 1G0 |
| 4 | **Emergency Callout** | Amber-bordered callout box | "For emergency hydraulic failures outside business hours — call (604) 302-9525." |
| 5 | **Footer** | Standard | |

---

## Copy Strategy Summary

### Headline Angles Per Page

| Page | Headline Angle | Knife-Twist Hook | Primary CTA |
|------|---------------|-----------------|-------------|
| Home | Emergency capture — "Blown hose? We've got the fitting." | Machine down, crew idle, shops not answering, money bleeding | Call (604) 302-9525 |
| Services | Competence display — "What we fix. What we make." | Per-service pain: "You don't know the fitting? Bring the hose." | Call for Availability |
| About | Trust/personal — "The guy who actually answers the phone." | Most shops = call centres. Terrastone = Tyson. | Call Tyson |
| Service Areas | Local reach — "We cover the Fraser Valley." | No knife — SEO utility page. Factual. | Call if you're in the valley |
| Products | Inventory proof — "What we keep in stock." | "Most guys don't know what they need. That's fine." | Call to check availability |
| FAQ | Objection handler — "Questions we get all the time." | Each answer handles a buying objection | Call for anything else |
| Contact | Zero friction — "Every way that works for you." | No knife — pure conversion. Remove all barriers. | Call / Email / Visit / Form |

### Copywriting Layers Applied

All pages will layer these four frameworks:
1. **Jon Benson Knife Twist** — Name the pain, twist it, offer the lifeline, paint the after
2. **Gary Halbert A-Pile** — Every headline survives the mailbox sort. Write to ONE person.
3. **Digital Marketer Before/After/Bridge** — Before state opens sections, after state closes them
4. **StoryBrand** — Customer is the hero, Tyson is the guide (with hero-within-the-guide moments on About page)

### Voice Calibration
- Tyson talking to a buddy who called about a blown hose
- Short sentences. Periods.
- "I" and "we" naturally. "Yeah" and "no problem" and "give me a call."
- Specific > vague. Local > generic. Honest > polished.
- Test: Would Tyson actually say this on the phone? If no, rewrite.

---

## Shared Components (All Pages)

### Header
```
[LOGO (DESIGN 3 B&W)]  [Home] [Services] [About] [Service Areas] [Contact]  [phone icon (604) 302-9525]
```
- Sticky on scroll
- Mobile: hamburger + phone number always visible
- Active page: amber underline/colour on nav link

### Footer
- Logo centred, tagline below
- 3-col: Services links / Quick Links / Contact info
- Footer CTA row above columns: "Need a hose made? Call Tyson." + amber call button
- Copyright, Privacy, Terms, Facebook icon
- All phone numbers as `tel:` links

### Mobile Sticky CTA Bar
- Fixed bottom bar, mobile only (`md:hidden`)
- Amber BG, black text, Barlow Condensed Bold, UPPERCASE
- "Call Tyson Now — (604) 302-9525"
- Min height: 56px, z-index: 9999

### Schema (All Pages)
- LocalBusiness JSON-LD in `<head>` (exact schema from CLAUDE.md Matrix 6)
- Additional schema per page type (FAQPage on faq.html, Service on services.html, etc.)
- GA4 placeholder script in `<head>` of all pages

---

## Assumptions (Flagged) — Updated per Rob's Feedback

Each assumption will also be flagged with an HTML comment in the relevant file.

1. **~~REMOVED: "Since [Year]" trust badge.~~** Per Rob: Tyson is young and hasn't been around long. Business longevity is NOT a selling point. Trust strip will use "Fraser Valley — Maple Ridge to Hope" instead. No founding year referenced anywhere on the site.

2. **No testimonials or reviews sections.** Per Rob: Tyson doesn't have reviews yet. No testimonial blocks, no star ratings, no review carousels. Storytelling copy that puts the reader in the customer's shoes is fine (e.g., the knife-twist "your machine is down" narrative), but no fabricated or placeholder review content. Reviews/testimonials to be addressed separately later.

3. **Chilliwack IS included in service areas.** Per Rob: Tyson would have no problem with it. Adding Chilliwack as a named service area alongside Mission, Dewdney/Deroche, Agassiz/Harrison, Hope, and Maple Ridge.

4. **Option B is a genuinely different design direction,** not just a colour swap. Per Rob: Two completely different styles. Option A = Leary-style dark industrial (Octopus Creative standard). Option B = distinct visual approach honouring Tyson's stated preferences (rust/sand colours, open/clean feel) with a different layout structure. Same content, different visual language.

5. **ASSUMPTION: Pulsar Hydraulics and Greenline Hose do not have logos available.** Will use text-based brand references in the "Brands We Work With" strip rather than logo images. If Rob can source logos, the designer can swap them in.

6. **ASSUMPTION: Photos in `/references/Pictures/` are cleared for website use.** These were shared by Tyson as "Terrastone branding photos" and the onboarding form confirms "Yes, I will send them" for photos. Using them as provided.

7. **ASSUMPTION: FullSizeRender.jpg shows the mobile hose trailer** at a gravel pit. Per Tyson's explicit instruction ("do not want that to be the focus"), this photo will only be used as a background/atmosphere shot (if at all) and never captioned or featured as mobile service.

8. **Both options must look premium — Octopus Creative standard.** Per Rob: Highly visual. Real photos used prominently (large, full-bleed, not thumbnails). This needs to look "effing good." Neither option should feel template-y or generic.

---

## Questions for Rob (3 max, per CLAUDE.md)

**None.** All information needed for the build is provided in the reference materials. The EXPRESS tier directive says to make safe assumptions for minor gaps, and the flagged assumptions above cover the only gaps I found. Proceeding with the build upon your approval.

---

## Build Sequence & Review Gates

```
PHASE 1: Homepage Options (3 variants)
  ├── Build index-option-a.html (dark industrial — Leary-style)
  ├── Build index-option-b.html (warm/open workshop — earth tones, editorial)
  ├── Build index-option-c.html (dark slate steel blue — agency-polished)
  └── PAUSE → Send to Rob → "Which direction feels right for Tyson?"

PHASE 2: Core Pages (in chosen direction)
  ├── Build services.html
  ├── Build about.html
  └── PAUSE → Send to Rob for review

PHASE 3: Remaining Pages
  ├── Build service-areas.html
  ├── Build products.html
  ├── Build faq.html
  ├── Build contact.html
  └── PAUSE → Final review

PHASE 4: Handoff Checklist
  ├── All phone numbers are tel: links
  ├── All pages have correct meta tags and schema
  ├── Mobile sticky CTA bar on all pages
  ├── No Lorem Ipsum anywhere
  ├── All images have descriptive alt text
  ├── Internal links consistent across all pages
  ├── Header and footer identical across all pages
  ├── GA4 placeholder in <head> of all pages
  ├── Designer handoff comments at top of each file
  └── Section comments throughout for CrewRM mapping
```

---

## Ready to Build

Awaiting Rob's approval of this execution plan. Once confirmed, I will build `index-option-a.html` first.
