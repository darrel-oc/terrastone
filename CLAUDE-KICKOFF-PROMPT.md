# Terrastone Website — Claude Code Kickoff Prompt

Copy and paste the following into your Claude Code session after opening the project folder.

---

## Opening Prompt (paste this first)

```
Read the CLAUDE.md file completely before doing anything else.

Then read all files in the /reference/ folder in this order:
1. client-notes.md
2. deep-research.md
3. Any files in Client Communications/

This is an EXPRESS tier project. All research is provided. You do not need to ask discovery questions.

Once you have read everything, generate an EXECUTION-PLAN.md with:
- Confirmed sitemap (7 pages)
- Section-by-section outline for each page
- Avatar priority for each page
- Any assumptions you are making (flag each one)
- Confirmation that you understand the two-phase build (HTML prototype → CrewRM page builder)

Wait for Rob's approval of the EXECUTION-PLAN.md before building anything.
```

---

## After Approving the Execution Plan (paste this to start the build)

```
Execution plan approved. Begin the build.

Start with:
1. index.html (Home page)
2. services.html (Services page)

Build both completely — full copy, full design, full SEO, full schema markup, full designer handoff comment block at the top.

Pause after these two pages and show me a summary of:
- What you built
- Any assumptions you flagged
- Any questions before continuing

Do not build the remaining 5 pages until I approve these two.
```

---

## Design Direction Reminder (for Claude)

- Reference site Tyson loved: **Leary Site Services** (learysiteservices.ca) — bold, dark, punchy, visual, trades industry
- Visual style: Dark industrial. Heavy equipment energy. Not luxury. Not corporate. Just damn good.
- Mobile is not an afterthought. It must look spectacular at 375px. Tyson's customers are calling from a muddy iPhone in a field.
- Tyson is both the **hero** (he's the guy who shows up at midnight) AND the **guide** (he gives the operator the tool to win). The copy must honour both.
- Copywriting frameworks in order: Jon Benson knife-twist → Gary Halbert A-pile → Digital Marketer transformation arc → StoryBrand positioning
- Two design concepts requested: build **Concept A** and **Concept B** as separate index files (`index-concept-a.html` and `index-concept-b.html`) for the Home page only. Rob will pick one direction, then all remaining pages follow that concept.

---

## Two Design Concepts Required

Rob wants to see **two distinct design directions** for the Home page before committing to a full build.

**Concept A — Dark Industrial Grit**
- Near-black background (#0D0D0D or similar)
- High-contrast orange or amber accent (#E8820C or similar)
- Heavy, condensed display font (e.g., Barlow Condensed Bold, Bebas Neue, or similar)
- Real photography as full-bleed section backgrounds with dark overlays
- Minimal decorative elements — the photography does the heavy lifting
- Feels like a Caterpillar or Husqvarna brand site

**Concept B — Dark Slate with Steel Blue**
- Deep charcoal/slate background (#1A2332 or similar)
- Steel blue or electric blue accent (#2E7FD9 or similar)
- Clean, modern sans-serif (e.g., DM Sans, Outfit, or similar — NOT Inter)
- Geometric section dividers, subtle texture overlays
- More polished and "agency-built" feel while still being rugged
- Feels like a premium trades company that also has their shit together digitally

Both concepts must include:
- Full hero section with headline, subhead, and primary CTA
- Pain point / problem section (the knife-twist)
- Services overview (3-4 cards)
- Trust bar (years in business, service area, 24/7 badge)
- One testimonial or social proof element (placeholder if needed)
- Sticky mobile CTA bar (click-to-call)

---

## Sheila / Designer Notes

After Claude Code delivers the HTML files, the designer's job is:

1. Open each HTML file and read the **Designer Handoff comment block** at the top
2. Rebuild each page in **CrewRM's page builder** section by section
3. Every `<!-- SECTION: Name -->` comment = one Section in the HL page builder
4. Replace all `<!-- HL FORM: ... -->` placeholders with native CrewRM forms
5. Paste all JSON-LD schema blocks into **Page Settings > Header Tracking Code** in HL
6. Any `<!-- HL CUSTOM HTML: ... -->` blocks require a Custom HTML element in the page builder
7. Match fonts exactly (Google Fonts — names are listed in the handoff block)
8. Match hex colours exactly (listed in the handoff block)

**Domain:** terrastoneltd.ca (transferring from Wix — confirm with Rob before going live)
**Hosting:** CrewRM sub-account (already set up)
**Google Workspace:** Rob to set up tyson@terrastoneltd.ca via CAG Google Partner account

---

## Outstanding Items Before Launch

- [ ] Confirm domain transfer from Wix to CrewRM with Tyson
- [ ] Set up Google Workspace email (tyson@terrastoneltd.ca) via CAG Google Partner account
- [ ] Confirm Greenline pricing integration approach (direct link vs. embedded iframe vs. custom page)
- [ ] Get Tyson to provide 2-3 customer testimonials (Sheila to request)
- [ ] Confirm service area map boundaries for the Service Areas page
- [ ] Set up Google Business Profile optimization (separate task — flag for Sheila)
- [ ] Confirm whether Tyson wants a blog/resources section in Phase 1 or Phase 2

---

*Prepared by Alfred (Rob's AI Twin) | Canadian AI Guy | rob@canadianaiguy.ca*
*Project kicked off: March 8, 2026*
