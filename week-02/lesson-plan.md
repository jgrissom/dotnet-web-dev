# Week 2 — Lesson Plan

**Topic:** Bootstrap 5 — grid, components, utilities; Bootswatch themes; Google Fonts; deploy a styled site to GitHub Pages
**Session length:** 3h 45m

> The goal tonight is *taste plus speed*: students leave able to assemble a clean, responsive, personalized site in an hour using framework parts — the same skills they'll apply inside Razor layouts from week 5 on.

## Learning objectives

By the end of this session, students can:

1. Add Bootstrap to any page via CDN and explain what the CSS/JS bundles each provide.
2. Build responsive layouts with the grid (`container`, `row`, `col-*`) and breakpoint classes.
3. Assemble common components — navbar, cards, buttons, forms, alerts — from the docs.
4. Use spacing/color utilities instead of writing custom CSS for routine styling — and Bootstrap Icons instead of image files.
5. Re-theme a site with Bootswatch and a Google Fonts pairing, then deploy to GitHub Pages.

## Materials

- `slides.md` / `slides.html` — the deck (also hosted at jgrissom.github.io/dotnet-web-dev)
- `lecture-notes.md` open on your second screen — the script, with the common-snags appendix
- Lab starter ships in the starters repo (`dotnet-web-starters/week-02/`, self-checking) — nothing to post
- **Demo cue sheet:** [`demo/demo-script.md`](demo/demo-script.md) — edit-by-edit build order, keyed to slide numbers; keep it beside the lecture notes
- **Demo canvas:** a fresh copy of [`demo/index.html`](demo/index.html) (the coffee-shop page — deliberately *not* the lab site); `demo/finished.html` is the rehearsal reference (hosted: [after](https://jgrissom.github.io/dotnet-web-dev/week-02/demo/) · [before](https://jgrissom.github.io/dotnet-web-dev/week-02/demo/before.html) — two tabs = the "why Bootstrap" pitch)
- Your own [hosted unstyled coffee page](https://jgrissom.github.io/dotnet-web-dev/week-02/demo/before.html) open in a tab — that's tonight's "before picture," not student work

## Timed agenda

| Time | Duration | Segment |
|------|----------|---------|
| 0:00 | 5 min | **Status check** *(deck on title slide)*. **No student work on the projector** — showing each other's apps starts in week 5, once everyone has their own project. Tonight is triage: who's still fighting their environment from setup night? Pair them with a neighbor whose install is green *before* the live-coding starts. Say the "everyone shipped something public last week" line out loud — it lands fine without a projector. |
| 0:05 | 20 min | **Why CSS frameworks; Bootstrap anatomy** *(slides 2–4)*. The problem Bootstrap solves (consistent, responsive, accessible-by-default UI without writing a design system). The two CDN tags: CSS bundle + JS bundle, and what needs which. Mobile-first mindset. |
| 0:25 | 20 min | **Live-code: container and hero** *(slide 5, demo §1a)*. `container` vs `container-fluid`, twelve columns to a row, then the hero. Build the demo coffee-shop page (`demo/index.html`) live — different content from the lab on purpose, so the lab stays a fresh build. |
| 0:45 | 10 min | **Lab A · Setup, the container and the hero** *(no slide)*. Launch with about a minute of *what done looks like*: the finished 3-page site on screen, resized once to show the navbar collapse — a target, not a walkthrough (don't show markup). **Say tonight's target out loud: `index.html` fully green + navbar shared to all pages** — the rest rolls into homework Part 1 by design, so nobody panics. Pairs fine; docs open is the whole point. **Stop at `7/15` on `index.html`.** |
| 0:55 | 25 min | **Live-code: columns** *(slides 6–7, demo §1b)*. `row`/`col`, auto vs numbered columns, breakpoints (`col-md-6` — resize the window constantly!), gutters, and the flex utilities (`d-flex`, `justify-content-*`, `align-items-*`). |
| 1:20 | 4 min | **Lab B · The feature row**. **Stop at `8/15` on `index.html`.** |
| 1:24 | 10 min | **☕ Break** |
| 1:34 | 12 min | **Live-code: the navbar** *(slide 8, demo §2a)*. Teach *reading the docs* as the core skill: find → copy → adapt. Navbar with toggler — resize to show it collapse. |
| 1:46 | 8 min | **Lab C · The navbar, on all three pages**. `active` moves to each page's own link. **Stop at `12/15` on `index.html`.** |
| 1:54 | 12 min | **Live-code: cards** *(slide 9, demo §2b)*. Cards in a grid, badges, buttons and button variants. |
| 2:06 | 10 min | **Lab D · The card grid**. One finished card is enough; the rest is homework Part 1. **Stop** — all six is `13/16` on `registry.html`. |
| 2:16 | 10 min | **Live-code: a form** *(no slide, demo §2c)*. An alert, then a form with `form-control`/`form-label`. |
| 2:26 | 7 min | **Lab E · The sighting form**. **Stop** — the whole form is `15/18` on `report.html`. |
| 2:33 | 10 min | **☕ Break** |
| 2:43 | 11 min | **Live-code: utilities and icons** *(slides 10–11, demo §2d)*. The utility classes that replace 90% of custom CSS: spacing (`mt-4`, `p-3`, `gap-3`), text (`text-center`, `fw-bold`), color (`bg-*`, `text-*`). Close with **Bootstrap Icons** (one more link; font glyphs styled by text utilities — demo a `bi-cup-hot` button and `bi-github` footer). |
| 2:54 | 5 min | **Lab F · Footer and icons, on all three pages**. **Stop at `15/15` on `index.html`** — the in-class target. |
| 2:59 | 15 min | **Bootswatch** *(slide 12, demo §3)*. Swap the CDN link to Flatly → Darkly → Sketchy live; the whole site re-skins with zero markup changes. Key points: class names stay standard Bootstrap (skills transfer, docs still apply), and **pin the Bootswatch version to the Bootstrap version** (both 5.3.x). |
| 3:14 | 15 min | **Google Fonts** *(slide 13, demo §4)*. Pick a pairing on fonts.google.com, add the `<link>`, override `--bs-body-font-family` (and heading font). Rules: two families max, only the weights you use. One-sentence pro aside: Google-hosted fonts are a third-party request, so privacy-conscious companies often self-host. |
| 3:29 | 6 min | **Lab G · Catch up, or make it yours**. **No stop.** |
| 3:35 | 10 min | **Wrap-up** *(slide 14, demo §5)*. Homework: personalize + deploy to Pages. Preview week 3: HTTP, and their first ASP.NET Core MVC app — plus first Azure deploy, so **activate Azure for Students before next class** (link in homework). |

## Instructor notes

- ⏱️ **This is a long night to deliver, and the live-coding segments run over.** The lab's 50 minutes is the shock absorber, not a promise. **If you fall behind, shorten Labs D, E and G**: cards and the form roll into the homework anyway. Keep A, B, C and F — together they are the in-class target. The lab ships with a checker, so students who run out of room can finish it at home without you.
- Live-code with the window at half width and resize constantly — responsiveness only lands when they *see* columns reflow and the navbar collapse.
- Resist teaching CSS itself. When a student asks "how do I center this?", the answer is "search the Bootstrap docs for it" — building docs-reading reflexes now pays off all semester.
- The Bootswatch/fonts segments are deliberately late in the session: they're dessert, and they make the homework personal. Don't let them leak time from the grid segment, which is the load-bearing skill.
- Common lab snags: forgetting the JS bundle (navbar toggler silently does nothing), `col` outside a `row`, and the viewport `<meta>` tag missing (starter includes it — point it out).
- Week 3 needs Azure accounts active. The homework links the signup; mention it out loud twice.
