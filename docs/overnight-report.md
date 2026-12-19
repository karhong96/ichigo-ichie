# Overnight report: accessibility, performance and research

Branch: `claude/overnight-audit` · Date: 19 December 2026 · Only `index.html` and this report were changed. No photos were added.

> **Note on the name.** The brief called the site "Ichigo Ichie (一期一会)", but `main` was renamed to **"Scenery of Japan" (日本の風景)** earlier the same day (pull request #1). I tested and fixed the site as it is on `main` and didn't change the name back.

## 1. Summary in 5 lines

1. Both modes passed an automated accessibility check (axe) with **zero problems** at 1280 px and on an iPhone 13, in light and dark mode, after 7 small fixes.
2. Fixes: chapter dates and mood counts were too faint, cover text was hard to read over bright skies, some buttons were too small to tap, and screen readers were missing dates, a main area and photo announcements.
3. Keyboard use already worked well: every control can be reached, focus is visible, and the full-screen viewer keeps focus inside and returns it when closed.
4. Public mode with 40 photos shows its first content in about 0.2 to 0.3 s locally and loads about 1.0 MB at first (1.7 MB on a phone). Nothing downloads twice, and lazy loading and image sizes work. The public site no longer downloads an unneeded 45 KB library.
5. The research suggests 8 ideas (top 3: load the cover sooner, offer smaller WebP/AVIF images, and give each photo its own share preview) and 14 domain names (availability not checked).

## 2. Fixes made (one commit each, in order)

| # | What changed | Why | Commit |
|---|---|---|---|
| 1 | In light mode, the orange chapter dates ("'25 11 1 – 11 2") are now a deeper burnt orange. Screen readers now also hear the dates in words, such as "Sat, Nov 1, 2025 to Sun, Nov 2, 2025". | The dates measured 2.25:1 against the page, and small text needs 4.5:1. They now measure 4.65:1. Screen readers skipped them completely before. Dark mode keeps the bright orange (7.5:1). The LED replay display, the photo stamps and the map route are unchanged. | `21804e2` Make chapter dates readable for everyone |
| 2 | The faded photo count on the highlighted mood button ("All **40**") is slightly less faded. | It was 4.38:1 in dark mode, just under the minimum. It is now 6:1 in dark mode and 7:1 in light mode. | `ae1dfce` Make the photo counts on the chosen mood readable in dark mode |
| 3 | The page sections are wrapped in a "main" area. The heading "Where each photo was taken" is also kept for screen readers in your own atlas, where it is still not shown on screen. | Screen reader users can now jump straight past the cover to the content. Their heading list no longer jumps from the title straight to a photo name. There is no visible change. | `da9b5c5` Give screen readers a main area and a tidy heading outline |
| 4 | The mood buttons, "Order: by colour", "See all N photos" and the duplicate-review buttons went from 40 to 44 pixels tall. | 44 px is the usual minimum size for a comfortable fingertip target. Every other button already met it. | `c712a69` Make the smaller buttons easier to tap |
| 5 | The dark shading on the cover reaches a little higher, and the top shading is a little deeper. The caption and the photo count are slightly less faded, and the caption has a tighter shadow. | Over a bright sky on a phone, the white title measured about 2.6:1 and the introduction about 4:1. Over a worst-case bright test sky, the title, introduction and count now measure 6.8 to 7.8:1. On a normal photo they measure 9 to 12:1. | `9144c45` Keep the cover text readable over bright photos |
| 6 | The trip replay slider now reads out "Day 3, Mon, Nov 3, 2025" instead of a bare "3". In the full-screen viewer, moving to another photo now announces the place and position, for example "Kiyomizu-dera, photo 2 of 40". | Screen reader users didn't know which day or which photo they were on. There is no visible change. | `5b8c1d6` Tell screen reader users which day and which photo they are on |
| 7 | exifr, the library that reads GPS and dates from your camera files, now loads only in your own atlas and never on the public site. | It came from jsDelivr on every visit and held up the page's own script while it downloaded. Visitors never import photos, so it was wasted. Tested: a GPS-tagged JPEG still imports with its place and date. If the CDN is down, the import still works, just without GPS, which is the same as before. | `dbb41ff` Stop the public site downloading the photo-reading library |

After each fix I copied the page into a test folder and re-ran the relevant checks. At the end I re-ran the full set in all 8 combinations (2 modes × desktop/phone × light/dark).

## 3. Issues found but not fixed (with suggestions)

These need a decision from you, or are design choices rather than clear bugs.

1. **The map pins and colour-wheel dots can't be used with a keyboard or screen reader.** They respond only to a mouse or a tap. The photo grid and the chapters give the same photos in an accessible way, so nothing is lost completely. *Suggestion:* add a short screen-reader-only note near the map ("Every photo on the map is also in the grid below"). A larger option is to make each pin a focusable button. Medium effort.
2. **On phones (600 px wide or less), the full-screen viewer hides its ‹ › buttons, so you swipe instead.** With VoiceOver on, swipes are taken over by VoiceOver, so a blind visitor on an iPhone can't move to the next photo. They have to close the viewer and pick another. *Suggestion:* show small ‹ › buttons on phones too, or keep them for screen readers only. This changes the look, so I left it to you.
3. **The small caption at the top of the cover** (place and month) relies on its shadow. Over a nearly white sky the text itself measures about 3:1. It is readable in the screenshots, but it doesn't strictly pass. *Suggestion:* a faint dark "pill" behind it, or pick a cover whose top isn't pure white.
4. **When your own atlas has a cover photo, its cover caption has the same issue.** It uses the same fix as item 3.
5. **The caption and chapter-note boxes show focus with a solid border instead of an outline.** It is visible (dashed grey changes to solid dark), but it is subtler than the outline on every other control. *Suggestion:* use the same 2 px outline for consistency.
6. **The import progress line is a "live region".** It is announced to screen readers, and during a 4,000-photo import it changes every file. Screen readers usually skip rapid updates, but it could be chatty. *Suggestion:* update it every few seconds instead.
7. **A "Skip to the photos" link.** In public mode a keyboard user tabs through about 40 chapter photos before reaching the map. Screen reader users can jump by landmark (fixed above), but sighted keyboard users can't. *Suggestion:* a skip link that only appears when focused. Small effort.
8. **Selected and focused grid tiles look the same** (both a 2 px dark outline). This is a taste choice.
9. **The site name.** As noted at the top, `main` now says "Scenery of Japan", while the repository and address still say "ichigo-ichie". Check that this is what you want before buying a domain.

## 4. Performance numbers

These were measured with Chromium on a local server, so there was no real network delay; real-world times will be longer. The test gallery was 40 generated JPEGs (thumb 400 px ≈ 16 KB, mid 800 px ≈ 40 KB, full 1600 px ≈ 225 KB each). The web fonts are real (loaded from Google Fonts).

**Public mode, 40 photos**

| | Desktop 1280 px | iPhone 13 |
|---|---|---|
| First content on screen | 0.22 s (0.2 to 0.5 s from run to run) | 0.31 s |
| Cover photo (the largest element) on screen | 0.42 s | 0.46 s |
| Downloaded at first (top of the page) | 1.0 MB | 1.7 MB |
| Downloaded after scrolling the whole page | 1.5 MB, 60 requests | 4.0 MB, 84 requests |
| Files downloaded twice | none | none |
| Main thread blocked (4× slower CPU) | n/a | 0.26 s in total |

- **Lazy loading works.** Only about 13 thumbnails and 4 mid-size images load at first; the rest arrive as you scroll.
- **Image sizes work.** The grid picks 400 px or 800 px versions, and the chapter photos pick 800 px or 1600 px depending on the screen. The phone uses more because its screen is sharper (3× pixels).
- **Before fix 7**, the public site also downloaded exifr (45 KB) from a third-party server on every visit.
- **The biggest remaining item is Google Fonts: about 340 KB** across 9 files, because M PLUS 2 includes Japanese characters in four weights. The font stylesheet alone is 147 KB, and it delays the first paint.
- **The cover is found late.** The page has to download `photos.json` before it knows which photo is the cover, so the cover can't start downloading at the very beginning.

**Owner mode, 12 painted samples**

- First content on screen: 0.27 to 0.30 s.
- Downloads: 376 KB in total (the page, the fonts and exifr), with no photos.
- Painting the 12 samples blocks the page for about 0.15 s on a fast computer and about 0.55 s with a 4× slower CPU (like a mid-range phone). Only you see this, and only until your own photos are added.

**Performance suggestions (not done)**

- **Fonts:** load only the weights you use, or self-host a cut-down version of M PLUS 2. This saves the most.
- **Cover:** have the export also write the cover's file name into `index.html` (a `<link rel="preload">`), so it starts downloading straight away.
- **Image formats:** offer WebP or AVIF versions alongside the JPEGs. See idea 3 below.

## 5. Research findings, ideas and domain names

*Method: web searches, done by a research helper. A few pages (web.dev, Apple) couldn't be opened directly, so those points rest on search summaries or press coverage. Every link below appeared in the searches.*

### What admired sites do well

**Storytelling**
- **The photos sit inside the story.** NYT's "Snow Fall" placed its pictures and media inside the flow of the text, so readers never felt they were taking a detour. The writing came first and the design was built around it. Critics warn that too many effects can bury the story. ([Poynter](https://poynter.org/?p=198970), [Poynter essay](https://www.poynter.org/?p=265825), [journalism.co.uk](https://www.journalism.co.uk/snow-fall-marrying-long-form-narrative-with-captivating-visuals/))
- **One stop at a time.** NYT "52 Places" gave each stop a small map, a short write-up and one strong photo. ([Loop Insight](https://www.loopinsight.com/2016/01/12/52-places-to-go-in-2016/), [Storybench](https://www.storybench.org/?p=9725))
- **Maps that follow the story.** These maps move as you scroll and guide your eye. ([FlowingData](https://flowingdata.com/?p=43393), [Stamen](https://stamen.com/denise-lu-telling-stories-with-maps/))
- **Stories, not archives.** National Geographic's "Into the Amazon" borrows the look of the print magazine ([Gladeye](https://www.gladeye.com/work/into-the-amazon)). Magnum organises its site around photo stories rather than a plain archive ([Magnum](https://www.magnumphotos.com/newsroom/welcome-magnums-new-site/)).

**Image presentation**
- **The work comes first, with a short line of context on each photo.** ([Colorlib](https://colorlib.com/wp/photography-websites/), [ExpertPhotography](https://expertphotography.com/photography-portfolio-websites))
- **Apple's "Shot on iPhone"** credits every image with a simple line, such as "Name, Place". ([MacRumors](https://www.macrumors.com/2021/01/19/apple-highlights-shot-on-iphone-12-photos), [Project MUSE](https://muse.jhu.edu/article/797069/figure/fig03))
- **Magnum** keeps its pages mostly black and white so the photos stand out. ([Eye Magazine](https://www.eyemagazine.com/feature/article/magnum-photos))
- **Leica's LFI.Gallery** has editors pick photos daily and names a "Picture of the Week": a small, chosen highlight as a way in. ([Leica](https://leica-camera.com/en-GB/leica-fotografie-international-gallery))

**Navigation**
- **Clear sections and several ways in:** by genre, by camera, or through editors' picks. ([NYU review of Magnum](https://wp.nyu.edu/photographymagnumvii2016/category/writing-assignments/magnum-website-response), [Leica](https://leica-camera.com/en-GB/leica-fotografie-international-gallery))
- **Maps and scrolling stories are now designed for phones first.** ([Cartographic Perspectives](https://cartographicperspectives.org/index.php/journal/article/download/2039/2571/14852))

**Sharing**
- **Every shared Apple photo says who took it and where**, which helped the campaign spread. ([MacRumors](https://www.macrumors.com/2021/01/19/apple-highlights-shot-on-iphone-12-photos))
- **NYT turned "52 Places" into a scrolling social-media thread.** ([Thread Reader](https://threadreaderapp.com/scrolly/1480653352971218944))

**Performance**
- **Load the main image first.** Mark it "high priority" and never lazy-load it; on one site this showed the main image 0.7 s sooner. ([web.dev](https://web.dev/fetch-priority), [Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/performance/optimize-image-priority), [Addy Osmani](https://addyosmani.com/blog/fetch-priority/))
- **Use smaller file formats.** AVIF or WebP can be half the size of JPEG; keep JPEG as the fallback. ([web.dev](https://web.dev/learn/performance/image-performance), [Lighthouse](https://developer.chrome.com/docs/lighthouse/performance/uses-webp-images))
- **Show a colour placeholder while each photo loads.** ([Uploadcare](https://uploadcare.com/blog/blurhash-images/))

**What this site already does well:** colour placeholders behind every tile, a high-priority cover, image sizes chosen per screen, short chapter notes in your own words, captions, and #photo share links. Several "best practices" are already in place.

### Ideas for this site, in priority order

| # | Idea | Why | Effort | Risk |
|---|---|---|---|---|
| 1 | **Start the cover download sooner.** The export writes a `<link rel="preload">` for the cover into the page, and the cover gets the 800 px version on phones. | The cover is the first thing everyone sees, and today it waits for `photos.json`. | Small | Very low |
| 2 | **Trim the fonts.** Load only the M PLUS 2 weights in use, or a cut-down self-hosted copy. | Fonts are the largest non-photo download (about 340 KB) and delay the first paint. | Small | Low; check the kanji still look right |
| 3 | **Offer WebP/AVIF copies at all three sizes**, keeping the JPEGs. | Roughly half the download on phones, and faster swiping. | Medium (export step) | Low; check sharpness by eye |
| 4 | **Give each photo its own share preview.** The export writes a tiny page per photo, so a shared photo shows its own picture and place in WhatsApp or iMessage. | Today every #photo link shows the same cover preview. Apple's campaign spread because each share showed the photo and its place. | Medium | Low; adds small files to the repository |
| 5 | **Connect the map and the chapters.** The map highlights the chapter's pins as you scroll through "The trip", and a pin can jump to its chapter. | This is the Snow Fall and 52 Places lesson: the map belongs inside the story. | Medium | Medium; keep it subtle, and respect the reduced-motion setting |
| 6 | **A "best of the trip" strip**: 6 to 10 picks near the top, like Leica's Picture of the Week. | A quick way in for visitors who won't scroll through everything. | Small (reuses favourites) | Low |
| 7 | **Day numbers in the credit line**, such as "Kyoto · Day 6", in the orange time colour. | Apple-style one-line context that matches "orange means time". | Small | Low |
| 8 | **A short closing chapter or about line**: who took the photos, when, and with what camera. | Portfolio roundups stress context, and it builds trust. | Small (mostly writing) | None |

### Domain name ideas

**I couldn't check availability, so none of these is confirmed free.** Rough yearly prices: .photo about $26 to $48, .gallery about $27, .studio about $25 to $42 ([Namecheap](https://www.namecheap.com/domains/registration/gtld/photo/), [Dynadot](https://www.dynadot.com/domain/photo.html), [Porkbun](https://porkbun.com/tld/studio)). Any of them can point at GitHub Pages as a custom domain.

1. ichigoichie.photo
2. ichigo-ichie.gallery
3. ichigoichie.studio
4. ichigoichie.photos / ichigoichie.pics
5. ichigoichie-photo.com
6. ichigoichie.com (likely taken, because it is a common phrase)
7. ichigoichie.jp ⚠ needs a postal address in Japan
8. sceneryofjapan.com (matches the new title)
9. scenery-of-japan.photo
10. onemomentjapan.com (from "Japan, one moment at a time")
11. one-moment.photo
12. japanonemoment.gallery
13. ichigoichie.travel ⚠ restricted
14. 一期一会.photo (a Japanese-script name; it shows as "xn--…" in some places, so use it only as a redirect)

**Endings with rules**
- **.jp** needs a permanent postal address in Japan, and JPRS (the registry) reviews each application. Some registrars offer a "trustee" service that registers on your behalf, but the rules vary, so ask a registrar first. ([JPRS](https://jprs.co.jp/en/jpdomain.html), [GoDaddy](https://www.godaddy.com/en/help/about-jp-domains-20219), [Openprovider](https://support.openprovider.eu/hc/en-us/articles/360000755768--jp))
- **.travel** is for the travel industry. "Creators of travel content" can qualify, but you have to confirm eligibility after registering. ([OpenSRS](https://support.opensrs.com/support/solutions/articles/201000063589--travel-domain-policies), [WIPO](https://www.wipo.int/amc/en/domains/gtld/travel/index.html))

## How this was tested

- **Test gallery:** 40 generated JPEGs and a `photos.json` were built in `/tmp`, outside the repository, and served with `python3 -m http.server`.
- **Browser:** Chromium driven by Playwright, at 1280 × 800 and as an iPhone 13, in light and dark mode, with and without reduced motion.
- **Libraries:** exifr and JSZip were served from local copies.
- **Checks:** axe-core for accessibility, plus scripts that check tab order and focus, tap-target sizes, sideways scrolling, cover text contrast (measured against the brightest 5% of the photo behind the text), downloads and duplicates, paint timings and main-thread blocking.
