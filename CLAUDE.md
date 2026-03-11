# CLAUDE.md — WEBSITE BUILD INSTRUCTIONS
# ============================================================
# Client:  Terrastone Hydraulic Hose & Repair LTD
# Owner:   Tyson Gordon
# Agency:  Octopus Creative Inc. / Canadian AI Guy
# PM:      Rob Hole (rob@canadianaiguy.ca | 825-793-2224)
# Date:    2026-03-08
# Tier:    EXPRESS
# ============================================================
#
# HOW TO USE THIS FILE:
# 1. Read this CLAUDE.md completely before touching a single file
# 2. Read ALL files in /reference/ (whatever exists)
# 3. Build in the order defined in Matrix 1
# 4. Pause for Rob's review after index.html + services.html
# 5. Complete remaining pages after approval
#
# ============================================================


# PROJECT GOAL

Build the Terrastone Hydraulic Hose & Repair website as 7 high-fidelity, standalone HTML blueprints. Each file must be visually sharp — dark, industrial, premium — AND structured so that a designer can rebuild it section-by-section inside **CrewRM's page builder** (HighLevel / GHL) without guesswork.

**Client:** Terrastone Hydraulic Hose & Repair LTD
**Owner:** Tyson Gordon
**Industry:** Hydraulic hose repair, agricultural equipment repair, oil distribution, millwright
**Current URL:** www.terrastoneltd.ca (Wix — broken contact page, no mobile CTAs, invisible on Google)
**Final Platform:** CrewRM (HighLevel) page builder — this is where the live site will be built and hosted
**Build Process:** Claude Code → HTML5/CSS/Tailwind prototype → Designer rebuilds in CrewRM page builder section by section
**Primary Conversion Goal:** Phone call or contact form submission from a field operator with a blown hose or broken equipment
**Secondary Goal:** Local SEO visibility for Maple Ridge to Hope corridor (Fraser Valley, BC)

---

## ⚠️ CRITICAL: TWO-PHASE BUILD — READ THIS FIRST

This is a **two-phase project**. Your job (Phase 1) is to build the HTML prototype. A designer's job (Phase 2) is to implement it in CrewRM's page builder. Both phases must succeed for the client to get a live website.

### Phase 1 — Your Deliverable (Claude Code)
Build 7 standalone HTML5 files using HTML, CSS, and Tailwind CDN. These are **high-fidelity design blueprints** — pixel-accurate representations of what the final site should look like. They are not the live site. They are the approved design reference the designer works from.

### Phase 2 — Designer's Deliverable (CrewRM Page Builder)
The designer takes your HTML files and rebuilds them inside **CrewRM's page builder** (HighLevel/GHL). This is a drag-and-drop visual builder with the following characteristics that YOU must design around:

