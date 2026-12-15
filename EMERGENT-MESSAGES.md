# Messages to paste into the Funnel Builder (Emergent), in order

Replace `<SOURCE>` in message 1 with your GitHub repo link. Everything else is ready.
For each section message, also attach the two screenshots it names (from the `screenshots` folder).
Wait for the builder to finish and check the result before sending the next message.

---

## Message 1: rules + setup

```
I need a pixel-perfect 1:1 copy of an existing landing page. This is a COPY job, not a design job.

Source files (public GitHub repo): <SOURCE>
Download them with git clone. Do NOT open the link in a browser or screenshot tool and rebuild from what you see. Read the actual files. If you cannot download them, stop and tell me.

What's inside:
- index.html: the complete original page (the target)
- css/base.css: shared CSS (@font-face for Sora, Open Sans and Poppins, resets, shared classes)
- sections/01-…16-….html: the page split into 16 parts, each with only its own CSS in a <style> tag (and its own script, if it has one)
- screenshots/desktop/*.png (1440px) and screenshots/mobile/*.png (390px): how each section must look
- assets/: every image. js/: the page's behaviours (mobile menu, menu reset on resize, smooth-scroll links, FAQ accordion, AOS init, UTM forwarding)

Rules for the whole job:
1. Do not redesign, improve, modernise or simplify anything. Same text, images, spacing, colours, fonts and breakpoints.
2. Keep every CSS rule exactly as written. Do not convert to Tailwind, do not rename classes or ids, do not round numbers, do not drop @media rules.
3. Keep every element, including the Material icons (they are words inside <span class="material-icons …"> or <i class="material-icons …">, keep them as text), the Font Awesome 6.5 icons and inline <svg> elements (keep them inline, never turn them into <img>).
4. Use the files in assets/. Never use placeholders or stock images.
5. Load the same <link> tags as the <head> of index.html: Font Awesome 6.5.0 from cdnjs, the Google Material Icons / Material Symbols stylesheets, the fonts.cdnfonts.com skia stylesheet, Animate.css 4.1.1 and AOS's CSS. Also load the same two scripts at the end of public/index.html's <body>, as index.html does: https://unpkg.com/aos@next/dist/aos.js and https://player.vimeo.com/api/player.js.
6. The page's styles are set on <body id="iwk7">. Put id="iwk7" on the <body> tag in public/index.html, and remove every body, html and #root style your project template adds, so only the original CSS styles the page.

Step 1 only: download the files, then set up the page with css/base.css as global CSS, the same <head> links and the two scripts as index.html, <body id="iwk7">, the assets copied into the project, and one empty placeholder per section file, in the same order. Do not build any section yet. Reply with the list of the 16 sections and tell me whether the download worked.
```

## Message 2: section 01-nav-and-hero

Attach: `screenshots/desktop/01-nav-and-hero.png` and `screenshots/mobile/01-nav-and-hero.png`

```
Build section 01-nav-and-hero now. Touch no other section.
Source: sections/01-nav-and-hero.html
Must match: screenshots/desktop/01-nav-and-hero.png and screenshots/mobile/01-nav-and-hero.png (both attached: the wide one is desktop 1440px, the narrow one is mobile 390px).
This section is two blocks one after the other: the nav (div #iywzi7) and the hero (section #i7vj1u). They are siblings: the hero is NOT inside the nav. On mobile only the logo and the ☰ icon show; the menu links stay hidden until the menu is opened (that comes in the last message).

1. Copy the markup inside <body> into the component. Change only what JSX requires (class→className, style strings→objects, for→htmlFor, SVG attributes to camelCase). Keep every element, id, class and text, with exactly the same nesting: every element must have the same parent as in the source file (check where each </div> closes). Keep inline <svg> elements inline (don't turn them into <img>).
2. Paste the CSS from its <style> tag, unchanged, into this section's CSS file and import it. Keep external url(...) values exactly as written.
3. Screenshot your page at 1440px and at 390px wide, compare with both reference screenshots, list every difference (missing element, spacing, font size, colour, alignment, icons showing as words), and fix them all before you reply.
```

## Message 3: section 02-hiring-partners

Attach: `screenshots/desktop/02-hiring-partners.png` and `screenshots/mobile/02-hiring-partners.png`

