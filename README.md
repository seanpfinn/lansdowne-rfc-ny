# Lansdowne RFC New York: redesign proposal

[![Lansdowne RFC social preview: the three castle floodlights from the crest switch on over a night pitch, fifteen jerseys run into formation, and Irish roots, open to all lands](og/og-preview.gif)](og/og-video.mp4)

<sub>Social preview video, 1200×630 at 60 fps. Click for the full-quality mp4.</sub>

A single-file concept homepage for **lansdownerfcny.com**, the site of Lansdowne Rugby Football Club New York (Lansdowne Rugby Football Club, Inc., a 501(c)(3) at 276 E 238 St, Bronx, NY 10470). It replaces the current WordPress build, a ThemeREX sports theme with Slider Revolution.

## Concept

**Three castles, lit.** The crest carries Dublin's three flaming castles, and the club trains at night under floodlights on Randall's Island. So the page's set piece is a floodlit night pitch whose light towers are the crest's castles. When it scrolls into view the three castle lights switch on one by one, and fifteen jerseys run into formation. It's built on the club's own line, "Open to All": tap any number, or say what you've got (big, tall, fast, never stop running…), to see what that position does and who it suits. The 7 is "our head coach's old position" and the wings are "Johnny Triangles' position for 16 years."

**Page order:** night-training photo hero with the latest result → proof band → the club (story, photos, a touchline timeline from 1993 to 2026) → the Lansdowne week (Tue / Thu / Sat / After) → fall fixtures scoreboard → player voices + new head coach → Johnny Triangles Tournament (photos in pizza-slice triangles) → youth → find your number → join → sponsors → FAQ → footer.