**What CrewRM Page Builder supports natively:**
- Section-based layout (every page is a stack of full-width sections)
- Two-column and three-column row layouts within sections
- Custom HTML blocks (for anything the native builder can't do)
- Google Fonts (specify exact font names — designer will match them)
- Custom CSS per element and per section
- Background images and video backgrounds on sections
- Sticky headers (via custom CSS)
- Forms (native HL forms — designer will swap your HTML form for a HL form)
- Buttons with click-to-call (`tel:` links)
- Image elements, text elements, divider elements
- Custom code blocks (for schema markup, analytics, etc.)
- Mobile responsive toggle (each section can be hidden on mobile or desktop)

**What CrewRM Page Builder does NOT support natively (use Custom HTML blocks):**
- Complex CSS animations (keep animations simple or use CSS-only)
- Multi-level dropdown navigation (keep nav flat — no dropdowns needed for this site)
- CSS Grid layouts (use Flexbox-based layouts the builder can approximate)
- Sticky elements other than the header

**How to structure your HTML for easy CrewRM implementation:**

1. **Section = `<section>` tag.** Every `<section>` in your HTML maps to one "Section" in the HL page builder. Name each section with an HTML comment so the designer knows what it is:
   ```html
   <!-- SECTION: Hero -->
   <section class="hero-section">...</section>
   
   <!-- SECTION: Pain Points -->
   <section class="pain-section">...</section>
   ```

2. **Columns = nested divs.** A two-column layout in your HTML maps to a two-column Row in HL:
   ```html
   <div class="row-2col">
     <div class="col"><!-- left content --></div>
     <div class="col"><!-- right content --></div>
   </div>
   ```

3. **Background images on sections.** In HL, background images are set on the Section, not as `<img>` tags. In your HTML, use CSS `background-image` on the `<section>` element so the designer knows which sections have background images:
   ```html
   <section style="background-image: url('assets/hero-bg.jpg'); background-size: cover;">
   ```

4. **Forms.** Build a realistic HTML form with all the right fields. Add this comment above it:
   ```html
   <!-- HL FORM: Replace this with a native CrewRM form in the page builder. Match field names exactly. -->
   ```

5. **Navigation.** Build a clean, flat navigation (no dropdowns). The designer will implement this as a HL navigation element. Add:
   ```html
   <!-- HL NAV: Rebuild as a native HL navigation element. Sticky. Phone number CTA in header. -->
   ```

6. **Schema markup.** Place all JSON-LD schema in a `<script>` tag in the `<head>`. Add:
   ```html
   <!-- HL CUSTOM CODE: Paste this JSON-LD block into the Page Settings > Header Tracking Code in HL. -->
   ```

7. **Mobile sticky CTA bar.** This requires a Custom HTML block in HL. Add:
   ```html
   <!-- HL CUSTOM HTML: This mobile sticky bar requires a Custom HTML element in HL with the CSS below. -->
   ```

### Designer Handoff Notes (include at the top of each HTML file)

At the very top of each HTML file, include a comment block that tells the designer exactly what to do:

```html
<!--
=================================================================
TERRASTONE — [PAGE NAME]
Designer Handoff Notes
=================================================================
FINAL PLATFORM: CrewRM (HighLevel) Page Builder
FONTS: [List exact Google Font names used]
COLOURS: [List hex values for all colours used]
SECTIONS ON THIS PAGE: [List all section names in order]
CUSTOM HTML REQUIRED: [List any sections that need Custom HTML blocks]
FORMS: [List any forms — replace with native HL form]
SCHEMA: [Confirm JSON-LD is in the head — paste into HL Header Tracking Code]
=================================================================
-->
```

---

## Project Tier

**TIER: EXPRESS**

Rob has done a full discovery call (41 min, Feb 24, 2026), received a completed onboarding form (Mar 2, 2026), and has all brand assets. Claude makes safe assumptions for any minor gaps. No interactive discovery needed. Build fast, build right, share index.html + services.html for approval before completing the rest.

## Research Mode

**RESEARCH: PROVIDED**

Full research is in `/reference/deep-research.md`. This includes:
- Live website audit (current site, broken pages, mobile failures)
- Local SEO keyword gap analysis (6 high-intent keywords Terrastone is invisible for)
- Competitor analysis (Air-Way Canada, JSD Equipment, Valley Mobile Hose, New-Line, HN Industrial)
- Google Business Profile status
- Customer avatar profiles
- Copywriting strategy per page

Use this as the primary source of truth for all market claims and competitive positioning.


# ============================================================
# MATRIX 0: SAFE ASSUMPTIONS & RESEARCH PROTOCOL
# ============================================================

## The Safe Assumption Directive

Research is provided. Use it. For any remaining gaps, apply these safe assumptions:

**Customer Avatars:** Three primary avatars are defined in `/reference/deep-research.md`. The dominant avatar is "The Logger/Heavy Equipment Operator" — a working man in the Fraser Valley with a blown hose, standing in a field, calling from a muddy iPhone, who needs someone to answer and fix it TODAY. Every design and copy decision runs through this filter first.

**Pain Points:** Already documented. The three universal pains for this client's customers are: (1) downtime costs money every minute the machine is stopped, (2) most shops don't answer after hours or don't have the fittings in stock, (3) they don't know the exact fitting spec — they just have a broken hose. Tyson solves all three. Make that obvious.

**Competitive Positioning:** Terrastone's differentiators are large inventory (they have the fitting in stock), 24/7 availability (not just a sign — a real commitment), family-owned (Tyson answers the phone himself), and mobile capability (he can come to you). These are not generic claims. They are specific and defensible. Use them as such.

**Voice & Tone:** Defined precisely in Matrix 5. Do not deviate.

### The Flag System

When Claude makes an assumption, flag it:

```html
<!-- ASSUMPTION: [What was assumed and why. Update if incorrect.] -->
```


# ============================================================
# MATRIX 1: SITE MAP
# ============================================================

## Pages to Build (in build order):

1. **index.html** — Home (The Emergency Capture + Trust Builder)
2. **services.html** — Services (The Full Menu — hydraulic, ag, oil, millwright)
3. **about.html** — About Tyson (The Human Behind the Hose)
4. **service-areas.html** — Service Areas (Local SEO engine — Fraser Valley coverage)
5. **products.html** — Products / Brands We Carry (Greenline-style open catalog reference)
6. **faq.html** — FAQ (AI/GEO fodder + objection handler)
7. **contact.html** — Contact (Every way to reach Tyson, map, form)

## Page Goals & Keywords:

| Page | Primary Goal | Focus Keyword | Secondary Keywords | Target Avatar |
|------|-------------|---------------|--------------------|---------------|
| index.html | Phone call / form submit | `hydraulic hose repair Fraser Valley` | `24/7 hydraulic repair BC`, `emergency hose repair` | The Logger |
| services.html | Educate + convert | `hydraulic hose manufacturing Deroche` | `farm equipment repair Mission BC`, `Klondike oil distributor` | All three avatars |
| about.html | Build trust | `Terrastone Hydraulic Hose Deroche BC` | `family owned hydraulic repair BC` | All three avatars |
| service-areas.html | Local SEO | `hydraulic hose repair Mission BC` | `hydraulic repair Agassiz`, `hose repair Hope BC` | The Logger |
| products.html | Show inventory depth | `hydraulic fittings Fraser Valley` | `Pulsar hydraulic hose`, `Greenline fittings BC` | All three avatars |
| faq.html | AI/GEO ranking + objections | `how to replace hydraulic hose` | `hydraulic hose fitting types`, `emergency hose repair cost` | All three avatars |
| contact.html | Contact / direction | `contact Terrastone hydraulic` | `Deroche BC hydraulic shop` | All three avatars |

## Build Priority Note

**index.html is the most important page.** It must be perfect before anything else is built. The homepage is where 80% of new visitors land. It must pass the "muddy iPhone test" — a logger in a field can find the phone number and tap it within 3 seconds of landing.


# ============================================================
# MATRIX 2: ARCHITECTURE & PLATFORM CONSTRAINTS
# ============================================================

**Format:** Single-file Static HTML5 per page. No JavaScript frameworks (no React/Vue).
**Styling:** Tailwind CSS utility classes via CDN (`https://cdn.tailwindcss.com`).
**Fonts:** Google Fonts via `<link>` tag in `<head>`.
**Icons:** Inline SVGs only (Heroicons style). No icon font libraries.
**Images:** Use placeholder `<div>` blocks with detailed image descriptions in comments. Tyson's actual photos are in `/reference/assets/` — use them where specified.

## Platform Annotations

Every section MUST start with a structural comment block:

```html
<!-- SECTION: [Section Name] | Layout: [e.g., "2-col: text left, image right"] | Purpose: [e.g., "Emergency CTA capture"] -->
```

## Layout Rules

- Design for mobile-first. The primary user is on a phone, outdoors, possibly with one hand.
- All primary CTAs must be minimum 48x48px tap targets.
- Phone number must appear as a `tel:` link EVERY time it appears. No exceptions.
- No complex CSS Grid overlapping that a designer can't replicate in a standard builder.
- Max 2-column layouts on desktop. Single column on mobile.
- Sticky header with phone number visible at all times on mobile.


# ============================================================
# MATRIX 3: INTERACTION & CSS EFFECTS
# ============================================================

## Required Interaction Standards

**Smooth Transitions:** All interactive elements feel weighted and intentional. Use `cubic-bezier(0.4, 0, 0.2, 1)` easing with 300-400ms durations.

**Card Hovers:** Service cards lift 6px on hover with a warm amber glow (`box-shadow: 0 20px 40px rgba(205, 133, 0, 0.15)`).

**Emergency CTA Button:** The primary "Call Now" button pulses subtly using a CSS keyframe animation — a slow, breathing glow effect in the brand amber. This is the most important interactive element on the site. It must feel urgent without being garish.

**Scroll Reveals:** Implement IntersectionObserver for `.reveal` class elements (fade-up on scroll, 0.8s duration).

**Mobile Sticky CTA Bar:** On mobile only, a fixed bottom bar with the phone number and a "Call Now" button. Always visible. Never hidden by content.

## Custom Utility Classes

Define in an inline `<style>` block at the top of each page:

```css
/* Brand Colors */
:root {
  --bg-primary: #1a1a18;
  --bg-secondary: #222220;
  --surface: #2a2a27;
  --border: #3a3a36;
  --accent-amber: #C8860A;
  --accent-amber-light: #E8A020;
  --accent-sand: #D4B483;
  --text-primary: #F0EDE8;
  --text-muted: #9A9590;
}

/* Emergency CTA Pulse */
@keyframes cta-pulse {
  0%, 100% { box-shadow: 0 0 0 0 rgba(200, 134, 10, 0.4); }
  50% { box-shadow: 0 0 0 12px rgba(200, 134, 10, 0); }
}
.cta-pulse { animation: cta-pulse 2.5s ease-in-out infinite; }

/* Card Lift */
.card-lift { transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1); }
.card-lift:hover { transform: translateY(-5px); box-shadow: 0 20px 40px rgba(200, 134, 10, 0.12); border-color: var(--accent-amber); }

/* Scroll Reveal */
.reveal { opacity: 0; transform: translateY(28px); transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1); }
.reveal.visible { opacity: 1; transform: translateY(0); }

/* Glassmorphism */
.glass { background: rgba(42, 42, 39, 0.7); backdrop-filter: blur(20px); border: 1px solid rgba(200, 134, 10, 0.15); }
```


# ============================================================
# MATRIX 4: DESIGN SYSTEM
# ============================================================

## Brand Vibe

**One-Line Description:** "The Midnight Foreman — Dark, punchy, real-photo-driven, built for the guy who needs it fixed NOW."

**Design Reference:** Leary Site Services (learysiteservices.ca) — built by Octopus Creative. This is the visual benchmark. Study it before building a single line of HTML. That site is what Tyson saw and said "I want that." Match the energy: massive condensed type, real job-site photography, bold accent colour splashes on key words, alternating dark/light sections, asymmetric image+text layouts, and a hero section that hits you in the chest.

This is not a tech company. This is not a corporate service firm. This is a guy who throws on his boots at midnight and drives out to a job site to keep an excavator running. The design must feel like that. Raw. Confident. No bullshit. The dark background with warm amber accents communicates expertise without pretension. It says: "I know what I'm doing, I have the part in stock, and I'm already on my way."

**The Leary Design Language (apply all of these):**
- Massive all-caps condensed headlines with the key phrase in the accent colour — not the whole headline, just the power word(s)
- Real photography, not stock. Dark overlays on hero images. Equipment, hands on fittings, shop interior.
- Alternating sections: dark background → light background → dark. Creates rhythm without being boring.
- Asymmetric 2-column layouts: big image on one side, punchy copy on the other. Never just centered text.
- Service cards with bold icon blocks in the accent colour, clean white card backgrounds on light sections
- Testimonials in a dark section with large quote marks and client names
- Sticky header with phone number always visible
- CTA buttons: solid fill, no rounded pill shapes — squared or slightly rounded corners only. Bold. Direct.

## Color Palette

| Role | Hex | Name | Usage |
|------|-----|------|-------|
| Background | #1A1A18 | Forge Black | Page background — dominant, never pure black |
| Alt Background | #222220 | Charcoal | Alternating sections for visual rhythm |
| Card/Surface | #2A2A27 | Dark Steel | Card backgrounds, glassmorphic panels |
| Border | #3A3A36 | Iron | Subtle dividers, card edges |
| Primary Accent | #C8860A | Terrastone Amber | Main CTAs, glowing borders, key icons — the brand colour |
| Secondary Accent | #D4B483 | Sand Yellow | Supporting highlights, secondary text accents |
| Emergency Red | #C0392B | Alert Red | Emergency/urgent CTAs only — use sparingly |
| Text Primary | #F0EDE8 | Off-White | Headlines, body text — never pure white |
| Text Muted | #9A9590 | Warm Grey | Secondary text, labels, captions |

**Colour Note:** Tyson specified "Rust Yellow, Sand Yellow" as brand colours. The Terrastone Amber (#C8860A) and Sand Yellow (#D4B483) are the direct translation of his intent into a professional, high-contrast palette that works on dark backgrounds. Do not use bright yellow — it reads as caution tape, not brand identity.

## Typography

| Element | Font | Weight | Size Range | Notes |
|---------|------|--------|-----------|-------|
| H1 | Barlow Condensed | 800 (ExtraBold) | 48px-72px | Uppercase, tight tracking. Industrial. Commanding. |
| H2 | Barlow Condensed | 700 (Bold) | 32px-42px | Uppercase or title case |
| H3 | Barlow | 600 (SemiBold) | 20px-24px | Title case |
| Body | Inter | 400 (Regular) | 16px-18px | line-height: 1.7. Readable at arm's length. |
| Label/Badge | Barlow | 600 (SemiBold) | 11px-13px | UPPERCASE, tracking-widest |
| CTA Button | Barlow Condensed | 700 (Bold) | 16px-20px | UPPERCASE |

**Google Fonts Import:**
```html
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@700;800&family=Barlow:wght@400;600&family=Inter:wght@400;500&display=swap" rel="stylesheet">
```

## Logo & Assets

- Primary logo: `/reference/assets/` — Tyson provided logos in the "Terrastone branding photos" Drive folder. Use the version that works on dark backgrounds (likely a light/white variant).
- If no suitable dark-background logo is available: use the business name in Barlow Condensed 800 with the amber accent on "Terrastone" and white on "Hydraulic Hose & Repair"
- Favicon: Use the Terrastone logo mark or a simple hydraulic fitting icon in amber
- Logo placement: Top-left in header, centered in footer
- Logo link: Always points to `index.html`


# ============================================================
# MATRIX 5: COPY POLICY & FRAMEWORKS
# ============================================================

## Copy Mode

**MODE: GENERATE**

Write all copy from scratch using the brand blueprint, deep research, onboarding form, and the frameworks below. The voice must be Tyson's — not a corporate agency's version of Tyson. See "Brand Voice" below for the exact calibration.

## The Copywriting Stack (All Active — Layer These Together)

### Layer 1: Jon Benson's Knife Twist (Direct Response VSL Framework)

This is the emotional engine of every page. The sequence is:

1. **Name the pain with surgical precision.** Not "equipment problems" — "Your excavator is sitting dead in the mud and every hour it's down is costing you money you haven't made yet."
2. **Twist the knife.** Quantify the cost of inaction. Make them feel the weight of doing nothing. "You called three shops. Two didn't answer. One told you they'd have to order the fitting. That's tomorrow. Your crew goes home today."
3. **Offer the lifeline.** Tyson is the answer. But earn it — don't pitch before the pain is undeniable.
4. **Paint the "after" state.** Vivid, specific, sensory. "Your machine is running again. Your crew is back on the job. You're back to making money instead of bleeding it."

**Apply this arc on every page, not just the homepage.** Every service description, every FAQ answer, every about section should move through some version of this sequence.

### Layer 2: Gary Halbert's A-Pile Mandate

Every headline must survive the mailbox sort. Ask: "If this was a piece of mail, would Tyson's customer open it or throw it in the trash pile?" If it reads like a generic business tagline, it fails. If it speaks directly to the one thing the customer is thinking right now, it passes.

Rules:
- Write to ONE person. The logger. The farmer. The gravel pit operator. Not "customers."
- Lead with the most painful problem OR the most compelling promise. Never both at once.
- The headline is a promise. The body copy is the proof.
- Every CTA is a specific next action, not a vague invitation. "Call Tyson Now — (604) 302-9525" beats "Contact Us."

### Layer 3: Digital Marketer's Transformation Framework (Before/After/Bridge)

Every page maps a transformation:

| State | Description |
|-------|-------------|
| **BEFORE (Have)** | Machine down. Hose blown. Fitting unknown. Shops closed. Crew standing around. |
| **BEFORE (Feel)** | Stressed. Frustrated. Losing money. Helpless. |
| **BEFORE (Average Day)** | Calling shops that don't answer. Waiting. Losing daylight. |
| **AFTER (Have)** | Machine running. Right fitting. Job done. |
| **AFTER (Feel)** | Relieved. Back in control. Confident Tyson has the stock. |
| **AFTER (Average Day)** | Drop off the hose, pick it up fixed, back to work. |
| **BRIDGE** | Terrastone. Large inventory. 24/7. Family-owned. Tyson answers. |

Use the "before" state to open sections. Use the "after" state to close them. The bridge is the CTA.

### Layer 4: StoryBrand (Donald Miller) — Tyson is Both Guide AND Hero

This is a nuanced application of StoryBrand. The customer is the primary hero — their machine is down, their day is ruined, their money is bleeding. Tyson is the guide who gives them the tool to win.

BUT — and this is the key — Tyson is also a hero in his own right. He's the guy who throws on his boots at midnight and drives out to a logging site in the dark to keep an excavator running. That's not a passive guide. That's someone who shows up when nobody else will. The copy must honour both.

**The dual positioning:**

**Tyson as Guide:**
- "I've been doing this for years. I have the fitting in stock. Call me."
- He removes the obstacle so the operator can get back to winning
- His expertise, inventory, and availability are the tools he hands the hero

**Tyson as Hero (the midnight callout):**
- "I'll drive out to your job site at 2 AM if that's what it takes."
- This is rare. Most shops don't do this. It's a story worth telling.
- Use it on the About page and in the hero section as a credibility moment
- Frame it as: "Most hydraulic shops are open 8-5. I'm available when your machine actually breaks down."

**The StoryBrand structure:**
- **Hero:** The logger/farmer/operator — machine down, crew idle, money bleeding
- **Problem:** External (blown hose), Internal (stress, helplessness), Philosophical (a working man shouldn't lose a day's pay because a shop won't answer the phone)
- **Guide:** Tyson — expert, stocked, available, personal
- **Hero-within-the-guide moment:** The midnight callout. The 2 AM drive. The hose made while you wait.
- **Plan:** Call → Bring the hose (or Tyson comes to you) → Back to work
- **Call to Action:** "Call (604) 302-9525"
- **Success:** Machine running, crew back on the job, money flowing
- **Failure (avoided):** Another day of downtime, another job lost to a competitor who was ready

**The copy balance:** Lead with the customer's problem. Resolve it with Tyson's solution. But let the midnight callout story breathe — it's the moment that separates Terrastone from every other shop in the valley.

## Brand Voice — Tyson Gordon, Terrastone

This is the most important section in this document. Get the voice wrong and the whole site fails.

**The calibration:** Imagine Tyson is texting a buddy who just called him about a blown hose. That's the voice. Direct. No fluff. Confident without being cocky. A little dry humour. Swears occasionally in person but keeps it clean in writing. Uses "yeah" and "no problem" and "give me a call." Does not use "leverage," "solutions," "optimize," or any word that sounds like it came from a marketing textbook.

**Voice Attributes:**
- Raw and conversational — like a guy who knows his stuff and doesn't need to prove it
- Short sentences. Periods. Not em-dashes.
- Use "we" not "I" — no first-person singular anywhere in copy. The business voice is "we/Terrastone," not "I."
- Specific over vague: "We have the fitting in stock" not "we carry a wide selection"
- Honest about limitations: "We're not the biggest shop in the valley, but we're probably the one who answers"
- Local and grounded: Fraser Valley references, farming/logging/gravel pit context
- Canadianisms used naturally: "give'r," "no problem," "yeah for sure"

**CTA Rule — Terrastone, not "Call Tyson":**
CTAs use "Call Terrastone" or "Call Us" — never "Call Tyson." Tyson is mentioned by name where appropriate (about page, bio, descriptive context) but the call-to-action voice is the business, not the individual. Example: "Call Terrastone: (604) 302-9525" not "Call Tyson: (604) 302-9525."

**Voice Test:** Read the copy out loud. If it sounds like something Terrastone would say to a customer, it passes. If it sounds like a brochure, rewrite it.

**Examples of ON-VOICE copy:**
- "Blown hose? Yeah, we've got the fitting. Bring it in."
- "We're here Monday to Friday, 8 to 5. After that, call us anyway."
- "We keep a big inventory. Chances are we have what you need on the shelf."
- "Family-owned means you deal with us directly, not a call centre."

**Examples of OFF-VOICE copy (never write this):**
- "We leverage our extensive inventory to provide seamless hydraulic solutions."
- "Our team of experts is dedicated to optimizing your equipment uptime."
- "Experience the Terrastone difference."

## Writing Rules (Non-Negotiable)

1. Conversational tone. Write like talking to one person across a workbench.
2. "You" and "your" — it's their story, not Tyson's.
3. Paragraphs: 3-4 lines MAX. No walls of text.
4. Every section has a clear purpose and (usually) a CTA.
5. Benefits first, features second. "You get back to work faster" before "we have 500 fittings in stock."
6. Strong, specific verbs. "Call Terrastone" not "reach out to our team."
7. Phone number appears as a `tel:` link EVERY time. No exceptions.
8. Address objections proactively (FAQ, trust signals, "I don't know what fitting I need" — that's fine, bring the hose).
9. No Lorem Ipsum. No filler. Every word earns its place.
10. Em-dashes: one per page maximum. Exclamation marks: one per section maximum.

## Banned Words & Phrases

Never use: unlock, elevate, delve, tapestry, nuance, robust, meticulously crafted, cutting-edge, game-changing, revolutionary, synergy, leverage, utilize, empower, seamless, holistic, ecosystem, furthermore, in conclusion, it's worth noting, solutions, optimize, streamline (when used as corporate-speak), best-in-class, thought leader, paradigm shift, disrupt.


# ============================================================
# MATRIX 6: SEO & SCHEMA STANDARDS
# ============================================================

## Per-Page SEO Requirements

Every page MUST include in `<head>`:

```html
<!-- Primary Meta -->
<title>[55-60 chars — focus keyword + location + compelling hook]</title>
<meta name="description" content="[120-160 chars — keyword + specific differentiator + CTA]">
<link rel="canonical" href="https://www.terrastoneltd.ca/[page-slug]">

<!-- Open Graph -->
<meta property="og:title" content="[Title variant]">
<meta property="og:description" content="[Same as meta desc]">
<meta property="og:image" content="[1200x630 — use shop photo from assets]">
<meta property="og:url" content="[Canonical URL]">
<meta property="og:type" content="website">

<!-- Twitter Card -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="[og:title]">
<meta name="twitter:description" content="[og:description]">
```

## Recommended Title Tags (Pre-Written)

| Page | Recommended Title Tag |
|------|----------------------|
| index.html | `24/7 Hydraulic Hose Repair — Fraser Valley \| Terrastone` |
| services.html | `Hydraulic Hose & Farm Equipment Repair \| Terrastone Deroche BC` |
| about.html | `About Tyson Gordon — Terrastone Hydraulic \| Deroche BC` |
| service-areas.html | `Serving Mission, Agassiz, Hope & the Fraser Valley \| Terrastone` |
| products.html | `Hydraulic Fittings & Hose Products \| Terrastone Deroche BC` |
| faq.html | `Hydraulic Hose FAQ — Terrastone \| Fraser Valley BC` |
| contact.html | `Contact Terrastone — (604) 302-9525 \| Deroche BC` |

## Schema Markup

Embed JSON-LD in every page's `<head>`. The LocalBusiness schema is the most important — it feeds Google Maps, voice search, and AI search engines.

**Required on ALL pages:**
```json
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Terrastone Hydraulic Hose & Repair LTD",
  "description": "Custom hydraulic hose manufacturing and repair, farm equipment repairs, Klondike oil distribution, and millwright services. Serving the Fraser Valley 24/7.",
  "url": "https://www.terrastoneltd.ca",
  "telephone": "+16043029525",
  "email": "tyson@terrastoneltd.com",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "41600 Dyke Rd",
    "addressLocality": "Deroche",
    "addressRegion": "BC",
    "postalCode": "V0M 1G0",
    "addressCountry": "CA"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 49.2167,
    "longitude": -121.9833
  },
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday"],
      "opens": "08:00",
      "closes": "17:00"
    }
  ],
  "areaServed": ["Mission", "Deroche", "Agassiz", "Harrison Hot Springs", "Hope", "Maple Ridge", "Chilliwack"],
  "priceRange": "$$",
  "image": "[shop photo URL]",
  "sameAs": ["https://www.facebook.com/Terrastonehydraulics/"]
}
```

**Additional schema by page type:**
| Page | Additional Schema |
|------|------------------|
| services.html | `Service`, `ItemList` |
| faq.html | `FAQPage` |
| contact.html | `ContactPage` |
| service-areas.html | `Service` with `areaServed` expanded |

## Yoast Compliance Checklist

- Focus keyphrase in: title tag, H1, first paragraph, meta description, URL slug
- Exactly one H1 per page
- H2/H3 in logical hierarchy (never skip levels)
- Internal links: 3-5 per page minimum
- Image alt text: descriptive, keyword-included where natural (e.g., `alt="hydraulic hose repair shop Deroche BC"`)
- Readability: Grade 8-9 level (Flesch 60-70) — this is a trades audience, not academics

## AI/GEO/AISO Optimization

For AI-powered search (ChatGPT, Perplexity, Google AI Overviews):
- Clear, factual opening paragraph that directly answers "who is Terrastone and what do they fix?"
- FAQ sections with concise, quotable answers (50-100 words per answer)
- Structured data parseable by AI crawlers
- Paragraphs under 4 lines for skimmability
- Named entities: mention "Fraser Valley," "Deroche," "Mission," "Agassiz," "Hope" naturally throughout


# ============================================================
# MATRIX 7: SHARED COMPONENTS
# ============================================================

## Header (All Pages)

```
[TERRASTONE LOGO]     [Home] [Services] [About] [Service Areas] [Contact]     [📞 (604) 302-9525]
```

- Logo: Top-left, links to index.html
- Nav links: Clean, no dropdowns needed at this stage
- CTA: Phone number as a `tel:` link in amber, always visible
- Mobile: Hamburger menu. Sticky header. Phone number always visible in header even on mobile.
- Active state: Current page nav link uses `--accent-amber` colour

## Footer (All Pages)

```
[TERRASTONE LOGO]

[Tagline: "Your 24/7 Hydraulic & Equipment Repair Shop — Fraser Valley, BC"]

[Services]          [Quick Links]        [Contact]
- Hydraulic Hoses   - Home               - (604) 302-9525
- Farm Equipment    - About              - tyson@terrastoneltd.com
- Oil Sales         - Service Areas      - 41600 Dyke Rd, Deroche BC
- Millwright        - FAQ                - [Google Maps Link]

[© 2026 Terrastone Hydraulic Hose & Repair LTD | All Rights Reserved]
[Privacy Policy] [Terms of Use]
[Facebook icon → https://www.facebook.com/Terrastonehydraulics/]
```

**Footer CTA Row (above footer columns):**
A dark amber-bordered section with: "Need a hose made? Call Tyson." + big tap-to-call button.

## Mobile Sticky CTA Bar

On mobile only (`md:hidden`), a fixed bottom bar:
```
[📞 Call Tyson Now — (604) 302-9525]
```
- Background: `--accent-amber`
- Text: Black, Barlow Condensed Bold, uppercase
- Height: 56px minimum (thumb tap target)
- z-index: 9999 (always on top)
- This is the most important mobile element on the entire site

## Mobile-First Mandate (Non-Negotiable)

The primary user of this site is a logger, farmer, or equipment operator on a phone, outdoors, possibly with one hand, under stress. Every design decision runs through this filter:

1. **Phone number tap target:** Minimum 56px height. Amber background. Visible within 2 seconds of landing.
2. **Hero section on mobile:** H1 must be readable at arm's length. Minimum 36px. No tiny subtext.
3. **Navigation on mobile:** Hamburger menu. Clean full-screen overlay. Phone number in the menu.
4. **Images on mobile:** Full-width. No side-by-side images on small screens — stack vertically.
5. **Service cards on mobile:** Single column. Full width. No horizontal scroll.
6. **Form fields on mobile:** Full width. Large tap targets. No tiny dropdowns.
7. **Footer on mobile:** Stacked. Phone number first. Map link second.
8. **Page weight:** Keep it fast. No lazy-loaded images above the fold. Static HTML is inherently fast — keep it that way.
9. **Test every page at 375px width** (iPhone SE — smallest common viewport) before marking complete.
10. **The site must look spectacular on mobile.** Not "acceptable" — spectacular. If the mobile version looks like an afterthought, the whole build fails.


# ============================================================
# MATRIX 8: PAGE-BY-PAGE COPY BRIEF
# ============================================================

## Page 1: index.html — Home

**SEO Title:** `24/7 Hydraulic Hose Repair — Fraser Valley | Terrastone`
**Meta Description:** `Blown hose? Terrastone has the fitting in stock. Custom hydraulic hose manufacturing, farm equipment repair, and 24/7 emergency service across the Fraser Valley. Call (604) 302-9525.`
**H1:** `Blown Hose? We've Got the Fitting. Call Tyson — 24/7.`

### Section Sequence:

**HERO** — Full viewport. Dark background with shop/equipment photo. H1 front and centre. Sub-headline: "Custom hydraulic hose manufacturing and repair. Farm equipment. Oil sales. Serving Mission to Hope — day or night." Two CTAs: Primary = `📞 Call (604) 302-9525` (amber, pulsing). Secondary = `Get a Free Quote` (outline).

**TRUST STRIP** — 5 trust badges in a horizontal row immediately below hero (before anything else):
1. 24/7 Emergency Availability
2. Large Inventory — Fittings In Stock
3. Family Owned & Operated
4. Mobile Service Available
5. Serving the Fraser Valley Since [Year]

**THE KNIFE TWIST** — This is the Jon Benson section. No header. Just copy. Something like:

> "Your machine is down. You've got a blown hose and a crew standing around watching the clock. You called two shops. One didn't answer. The other said they'd have to order the fitting — maybe tomorrow, maybe the day after.
>
> Meanwhile, your job isn't getting done. Your day is bleeding out.
>
> That's exactly why Terrastone exists."

Then transition: "I keep a large inventory of fittings on the shelf. Most of the time, I can make your hose while you wait. Bring it in, or call me and I'll tell you if I've got what you need before you even drive out here."

**SERVICES OVERVIEW** — 4 service cards (card-lift hover):
1. Hydraulic Hose Manufacturing & Repair
2. Farm Equipment Repairs
3. Klondike Oil Sales
4. Millwright & Gravel Pit Work

Each card: icon, title, 2-line description, "Learn More →" link to services.html

**THE TRANSFORMATION** — Before/After section. Two columns:
- LEFT (Before): Dark surface card. "Before Terrastone" — machine down, crew idle, shops not answering
- RIGHT (After): Amber-tinted card. "After One Call" — hose made, machine running, back to work

**BRANDS WE WORK WITH** — Logo strip: Pulsar Hydraulics, Klondike Oil, Greenline (as supplier reference). Simple, clean, no description needed.

**SERVICE AREA MAP TEASER** — "We serve Maple Ridge to Hope and everywhere in between." Simple text list of towns + link to service-areas.html. Optional: static map image.

**FINAL CTA** — Full-width dark amber section: "Ready to get your machine back up and running?" + `Call (604) 302-9525` + `Send a Message`

---

## Page 2: services.html — Services

**SEO Title:** `Hydraulic Hose & Farm Equipment Repair | Terrastone Deroche BC`
**Meta Description:** `Custom hydraulic hose manufacturing, farm equipment repairs, Klondike oil distribution, and millwright services. Large inventory. 24/7 available. Deroche BC.`
**H1:** `What We Fix. What We Make. What We Carry.`

### Section Sequence:

**INTRO** — 3-line paragraph. "Here's what Tyson and the team at Terrastone do. No fluff, no upselling — just the work we're good at and the parts we keep in stock."

**SERVICE 1: Hydraulic Hose Manufacturing & Repair**
- H2: `Custom Hydraulic Hoses — Made While You Wait`
- Knife twist: "You don't always know what size fitting you need. That's fine. Bring the hose. I'll figure it out."
- What's included: Custom hose manufacturing (Pulsar), all standard fittings in stock, on-site repair available, agricultural and heavy equipment
- CTA: `Call for Availability — (604) 302-9525`

**SERVICE 2: Farm Equipment Repairs**
- H2: `Farm Equipment Repairs — Barn or Field`
- Knife twist: "Planting season doesn't care about your broken tedder. Neither does harvest."
- What's included: Scrapers, rakes, tedders, ploughs, power harrows — barn repairs and mobile service
- Note: Mobile hose trailer available for emergency field calls (mentioned as available, not the focus)
- CTA: `Book a Repair`

**SERVICE 3: Klondike Oil Distribution**
- H2: `Klondike Oil — Pails, Drums, and Bulk`
- Short and factual. "Authorized Klondike Oil distributor. Stock pails on hand. Drums and bulk available to order."
- CTA: `Call for Pricing`

**SERVICE 4: Millwright & Gravel Pit Work**
- H2: `Millwright Services & Gravel Pit Work`
- Brief: "General millwright duties and gravel pit work. Call to discuss your specific project."
- CTA: `Get a Quote`

**PROCESS SECTION** — "How It Works" — 3 steps:
1. Call or text Tyson at (604) 302-9525
2. Bring in your hose or describe the job
3. Pick it up fixed — usually same day

---

## Page 3: about.html — About

**SEO Title:** `About Tyson Gordon — Terrastone Hydraulic | Deroche BC`
**Meta Description:** `Tyson Gordon is the owner and operator of Terrastone Hydraulic Hose & Repair in Deroche BC. Family-owned, 24/7 available, large inventory. Meet the guy who answers the phone.`
**H1:** `The Guy Who Actually Answers the Phone`

### Section Sequence:

**TYSON'S STORY** — StoryBrand guide positioning. Tyson is not the hero — he's the guide who helps the hero (the customer) win. But his story builds trust.

Copy direction: "I started Terrastone because I got tired of watching guys in the valley lose half a day waiting for a hose that should've taken an hour. I've got the equipment, I've got the inventory, and I'm here. That's it."

Keep it honest and grounded. He's not a 30-year veteran with a wall of certifications. He's a guy who knows his stuff, has the right parts, and shows up. That's the story.

**FAMILY-OWNED SECTION** — Brief. "When you call Terrastone, you're calling me. Not a call centre. Not a dispatcher. Me. If I can't answer right away, I'll call you back. That's the deal."

**THE INVENTORY ADVANTAGE** — "Most guys don't know the exact fitting they need. They just know the hose is blown. I keep a large inventory of fittings on the shelf so I can usually make your hose while you wait — no ordering, no waiting for a courier."

**PHOTO SECTION** — Shop photos, Tyson at work, equipment. Use assets from `/reference/assets/`. These are the most important trust-building elements on this page.

---

## Page 4: service-areas.html — Service Areas

**SEO Title:** `Serving Mission, Agassiz, Hope & the Fraser Valley | Terrastone`
**Meta Description:** `Terrastone serves the Fraser Valley from Maple Ridge to Hope — Mission, Deroche, Agassiz, Harrison, and surrounding areas. 24/7 hydraulic hose repair and farm equipment service.`
**H1:** `We Cover the Fraser Valley — Maple Ridge to Hope`

### Section Sequence:

**INTRO** — "Our shop is in Deroche, but our reach goes from Maple Ridge to Hope. If you're in the valley and you've got a blown hose or a broken machine, give me a call."

**SERVICE AREA CARDS** — One card per area with a brief note on what types of customers/equipment are common in that area:
- Mission & Mission East
- Dewdney & Deroche (home base)
- Agassiz & Harrison Hot Springs
- Hope & Surrounding Areas
- Maple Ridge (expanding coverage)

**MAP SECTION** — Static map image or embedded Google Maps showing the coverage area. Alt text: "Terrastone service area map — Fraser Valley BC from Maple Ridge to Hope"

**LOCAL SEO PARAGRAPHS** — One short paragraph per area with natural keyword usage. These are the GEO/AI fodder paragraphs. Example:

"**Mission, BC:** Serving Mission and Mission East for hydraulic hose repair, farm equipment service, and Klondike oil delivery. If you're in Mission and need a hose made fast, call (604) 302-9525."

Repeat for each area. Keep them short, factual, and specific.

---

## Page 5: products.html — Products

**SEO Title:** `Hydraulic Fittings & Hose Products | Terrastone Deroche BC`
**Meta Description:** `Terrastone carries a large inventory of hydraulic fittings, Pulsar hose, and Klondike oil products. Serving the Fraser Valley. Call (604) 302-9525 to check availability.`
**H1:** `What We Keep in Stock`

### Section Sequence:

**INTRO** — "I keep a large inventory of fittings and hose on hand. Most common sizes are on the shelf. If you're not sure what you need, bring the hose — I'll figure it out."

**PRODUCT CATEGORIES** — Clean, open layout (Tyson referenced Greenline's catalog style — open, not crowded):
1. Hydraulic Hose (Pulsar brand)
2. Hydraulic Fittings (standard sizes, most in stock)
3. Klondike Oil Products (pails, drums, bulk)
4. Agricultural Hose & Fittings

**GREENLINE REFERENCE NOTE** — "We source from Greenline Hose. For the full fitting catalog, visit [greenlinehose.com](https://www.greenlinehose.com). If you see what you need, call us to check availability."

**AVAILABILITY CTA** — "Not sure if we have your fitting? Call before you drive out." + `📞 (604) 302-9525`

---

## Page 6: faq.html — FAQ

**SEO Title:** `Hydraulic Hose FAQ — Terrastone | Fraser Valley BC`
**Meta Description:** `Common questions about hydraulic hose repair, fitting types, farm equipment service, and Terrastone's availability. Serving the Fraser Valley 24/7.`
**H1:** `Questions We Get All the Time`

### FAQ Questions (AI/GEO Optimized):

1. **I don't know what fitting I need. Can you still help?**
   "Yes. Bring the hose. That's all I need. I'll identify the fitting, make the hose, and you're back on the road. You don't need to know the spec — that's my job."

2. **Do you do emergency calls after hours?**
   "I'm available 24/7 for emergencies. Call (604) 302-9525. If I don't answer right away, leave a message or text me — I'll get back to you as fast as I can."

3. **How long does it take to make a hydraulic hose?**
   "Most standard hoses take 30-60 minutes once I have the hose in hand. If I have the fitting in stock (which I usually do), you can often wait for it."

4. **Do you come to the job site?**
   "Yes, for emergencies. I have a mobile setup for on-site work. Call to discuss — it depends on location and what the job requires."

5. **What areas do you serve?**
   "Our shop is in Deroche, BC. We serve Mission, Agassiz, Harrison, Hope, and surrounding areas. For the full coverage area, see our [Service Areas page](/service-areas.html)."

6. **Do you repair farm equipment?**
   "Yes. Scrapers, rakes, tedders, ploughs, power harrows — barn repairs and mobile. Call to discuss your specific equipment."

7. **Do you sell oil?**
   "Yes. We're an authorized Klondike Oil distributor. Pails in stock, drums and bulk available to order. Call for pricing."

8. **What brands of hose and fittings do you carry?**
   "We use Pulsar hydraulic hose and source fittings through Greenline. Large inventory on hand for most standard sizes."

9. **Do you work on excavators and logging equipment?**
   "Yes. Heavy equipment, logging, agricultural, gravel pit — if it has a hydraulic hose, I can fix it."

10. **How do I know if my hose needs replacing vs. repairing?**
    "If it's blown, it needs replacing. Hydraulic hoses aren't repaired — they're remade. Bring it in and I'll assess it."

---

## Page 7: contact.html — Contact

**SEO Title:** `Contact Terrastone — (604) 302-9525 | Deroche BC`
**Meta Description:** `Call, text, or email Tyson at Terrastone Hydraulic Hose & Repair. Shop at 41600 Dyke Rd, Deroche BC. Available 24/7 for emergencies.`
**H1:** `Get in Touch — Every Way That Works for You`

### Section Sequence:

**CONTACT METHODS** — Three large cards:
1. **Call or Text:** `(604) 302-9525` — `tel:` link. "Fastest way to reach me. Call or text anytime."
2. **Email:** `tyson@terrastoneltd.com` — `mailto:` link. "For quotes, questions, or non-urgent requests."
3. **Visit the Shop:** `41600 Dyke Rd, Deroche, BC V0M 1G0` — Google Maps link. "Mon-Fri 8am-5pm. After hours by arrangement."

**CONTACT FORM** — Simple. Name, Phone, Email, Message, Submit. Form action: `mailto:tyson@terrastoneltd.com` (or connect to whatever form handler is used at deployment).

**HOURS** — Clean table:
| Day | Hours |
|-----|-------|
| Monday - Friday | 8:00 AM - 5:00 PM |
| Saturday | By arrangement |
| Sunday | By arrangement |
| Emergency | 24/7 — Call (604) 302-9525 |

**MAP** — Embedded Google Maps or static map image. Address: 41600 Dyke Rd, Deroche, BC V0M 1G0.

**EMERGENCY NOTE** — Amber-bordered callout box: "For emergency hydraulic failures outside business hours — call (604) 302-9525. I'll do my best to get back to you as fast as possible."


# ============================================================
# MATRIX 9: IMAGE & ASSET PLACEHOLDERS
# ============================================================

## Available Assets (from /reference/assets/)

Tyson provided a Google Drive folder of logos and photos ("Terrastone branding photos"). These should be in `/reference/assets/`. Use them as follows:

- **Hero background (index.html):** Shop exterior or heavy equipment with hose — dramatic, dark, industrial
- **About page:** Tyson at work, close-up of hands on fittings, shop interior
- **Services page:** Equipment being repaired, hose manufacturing process
- **Products page:** Fittings organized on shelves, hose reels
- **Contact page:** Shop exterior with address visible if possible

## Image Placeholder Convention

When a specific asset isn't available, use:

```html
<!-- ***** IMAGE NEEDED: [Detailed description — subject, mood, aspect ratio]
     Suggested prompt for AI generation: "[Midjourney/DALL-E prompt]"
     Placeholder dimensions: [WxH] ***** -->
<div class="w-full h-[400px] bg-[#2A2A27] rounded-xl flex items-center justify-center border border-[#3A3A36]">
  <span class="text-[#9A9590] text-sm font-medium">[Image: Description]</span>
</div>
```

## Hero Image Direction

The hero background should feel like: standing at the edge of a job site at dusk, heavy equipment in the background, a hydraulic hose in the foreground. Dark. Industrial. Real. NOT stock-photo-generic. If using a generated image, the prompt should include: "dark industrial photography, hydraulic hose fittings, heavy equipment, Fraser Valley BC, dusk lighting, photorealistic, no people."


# ============================================================
# MATRIX 10: CLIENT-SPECIFIC NOTES
# ============================================================

## Reference Files

Claude MUST read ALL files in `/reference/` before generating the execution plan:

1. `/reference/deep-research.md` — Full SEO audit, competitor analysis, keyword strategy, customer avatars
2. `/reference/client-notes.md` — Meeting transcript summary, email thread summary, key client quotes
3. `/reference/assets/` — Tyson's logos and photos

## Client-Specific Rules

- Always use "Terrastone" not "Terrastone Hydraulic" in casual references (Tyson uses the short form)
- Phone number format: `(604) 302-9525` in display, `+16043029525` in schema/tel: links
- Address: `41600 Dyke Rd, Deroche, BC V0M 1G0` — use exactly this format
- **DO NOT feature the mobile hose trailer prominently.** Tyson specifically said he doesn't want it to be the focus at this time. Mention it once in services as an available option, nothing more.
- Domain: `terrastoneltd.ca` — keep this unless Rob advises otherwise
- Greenline Hose: Reference as a supplier/source, not a competitor. Link to their catalog as a resource.
- Klondike Oil: Tyson is an authorized distributor. This is a revenue stream, not a side note.
- **Tone check:** Before finalizing any section of copy, ask: "Would Tyson actually say this to a customer?" If no, rewrite it.

## Third-Party Integrations

- **Google Maps:** Embed on contact.html. Address: 41600 Dyke Rd, Deroche, BC V0M 1G0
- **Google Analytics:** Include GA4 script tag placeholder in `<head>` of all pages (Rob will add the tracking ID)
- **Facebook:** Link to https://www.facebook.com/Terrastonehydraulics/ in footer social icons
- **Contact Form:** Use a simple `mailto:` form for now. Rob will connect to CrewRM form handler at deployment.
- **Google Business Profile:** Rob to reconfigure separately — not a website deliverable but note in handoff

## Inventory Note (For Rob — Not for Claude to Solve)

Tyson mentioned inventory management as a pain point on the discovery call. Rob has parts management experience and will consult on a solution separately. This is NOT a website deliverable. Do not build any inventory management features into the site. A simple "call to check availability" CTA is sufficient.

## Design Two Options (Rob's Request)

Rob wants to see **two distinct design directions** for the homepage before committing to one. Build both as separate files:

- **Option A: `index-option-a.html`** — Dark industrial (the primary direction defined in this document). Forge Black background, amber accents, Barlow Condensed headlines. Bold and direct.
- **Option B: `index-option-b.html`** — Lighter industrial. Off-white/warm cream background with dark charcoal type and rust amber accents. Still trades-authentic but more approachable. Think: a well-organized shop with good lighting vs. a dramatic nighttime job site.

Present both to Rob and Tyson for selection. Build the remaining 6 pages in the chosen direction.


# ============================================================
# FIRST INSTRUCTION TO CLAUDE
# ============================================================

# When you open this project, your first task is:
#
# 1. Read this CLAUDE.md completely (you're doing that now)
# 2. Read ALL files in /reference/ — deep-research.md, client-notes.md, and review assets/
# 3. Confirm your understanding by outputting a brief EXECUTION-PLAN.md:
#    - Confirmed sitemap (7 pages + 2 homepage options)
#    - Design system summary (colours, fonts, vibe)
#    - Copy strategy per page (headline angle, knife-twist hook, CTA)
#    - List of any assumptions you're making
#    - Any questions that would materially change the output (keep to 3 max)
#
# 4. Wait for Rob's approval of the execution plan before building.
#
# 5. Build in this order:
#    a. index-option-a.html (primary dark direction)
#    b. index-option-b.html (lighter direction)
#    c. Pause — send both to Rob for direction selection
#    d. services.html
#    e. about.html
#    f. service-areas.html
#    g. products.html
#    h. faq.html
#    i. contact.html
#
# 6. After index-option-a.html and index-option-b.html are built:
#    - Share with Rob: "Here are your two homepage directions. Which one feels right for Tyson?"
#    - Do NOT build remaining pages until direction is confirmed.
#
# 7. Review gates:
#    - After homepage approval: build services.html + about.html, pause for review
#    - After approval: complete remaining pages
#    - Final review: all 7 pages complete, consistent design system, all CTAs correct
#
# 8. Handoff checklist (confirm before marking complete):
#    - All phone numbers are tel: links
#    - All pages have correct meta tags and schema
#    - Mobile sticky CTA bar is present on all pages
#    - No Lorem Ipsum anywhere
#    - All images have descriptive alt text
#    - Internal links are consistent across all pages
#    - Header and footer are identical across all pages
#    - Google Analytics placeholder is in <head> of all pages