```
Build section 02-hiring-partners now. Touch no other section.
Source: sections/02-hiring-partners.html
Must match: screenshots/desktop/02-hiring-partners.png and screenshots/mobile/02-hiring-partners.png (both attached: the wide one is desktop 1440px, the narrow one is mobile 390px).

1. Copy the markup inside <body> into the component. Change only what JSX requires (class→className, style strings→objects, for→htmlFor, SVG attributes to camelCase). Keep every element, id, class and text, with exactly the same nesting: every element must have the same parent as in the source file (check where each </div> closes). Keep inline <svg> elements inline (don't turn them into <img>).
2. Paste the CSS from its <style> tag, unchanged, into this section's CSS file and import it. Keep external url(...) values exactly as written.
3. Screenshot your page at 1440px and at 390px wide, compare with both reference screenshots, list every difference (missing element, spacing, font size, colour, alignment, icons showing as words), and fix them all before you reply.
```

## Message 4: section 03-courses

Attach: `screenshots/desktop/03-courses.png` and `screenshots/mobile/03-courses.png`

```
Build section 03-courses now. Touch no other section.
Source: sections/03-courses.html
Must match: screenshots/desktop/03-courses.png and screenshots/mobile/03-courses.png (both attached: the wide one is desktop 1440px, the narrow one is mobile 390px).

1. Copy the markup inside <body> into the component. Change only what JSX requires (class→className, style strings→objects, for→htmlFor, SVG attributes to camelCase). Keep every element, id, class and text, with exactly the same nesting: every element must have the same parent as in the source file (check where each </div> closes). Keep inline <svg> elements inline (don't turn them into <img>).
2. Paste the CSS from its <style> tag, unchanged, into this section's CSS file and import it. Keep external url(...) values exactly as written.
3. Screenshot your page at 1440px and at 390px wide, compare with both reference screenshots, list every difference (missing element, spacing, font size, colour, alignment, icons showing as words), and fix them all before you reply.
```

## Message 5: section 04-placement-support

Attach: `screenshots/desktop/04-placement-support.png` and `screenshots/mobile/04-placement-support.png`

```
Build section 04-placement-support now. Touch no other section.
Source: sections/04-placement-support.html
Must match: screenshots/desktop/04-placement-support.png and screenshots/mobile/04-placement-support.png (both attached: the wide one is desktop 1440px, the narrow one is mobile 390px).

1. Copy the markup inside <body> into the component. Change only what JSX requires (class→className, style strings→objects, for→htmlFor, SVG attributes to camelCase). Keep every element, id, class and text, with exactly the same nesting: every element must have the same parent as in the source file (check where each </div> closes). Keep inline <svg> elements inline (don't turn them into <img>).
2. Paste the CSS from its <style> tag, unchanged, into this section's CSS file and import it. Keep external url(...) values exactly as written.
3. Screenshot your page at 1440px and at 390px wide, compare with both reference screenshots, list every difference (missing element, spacing, font size, colour, alignment, icons showing as words), and fix them all before you reply.
```

## Message 6: section 05-training-program

Attach: `screenshots/desktop/05-training-program.png` and `screenshots/mobile/05-training-program.png`

```
Build section 05-training-program now. Touch no other section.
Source: sections/05-training-program.html
Must match: screenshots/desktop/05-training-program.png and screenshots/mobile/05-training-program.png (both attached: the wide one is desktop 1440px, the narrow one is mobile 390px).
The five numbered items on the left (01–05, links #itg7eh, #idfrvk, #ia5nci, #itpf19, #in6xdz) smooth-scroll the page to the five cards on the right (#DivOne … #DivFive). Port the code in this section file's <script> (the same as js/scroll-to-sections.js) in a useEffect. Keep target="_blank" and data-action on those links exactly as they are.

1. Copy the markup inside <body> into the component. Change only what JSX requires (class→className, style strings→objects, for→htmlFor, SVG attributes to camelCase). Keep every element, id, class and text, with exactly the same nesting: every element must have the same parent as in the source file (check where each </div> closes). Keep inline <svg> elements inline (don't turn them into <img>).
2. Paste the CSS from its <style> tag, unchanged, into this section's CSS file and import it. Keep external url(...) values exactly as written.
3. Screenshot your page at 1440px and at 390px wide, compare with both reference screenshots, list every difference (missing element, spacing, font size, colour, alignment, icons showing as words), and fix them all before you reply.
```

## Message 7: section 06-certification

Attach: `screenshots/desktop/06-certification.png` and `screenshots/mobile/06-certification.png`

