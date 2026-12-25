# Week 2 Lab — The Cryptid Registry 👻

The `week-02` folder you copy below is a working but completely unstyled 3-page archive: `index.html`, `registry.html`, `report.html`. Six creatures, six illustrations, and not one line of CSS. Your job is to make it look like an institution that takes itself seriously — using Bootstrap classes, not custom CSS.

**Time:** ~50 minutes in class, in seven short blocks — each one follows the part of the demo it practices, and every block but the last ends at an **In class, stop here** note. That's *not* enough to finish, on purpose. **In-class target: `index.html` fully ✅ (navbar, hero, feature row, icons, footer) and that navbar copied to the other two pages.** You start the card grid and the sighting form in class; finishing them, and the make-it-yours phase, is expected to roll into the homework — that's Part 1 of it.
**Docs open the whole time:** [getbootstrap.com/docs](https://getbootstrap.com/docs/5.3/) — find → copy → adapt is the exercise.

> [!NOTE]
> **You'll meet these six again.** From week 4 the Registry comes back as a real ASP.NET Core app — same creatures, same archive, built properly. Tonight it's flat HTML. In week 6 forms start working.

## Setup

1. **Update the starters clone.** Open `dotnet-web` in VS Code, then `` Ctrl+` `` for a terminal standing in it:
   ```bash
   git -C dotnet-web-starters pull
   ```
   `-C` tells git to work *in that folder* without moving your terminal into it — you stay in `dotnet-web`, which is where every other command belongs.
2. **Copy the `week-02` folder into `dotnet-web`, then rename the copy `cryptid-registry`** — next to the clone, never inside it. That's the name of the repo you push it to in the homework, so folder and repo match. It appears in the Explorer straight away; **stay in `dotnet-web`** and work from there, same as last week.
3. The Bootstrap CSS + JS CDN tags are already in each page (and the viewport meta — don't delete it). So are the six illustrations, in `img/cryptids/`.
4. Open `index.html` in the browser; keep the window at half width and resize as you go.

> [!TIP]
> **Optional — Live Server.** If you installed it in week 1, use it tonight: right-click `index.html` → **Open with Live Server** and the page reloads on every save. You will be changing a class and re-checking constantly, so it saves more clicks here than it did last week. Don't have it? Extensions panel → **Live Server** (Ritwick Dey) → Install takes seconds. Double-clicking the file still works.

> [!TIP]
> **Each page grades itself.** A checker (`registry-checks.js`) is already wired into all three pages — open the console (F12) and it scores *that page's* checklist ✅/❌, plus warnings about custom-CSS deductions. Same rhythm as week 1: work one ❌ at a time, and check **all three pages** — each has its own list. The homework's extra items stay greyed out until the page's checklist is green, so ignore them tonight.

## The checklist

Seven short blocks, top to bottom. Each item names the docs page you need, and each block says which page you're editing. The scores below are the checker's, from the console (F12) of that page.

### Block A — the container and the hero

**All three pages:**

- [ ] **Page container** ([docs: Layout → Containers](https://getbootstrap.com/docs/5.3/layout/containers/)) — give each page's `<main>` a container so content stops hugging the edges:
  ```html
  <main class="container py-5">
  ```
  Do this first: rows live *inside* containers. A `.row` with no container around it bleeds past the screen edge, and you get a horizontal scrollbar on a phone — which costs marks even when every check is green.

**`index.html`:**

- [ ] **Hero** ([docs: Content → Typography](https://getbootstrap.com/docs/5.3/content/typography/)) — the oversized opening band at the top of a page. It's a design word, not an HTML tag; here it sits in the `<header>`. Big heading, lead paragraph (`display-4`, `lead`), and a button linking to the registry page. Center it and give it generous vertical space (`text-center`, `py-5`).

> [!NOTE]
> **In class, stop here.** `index.html` should say **7/15 required**. The rest is still red, and that's expected — it comes with the next parts of the demo. Finished early? Open the other two pages and check that *page content sits in a container* is ✅ on both. Working at home? Carry straight on.

### Block B — the feature row

**`index.html`:**

- [ ] **Feature row** ([docs: Layout → Grid](https://getbootstrap.com/docs/5.3/layout/grid/)) — the three `<section>` blurbs become a responsive row: full width on phones, thirds on `md` and up.

> [!NOTE]
> **In class, stop here.** `index.html` should say **8/15 required**. Finished early? Add `g-4` to your row, shrink the window until the columns stack, and see what it changes. Working at home? Carry straight on.

### Block C — the navbar

**All three pages:**

- [ ] **Navbar** ([docs: Components → Navbar](https://getbootstrap.com/docs/5.3/components/navbar/)) — brand + links to all three pages, collapses to a hamburger on small screens. Mark the current page's link `active`. Same navbar on every page.

> [!NOTE]
> **In class, stop here.** `index.html` should say **12/15 required**, with the navbar on all three pages and each page's own link highlighted. Finished early? Try `navbar-expand-sm` and `navbar-expand-lg` — when does the hamburger appear? Working at home? Carry straight on.

### Block D — the card grid

**`registry.html`:**

- [ ] **Card grid** ([docs: Components → Card](https://getbootstrap.com/docs/5.3/components/card/)) — the six creatures become cards in a responsive grid (`row g-4`, `col-md-6 col-lg-4`), each with its illustration, name, description, and a button. The `<img>` tags are already there — make each one a `card-img-top`. Use `h-100` so the cards line up.
- [ ] **Badges** ([docs: Components → Badge](https://getbootstrap.com/docs/5.3/components/badge/)) — each card's region becomes a badge (`badge` + a `bg-*` you choose).

> [!NOTE]
> **In class, stop here.** All six cards done is **13/16 required** on `registry.html`. Only got one or two? That's fine — the rest is Part 1 of the homework. Finished early? Help a classmate with their first card. Working at home? Carry straight on.

### Block E — the sighting form

**`report.html`:**

- [ ] **Alert** ([docs: Components → Alerts](https://getbootstrap.com/docs/5.3/components/alerts/)) — an `alert alert-info` above the form saying nothing is saved yet (that's week 6's problem).
- [ ] **Form** ([docs: Forms → Overview](https://getbootstrap.com/docs/5.3/forms/overview/)) — name, email, account fields with `form-label` + `form-control`, a `form-select` for "which one did you see", and a submit button. Keep the form ≤ 8 columns wide on `md`+ (grid inside the page!).

> [!NOTE]
> **In class, stop here.** The whole form done is **15/18 required** on `report.html`. Not there yet? The rest is Part 1 of the homework. Finished early? Go back to your cards. Working at home? Carry straight on.

### Block F — the footer and icons

**All three pages:**

- [ ] **Footer** ([notes: the utility classes](../lecture-notes.md#utilities--the-classes-that-replace-custom-css)) — a `<footer>` with muted, centered text and comfortable vertical padding. Bootstrap has no footer *component*; you build it from utilities only (`text-center`, `text-muted`, `py-4`).
- [ ] **Icons** ([icons.getbootstrap.com](https://icons.getbootstrap.com)) — add the Bootstrap Icons `<link>` to every page and use at least one icon per page (the footer is a natural spot; a button or navbar brand also works).

> [!NOTE]
> **In class, stop here.** `index.html` should say **15/15 required** — that's tonight's in-class target. With every block finished, `registry.html` says **16/16** and `report.html` says **18/18**. Working at home? Carry straight on.

### Block G — catch up, or make it yours

Anything red on `index.html` comes first. Then your cards and your form, or these two — otherwise they're homework:

- [ ] **Bootswatch** ([bootswatch.com](https://bootswatch.com) to browse) — swap the Bootstrap CSS link for a theme you like, on all three pages. The site only offers downloads; use the CDN pattern instead, changing just the theme name in the path:
  ```html
  <link href="https://cdn.jsdelivr.net/npm/bootswatch@5.3.3/dist/flatly/bootstrap.min.css" rel="stylesheet">
  ```
- [ ] **Google Fonts** ([fonts.google.com](https://fonts.google.com)) — one heading font, one body font. Override `--bs-body-font-family` and add a heading rule, as shown in [the lecture notes](../lecture-notes.md#part-5-google-fonts-15-min).

## 🆘 Stuck?

The Bootstrap docs are stop one — find → copy → adapt is the exercise. Stop two is this week's [lecture-notes.md](../lecture-notes.md): the same patterns with fuller explanations, plus a **common snags appendix** at the bottom (navbar toggler dead? columns stacking? it's probably in there).

- **`❌ current page marked .active in nav`** on `registry.html` or `report.html` — `active` **moves**. You copied one navbar onto all three pages, so all three highlight *Home*. Keep the navbar identical everywhere else, but on each page put `active` on that page's own link and take it off the others.
- **`❌ navbar toggler + collapse (hamburger works)`** — the button's `data-bs-target` has to name the id of the collapsing `<div>`, exactly. Copy the docs example and you get `#navbarSupportedContent` in both places; change one and not the other and the hamburger goes dead with no error anywhere.
- **`❌ footer: centered, muted, padded`** — three requirements behind one label, and it is nearly always the muted one. The check wants **`text-muted`**, which is what the notes and the demo use. The Bootstrap 5.3 docs will offer you `text-body-secondary` instead — that is the newer spelling of the same idea, and this check does not accept it. Use `text-muted`.

## Rules

> [!IMPORTANT]
> - **No custom CSS** except the font override block — everything else is Bootstrap classes. If you're fighting it, you've missed a utility; search the docs.
> - Don't remove the viewport meta or the JS bundle script — if your navbar hamburger does nothing, a missing JS bundle tag is why.

## 🚀 Done early?

- Add a Bootstrap **modal** to a creature's card ("Field notes") — [docs: Components → Modal](https://getbootstrap.com/docs/5.3/components/modal/). It needs the JS bundle; now you know why it's there. This also counts as your homework component.
- Settle on `navbar-expand-sm`, `md` or `lg` for the Registry. Why would you choose each?
- **Dark mode toggle** — Bootstrap 5.3 [color modes](https://getbootstrap.com/docs/5.3/customize/color-modes/): a button plus three lines of week-1 JS:
  ```html
  <button class="btn btn-outline-secondary" id="themeToggle">🌓</button>
  <script>
    document.querySelector("#themeToggle").addEventListener("click", () => {
      const html = document.documentElement;
      html.setAttribute("data-bs-theme", html.getAttribute("data-bs-theme") === "dark" ? "light" : "dark");
    });
  </script>
  ```
  If any section glows wrong in dark mode, you've found a *literal* color utility (`bg-light`, `bg-white`) — swap it for a theme-aware one like `bg-body-tertiary`.