**Carried over from the live brand:** the crest (redrawn as SVG from the live `Lansdowne.png`), the black-and-amber palette (`#FEA917` is the site's UI color, darkened to `#7A4B00` for text on light), Teko display caps (the site's heading face) and Poppins body (the site's text face), the red, gold and black hoops of the club kit (a band over the proof strip), plus the club's own photos and phrases ("Irish by Heritage. Open to All.", "the bhoys").

## Audit summary (live site, December 2026)

1. **The theme's demo content is still live.** "Our Team" lists a stock roster of American-football players (*Justin Lewis, Quarterback*; *Andrew Smith, Offensive Line*) and three stock "Trainers"; `/shop/` sells demo football helmets and shoes; header social icons link to **ThemeREX's** X and Facebook; footer menus point to template pages (`/blog-chess-2-columns/`, `/events-list/`, `/our-school/`); the footer reads "ThemeREX © 2026"; the contact page shows the placeholder phone **"800 123 45 67"** (it dials a different number). → Remove the demo content and show only real club info.
2. **Not set up for search or sharing.** No meta description and no `og:image` on the homepage; `og:type` is "article"; the homepage `og:description` is scraped body text with **raw CSS** in it (`@media (max-width: 768px) { .button-container …`); the schedule's description is empty; there's no structured data; there are 3 H1s on the homepage. → Full meta, an OG video and image, icons, one JSON-LD graph (SportsOrganization, SportsTeam, FAQPage).
3. **Zoom is blocked on phones.** `maximum-scale=1` in the viewport stops pinch-zoom (WCAG 1.4.4). 41 of 50 homepage images have no alt text. → This build passes axe at 0 violations on phones; on desktop the only flag is a FAQ row passing under the sticky header mid-scan (a scan-position artifact).
4. **Results never got posted.** The fall schedule (Aug 29–Oct 24) shows only the 59–7 opener; the five later matches still show kickoff times, and every venue is "N/A". The Kevin Morgan post (Aug 15) says the fall schedule is "coming shortly." → A scoreboard that shows results and home/away, plus a posting routine.
5. **Three versions of the tagline and mixed facts.** "Irish Roots. All Welcome." / "Irish by Heritage. Open to All." / "Irish Roots. Open to All."; youth ages 4–17 here vs 3–17 on lansdowneyouth.com; "501(c)" vs "501(c)3"; three different emails (`lansdownerfcny@`, `lansdownerfc@` for Zelle, `info@newlogical.com` for sponsor logos). → Pick one of each.
6. **Old or empty pages linked from the homepage.** The newsletter box promises "tickets to upcoming matches"; the contact page "Drop a Line" has no form; the homepage news is dated 2024 apart from one post; posts are filed under "Uncategorized"; "has grown of over 100 young ruggers" is a typo.
7. **Join is a buried Google Form embed** with no "what happens next." → A three-step "Come to a Tuesday" path, plus a position finder for people who've never played.

## What's in the redesign

- Hero with the club's night-training photo, "Irish roots. *Open to all.*" and a latest-result card (59–7 v Gotham Knights) with training times.
- Proof band: 1993 · Div. 3 champions 2019 · 5 Boroughs Cup 2021 · 100+ youth · 15s & 7s.
- Club story, two photos, and a touchline timeline (snap-scrolls on phones).
- The Lansdowne week: Tue / Thu training, Saturday match day, the post-match at Tavern on McLean.
- Fixtures scoreboard for fall 2026, with a "Won 59–7" badge and "Result to come" for matches whose results aren't posted.
- Player quotes in an accessible carousel (pause button, `aria-live` only when paused) next to the Kevin Morgan announcement.
- Johnny Triangles: John's story in brief, the three cups, the $40 gameday donation, and a link to sponsor or donate on Zeffy.
- Youth card linking to lansdowneyouth.com.
- **Find your number:** HTML buttons over an SVG pitch (`aria-pressed`, 44px targets), "I'm…" chips in a `fieldset`, an `aria-live` readout with its height reserved for the tallest of the 15 states, so nothing below moves.
- Join steps (Google Form, Randall's Island 7 PM, reserve matches), sponsor logos + deck PDF, 6-question FAQ, footer with the mailing address.
- **Mobile tab bar** (≤980px): crest · Week · Fixtures · Positions · **Come train** pill, with scroll-spy. It rises after load and stays visible through the footer.

## Spacing, type & performance

- Spacing tokens 8/12/16/24/32/48/64px; section padding `clamp(64px,9vw,112px)`; `--lh-body:1.65`, `--track-label:.12em`.
- Fonts: Teko 500/600 (display, display sizes only), Poppins 400–700 (body), Literata 600 + italic 600 (accents: a sturdy, low-contrast serif with a true italic, no hairlines).
- One `backdrop-filter` (sticky header), one rAF scroll handler using `getBoundingClientRect()` (reveals, pitch beat, scroll-spy), no blend modes.
- Load sequence: header → headline lines rise → lede/CTAs → result card springs in → tab bar rises. Gated on `load` + `fonts.ready` + 250ms with a 4s fallback; reduced motion shows the final state.
- Verified at 1440/390/360: no horizontal overflow, no console errors, no targets under 24px, the tab bar visible at every scroll position with and without reduced motion, one scroll-spy item per mapped section, menu focus and Escape OK, skip link first, finder readout height constant across all 15 positions.

## Notes before launch

- **Crest** is redrawn as SVG from a 300px PNG. Replace it with the club's master vector (`<symbol id="crest">`, `logo.svg`, `favicon.svg`, icons).
- **Photos** are hotlinked from the current WordPress media library. Move them to the new host at launch and confirm rights.
- **OG video** uses the floodlit-pitch set piece, not the hero photo: the club's photos couldn't be pulled into the build environment. Re-cut with the hero photo once the image files are available.
- **No invented claims.** Every fact comes from the live site or lansdowneyouth.com. Confirm: results for Sep 19–Oct 24; Saturday kickoffs (set to "usually 1 PM"); whether training runs year-round; youth ages (4–17 vs 3–17); the Zeffy page is for the 2026 tournament, so update it for the next one; the phone number (the site shows a placeholder, so none is published here); sponsor names (alt text uses the logo file names: Murphy's, Tavern on McLean, Jerrick, Capstone, Reidy).
- Position descriptions are general rugby guidance written for newcomers.

## Files

`index.html` · `logo.svg` · `favicon.svg` · `apple-touch-icon.png` · `icon-192.png` · `icon-512.png` · `site.webmanifest` · `og/og-video.mp4` · `og/og-image.jpg` · `og/og-preview.gif` · `og/og-video.html`

## Social preview & metadata

Live: https://lansdowne-rfc-ny.vercel.app

`og:url` and the canonical point at the deploy URL until launch, so Facebook and LinkedIn show this preview instead of re-scraping the old site. **At launch, find-and-replace the deploy URL with the real domain** in `index.html`, then run it through the Facebook Sharing Debugger.
