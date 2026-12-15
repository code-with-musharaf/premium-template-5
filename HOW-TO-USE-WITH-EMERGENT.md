# Premium Template 6 → Emergent (Funnel Builder), 1:1

Same method as the earlier templates: give the builder the **files**, not a link.
Make it **copy** the code instead of redesigning, and work through **one section
per message**, checking each one against a screenshot.

The ready-to-paste messages are in `EMERGENT-MESSAGES.md`.

## What makes this page easy to get wrong

- **Smooth-scroll tabs.** In "Our structured and well-defined training…", the
  five numbered items (01–05) on the left scroll the page to the matching card
  on the right (`#DivOne` … `#DivFive`). That's a script, not a plain link.
- **FAQ accordion**: the 5 questions start closed; one opens at a time.
- **Mobile menu**: the ☰ icon opens and closes the menu with a short animation,
  and the menu resets if the window is widened while it's open.
- The original page carries 553 KB of CSS, 415 KB of it `@font-face` rules for
  fonts it never uses. Only **Sora, Open Sans and Poppins** are used, so the
  bundle keeps just those (CSS is now 181 KB, and renders identically).
- 44 icons are **Material Icons / Material Symbols** glyphs written as words
  (`arrow_forward`, `expand_more`, `check_circle`). The bundle loads Google's
  icon stylesheets directly, exactly as the live page does.
- The page's styles are set on `<body id="iwk7">` (Poppins, the light grey
  background, the navy text colour). Message 1 tells the builder to put that id
  on the body and drop its own body styles.
- The pink "Learn & Grow with a community of learners!" card (section 14) hangs
  down into the dark About/footer section, so the section 15 screenshots show
  its bottom edge.
- The "Made with TagMango" badge is **fixed to the bottom-right corner** of the
  screen, over the page.

## What's in this folder

| Path | What it is |
|---|---|
| `index.html` | The full page, with the TagMango page-view tracking script removed. |
| `css/page.css` | Every style on the page, in the original order (unused fonts removed). |
| `css/base.css` | The shared styles: font files, resets and classes used in more than one section. |
| `sections/01-…16-….html` | The page split into 16 parts (15 sections + the badge). Each has only its own CSS, plus its own menu / smooth-scroll / FAQ script, and opens correctly by itself. |
| `screenshots/desktop/*.png` | Each section at 1440 px wide. `00-full-page.png` is the whole page. |
| `screenshots/mobile/*.png` | The same at 390 px wide, which is the phone layout. |
| `assets/` | Every image (58), with clean names (the old names started with `-`). |
| `assets/svg/` | The "Made with TagMango" badge as a separate file. |
| `js/` | The page's behaviours: mobile menu, menu reset on resize, the 5 smooth-scroll links, the FAQ accordion, AOS start-up, and UTM-parameter forwarding. |

The 16 parts: 01-nav-and-hero, 02-hiring-partners, 03-courses, 04-placement-support, 05-training-program, 06-certification, 07-instructor, 08-pricing, 09-invest-in-your-future, 10-featured-in, 11-testimonials, 12-alumni, 13-faq, 14-community-cta, 15-about-and-footer, 16-made-with-tagmango-badge.

Kept exactly as the original loads them, although nothing on the page uses
them yet: Animate.css, the AOS animation library (no element has a `data-aos`
attribute), the Vimeo player script (there are no videos), and the `skia` font
stylesheet. The page-view tracking script is the only thing removed.

The source is the template's live file on tagmango.com (the same page you
saved). One testimonial photo hadn't been saved with your page, so it was
downloaded from TagMango's asset server.

Checked before handing over:
- `index.html` renders pixel-identical to the original template at 1440 px and
  390 px: same height (14,420 px and 17,356 px), 0% of pixels different.
- Every section gives every element the same computed styles as the original.
- The menu, the menu reset, the 5 smooth-scroll links, the FAQ and the UTM
  forwarding behave exactly like the original.
- The section files open on their own with their scripts running. A section
  opened on its own can differ by a pixel row of text smoothing, because in the
  full page it starts part-way through a pixel.

## Step 0: get the files into the builder

Put this folder in a **public GitHub repo**. In the messages, replace `<SOURCE>`
with the repo link.

## If it drifts

- It changed the design: reply *"Compare again with
  screenshots/desktop/NN-….png. Don't redesign. List the differences first, then
  fix only those."*
- Icons show as words (`arrow_forward`, `expand_more`): *"The Material icon
  stylesheets aren't loading. Use the same <link> tags as index.html."*
- Wrong font or text colour everywhere: *"Put id=\"iwk7\" on the <body> tag as in
  index.html, and remove any body or #root styles the project template adds."*
- It forgot the rules (long chats do this): paste the rules block from
  Message 1 again.
- Something broke: ask it to fix that one section. Never say "start over".
- Its own "no differences found" isn't proof. Check the preview yourself at
  desktop and phone widths.