```
Build section 06-certification now. Touch no other section.
Source: sections/06-certification.html
Must match: screenshots/desktop/06-certification.png and screenshots/mobile/06-certification.png (both attached: the wide one is desktop 1440px, the narrow one is mobile 390px).

1. Copy the markup inside <body> into the component. Change only what JSX requires (class→className, style strings→objects, for→htmlFor, SVG attributes to camelCase). Keep every element, id, class and text, with exactly the same nesting: every element must have the same parent as in the source file (check where each </div> closes). Keep inline <svg> elements inline (don't turn them into <img>).
2. Paste the CSS from its <style> tag, unchanged, into this section's CSS file and import it. Keep external url(...) values exactly as written.
3. Screenshot your page at 1440px and at 390px wide, compare with both reference screenshots, list every difference (missing element, spacing, font size, colour, alignment, icons showing as words), and fix them all before you reply.
```

## Message 8: section 07-instructor

Attach: `screenshots/desktop/07-instructor.png` and `screenshots/mobile/07-instructor.png`

```
Build section 07-instructor now. Touch no other section.
Source: sections/07-instructor.html
Must match: screenshots/desktop/07-instructor.png and screenshots/mobile/07-instructor.png (both attached: the wide one is desktop 1440px, the narrow one is mobile 390px).

1. Copy the markup inside <body> into the component. Change only what JSX requires (class→className, style strings→objects, for→htmlFor, SVG attributes to camelCase). Keep every element, id, class and text, with exactly the same nesting: every element must have the same parent as in the source file (check where each </div> closes). Keep inline <svg> elements inline (don't turn them into <img>).
2. Paste the CSS from its <style> tag, unchanged, into this section's CSS file and import it. Keep external url(...) values exactly as written.
3. Screenshot your page at 1440px and at 390px wide, compare with both reference screenshots, list every difference (missing element, spacing, font size, colour, alignment, icons showing as words), and fix them all before you reply.
```

## Message 9: section 08-pricing

Attach: `screenshots/desktop/08-pricing.png` and `screenshots/mobile/08-pricing.png`

```
Build section 08-pricing now. Touch no other section.
Source: sections/08-pricing.html
Must match: screenshots/desktop/08-pricing.png and screenshots/mobile/08-pricing.png (both attached: the wide one is desktop 1440px, the narrow one is mobile 390px).

1. Copy the markup inside <body> into the component. Change only what JSX requires (class→className, style strings→objects, for→htmlFor, SVG attributes to camelCase). Keep every element, id, class and text, with exactly the same nesting: every element must have the same parent as in the source file (check where each </div> closes). Keep inline <svg> elements inline (don't turn them into <img>).
2. Paste the CSS from its <style> tag, unchanged, into this section's CSS file and import it. Keep external url(...) values exactly as written.
3. Screenshot your page at 1440px and at 390px wide, compare with both reference screenshots, list every difference (missing element, spacing, font size, colour, alignment, icons showing as words), and fix them all before you reply.
```

## Message 10: section 09-invest-in-your-future

Attach: `screenshots/desktop/09-invest-in-your-future.png` and `screenshots/mobile/09-invest-in-your-future.png`

```
Build section 09-invest-in-your-future now. Touch no other section.
Source: sections/09-invest-in-your-future.html
Must match: screenshots/desktop/09-invest-in-your-future.png and screenshots/mobile/09-invest-in-your-future.png (both attached: the wide one is desktop 1440px, the narrow one is mobile 390px).

1. Copy the markup inside <body> into the component. Change only what JSX requires (class→className, style strings→objects, for→htmlFor, SVG attributes to camelCase). Keep every element, id, class and text, with exactly the same nesting: every element must have the same parent as in the source file (check where each </div> closes). Keep inline <svg> elements inline (don't turn them into <img>).
2. Paste the CSS from its <style> tag, unchanged, into this section's CSS file and import it. Keep external url(...) values exactly as written.
3. Screenshot your page at 1440px and at 390px wide, compare with both reference screenshots, list every difference (missing element, spacing, font size, colour, alignment, icons showing as words), and fix them all before you reply.
```

## Message 11: section 10-featured-in

Attach: `screenshots/desktop/10-featured-in.png` and `screenshots/mobile/10-featured-in.png`

```
Build section 10-featured-in now. Touch no other section.
Source: sections/10-featured-in.html
Must match: screenshots/desktop/10-featured-in.png and screenshots/mobile/10-featured-in.png (both attached: the wide one is desktop 1440px, the narrow one is mobile 390px).

1. Copy the markup inside <body> into the component. Change only what JSX requires (class→className, style strings→objects, for→htmlFor, SVG attributes to camelCase). Keep every element, id, class and text, with exactly the same nesting: every element must have the same parent as in the source file (check where each </div> closes). Keep inline <svg> elements inline (don't turn them into <img>).
2. Paste the CSS from its <style> tag, unchanged, into this section's CSS file and import it. Keep external url(...) values exactly as written.
3. Screenshot your page at 1440px and at 390px wide, compare with both reference screenshots, list every difference (missing element, spacing, font size, colour, alignment, icons showing as words), and fix them all before you reply.
```

## Message 12: section 11-testimonials

Attach: `screenshots/desktop/11-testimonials.png` and `screenshots/mobile/11-testimonials.png`

```
Build section 11-testimonials now. Touch no other section.
Source: sections/11-testimonials.html
Must match: screenshots/desktop/11-testimonials.png and screenshots/mobile/11-testimonials.png (both attached: the wide one is desktop 1440px, the narrow one is mobile 390px).

1. Copy the markup inside <body> into the component. Change only what JSX requires (class→className, style strings→objects, for→htmlFor, SVG attributes to camelCase). Keep every element, id, class and text, with exactly the same nesting: every element must have the same parent as in the source file (check where each </div> closes). Keep inline <svg> elements inline (don't turn them into <img>).
2. Paste the CSS from its <style> tag, unchanged, into this section's CSS file and import it. Keep external url(...) values exactly as written.
3. Screenshot your page at 1440px and at 390px wide, compare with both reference screenshots, list every difference (missing element, spacing, font size, colour, alignment, icons showing as words), and fix them all before you reply.
```

## Message 13: section 12-alumni

Attach: `screenshots/desktop/12-alumni.png` and `screenshots/mobile/12-alumni.png`

```
Build section 12-alumni now. Touch no other section.
Source: sections/12-alumni.html
Must match: screenshots/desktop/12-alumni.png and screenshots/mobile/12-alumni.png (both attached: the wide one is desktop 1440px, the narrow one is mobile 390px).

1. Copy the markup inside <body> into the component. Change only what JSX requires (class→className, style strings→objects, for→htmlFor, SVG attributes to camelCase). Keep every element, id, class and text, with exactly the same nesting: every element must have the same parent as in the source file (check where each </div> closes). Keep inline <svg> elements inline (don't turn them into <img>).
2. Paste the CSS from its <style> tag, unchanged, into this section's CSS file and import it. Keep external url(...) values exactly as written.
3. Screenshot your page at 1440px and at 390px wide, compare with both reference screenshots, list every difference (missing element, spacing, font size, colour, alignment, icons showing as words), and fix them all before you reply.
```

## Message 14: section 13-faq

Attach: `screenshots/desktop/13-faq.png` and `screenshots/mobile/13-faq.png`

```
Build section 13-faq now. Touch no other section.
Source: sections/13-faq.html
Must match: screenshots/desktop/13-faq.png and screenshots/mobile/13-faq.png (both attached: the wide one is desktop 1440px, the narrow one is mobile 390px).
The questions start closed. Port the code in this section file's <script> (the same as js/faq-accordion.js, it uses #ikkeyk) in a useEffect: clicking a question opens its answer and closes any other one; clicking it again closes it.

1. Copy the markup inside <body> into the component. Change only what JSX requires (class→className, style strings→objects, for→htmlFor, SVG attributes to camelCase). Keep every element, id, class and text, with exactly the same nesting: every element must have the same parent as in the source file (check where each </div> closes). Keep inline <svg> elements inline (don't turn them into <img>).
2. Paste the CSS from its <style> tag, unchanged, into this section's CSS file and import it. Keep external url(...) values exactly as written.
3. Screenshot your page at 1440px and at 390px wide, compare with both reference screenshots, list every difference (missing element, spacing, font size, colour, alignment, icons showing as words), and fix them all before you reply.
```

## Message 15: section 14-community-cta

Attach: `screenshots/desktop/14-community-cta.png` and `screenshots/mobile/14-community-cta.png`

```
Build section 14-community-cta now. Touch no other section.
Source: sections/14-community-cta.html
Must match: screenshots/desktop/14-community-cta.png and screenshots/mobile/14-community-cta.png (both attached: the wide one is desktop 1440px, the narrow one is mobile 390px).
The pink card hangs down into the dark section below it (section 15), exactly as in index.html. That comes from this section's own CSS; keep it.

1. Copy the markup inside <body> into the component. Change only what JSX requires (class→className, style strings→objects, for→htmlFor, SVG attributes to camelCase). Keep every element, id, class and text, with exactly the same nesting: every element must have the same parent as in the source file (check where each </div> closes). Keep inline <svg> elements inline (don't turn them into <img>).
2. Paste the CSS from its <style> tag, unchanged, into this section's CSS file and import it. Keep external url(...) values exactly as written.
3. Screenshot your page at 1440px and at 390px wide, compare with both reference screenshots, list every difference (missing element, spacing, font size, colour, alignment, icons showing as words), and fix them all before you reply.
```

## Message 16: section 15-about-and-footer

Attach: `screenshots/desktop/15-about-and-footer.png` and `screenshots/mobile/15-about-and-footer.png`

```
Build section 15-about-and-footer now. Touch no other section.
Source: sections/15-about-and-footer.html
Must match: screenshots/desktop/15-about-and-footer.png and screenshots/mobile/15-about-and-footer.png (both attached: the wide one is desktop 1440px, the narrow one is mobile 390px).
The pink card at the top of the screenshots is the bottom of section 14's card, which overlaps down into this section; don't build it here.

1. Copy the markup inside <body> into the component. Change only what JSX requires (class→className, style strings→objects, for→htmlFor, SVG attributes to camelCase). Keep every element, id, class and text, with exactly the same nesting: every element must have the same parent as in the source file (check where each </div> closes). Keep inline <svg> elements inline (don't turn them into <img>).
2. Paste the CSS from its <style> tag, unchanged, into this section's CSS file and import it. Keep external url(...) values exactly as written.
3. Screenshot your page at 1440px and at 390px wide, compare with both reference screenshots, list every difference (missing element, spacing, font size, colour, alignment, icons showing as words), and fix them all before you reply.
```

## Message 17: section 16-made-with-tagmango-badge

Attach: `screenshots/desktop/16-made-with-tagmango-badge.png` and `screenshots/mobile/16-made-with-tagmango-badge.png`

```
Build section 16-made-with-tagmango-badge now. Touch no other section.
Source: sections/16-made-with-tagmango-badge.html
Must match: screenshots/desktop/16-made-with-tagmango-badge.png and screenshots/mobile/16-made-with-tagmango-badge.png (both attached: the wide one is desktop 1440px, the narrow one is mobile 390px).
This badge is fixed to the bottom-right corner of the screen (12px from the right and bottom), on top of the page, as in index.html. It stays there while the page scrolls.

1. Copy the markup inside <body> into the component. Change only what JSX requires (class→className, style strings→objects, for→htmlFor, SVG attributes to camelCase). Keep every element, id, class and text, with exactly the same nesting: every element must have the same parent as in the source file (check where each </div> closes). Keep inline <svg> elements inline (don't turn them into <img>).
2. Paste the CSS from its <style> tag, unchanged, into this section's CSS file and import it. Keep external url(...) values exactly as written.
3. Screenshot your page at 1440px and at 390px wide, compare with both reference screenshots, list every difference (missing element, spacing, font size, colour, alignment, icons showing as words), and fix them all before you reply.
```

## Message 18: behaviours + full-page check

Attach: `screenshots/desktop/00-full-page.png` and `screenshots/mobile/00-full-page.png`

```
All 16 sections are in. Now port the rest of the page's behaviours from the js/ folder to React (useEffect in the right components), with exactly the same behaviour. Don't change any markup or CSS.
1. js/nav-toggle.js: on mobile, tapping the hamburger (#iph2ov) opens and closes the menu (#i0sobx) with the same min-height animation, and its icon (#iqgy3g) swaps between fa-bars and fa-times.
2. js/nav-reset-on-resize.js: when the window grows to desktop width while the menu is open, the menu resets and the icon goes back to fa-bars.
3. js/forward-query-params.js: copy the page's ?query params (UTMs) onto every link's href, once (the 2 links with an empty href stay as they are, as in the original).
4. js/aos-init.js: call AOS.init() once the page has loaded, as the original does.
5. Check the 5 smooth-scroll links in section 05 (js/scroll-to-sections.js) and the FAQ (js/faq-accordion.js) still work: each numbered item scrolls to its card, and only one FAQ answer is open at a time.
Then test each one in the preview: tap the hamburger twice at 390px, click the 5 numbered items, open two FAQ questions, and load the page with ?utm_source=test and check a link. Compare the whole page at 1440px and 390px with the attached full-page screenshots from top to bottom. Report what you tested; fix them all before you reply.
```
