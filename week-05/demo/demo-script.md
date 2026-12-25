# Week 5 Demo Script — Curbside Gets a Shell 🌮

Terminal + VS Code cue sheet, in lecture order, keyed to the slides. Type the *first* instance of every pattern; paste the rest from here.

> [!TIP]
> **Clickable version:** [the hosted script](https://jgrissom.github.io/dotnet-web-dev/week-05/demo/script.html) — checkboxes survive refreshes; Reset button for next run.

> [!IMPORTANT]
> **Tonight you break the layout four times on purpose.** Every one of them takes down *every page at once* — that's the lesson, and it's also the risk. Each break below has an explicit **restore** step. Do them.

> [!TIP]
> **This sheet is the running order. The deck is a prop it tells you to pick up.**
>
> What you are showing has two states and you swipe between them: **the slides**, or **VS Code and the browser side by side** (so the editor, the page and the terminal are all visible together — those never need a swipe between them). This sheet stays private on your laptop or tablet.
>
> **🎞️ means swipe to the slides.** Every 🎞️ line says the same thing: *put that slide up, talk to it.* There are no exceptions and no cue that means "not yet" — if a slide would give away a punchline, its cue is further down, at the moment it's due. Everything that isn't a 🎞️ line happens in the other state, so **you don't need a cue to come back** — the next ordinary bullet is what to do there.
>
> Lost your place? **The nearest 🎞️ above you is the slide that should be showing** — and every slide's footer names the section and beat of this sheet it belongs to, so you can go the other way too.

## 0 · Before class

- [ ] ⚠️ **Re-rehearsing this week? Delete `instructor/week-05/Curbside` first** — a rehearsal leaves it in tonight's **end** state, and every beat below starts from week 4's. Deleting the folder in Finder is enough; the next step recreates it
- [ ] VS Code → File → Open Folder → in `~/Repos/dotnet-web-dev-course/instructor/week-05`, create a new empty **folder** named `Curbside` and open it *(the dialog's **New Folder** button makes `week-05` too, the first time)*. **The folder stays empty — there is no `dotnet new` tonight;** the next step fills it with the starter. Its own week folder, so nothing here collides with another week's `Curbside` and no previous demo gets deleted
- [ ] Integrated terminal (**Ctrl+&#96;**) — fill the empty folder with tonight's starter. This is Curbside exactly where week 4 left it, **plus the `Trucks` nav link** week 4's homework asked students to add, so it matches what they have:
  ```bash
  cp -R ~/Repos/dotnet-web-dev-answer-keys/week-05/demo-starter/Curbside/. .
  ```
  The trailing `/.` copies the *contents* in, so the project lands at the top of the window you already have open — `Views/`, `Controllers/`, `Models/`, no folder inside a folder
- [ ] Run it, same terminal:
  ```bash
  dotnet watch
  ```
- [ ] **Park three browser tabs**: `/`, `/Trucks`, `/Trucks/Details/2`. Nearly every beat tonight changes all three — the tabs *are* the demo
- [ ] **Teaching profile in VS Code** (gear, bottom-left → **Profiles** → *Teaching*): C# and mssql extensions only, **no C# Dev Kit**. Bump both font sizes **in that profile** so they stick: `terminal.integrated.fontSize` (start around **18**) and `editor.fontSize` (around **16**)
- [ ] **Say it before you start: *"lids down while I demo — after each part, you do the same thing to your own app."*** Curbside isn't in the public repo, so nobody can follow along even if they want to, and the four breaks below would take fourteen machines with them. **The predict-then-run moments are where they participate**
- [ ] Sanity check before you start: `/Trucks` shows six trucks in a table, `/Trucks/Details/999` is a 404

**🖥️ On screen, at curtain** — checklist above done, this is what the room walks in to; the projector's second state, side by side:

- **VS Code**, left half — folder `~/Repos/dotnet-web-dev-course/instructor/week-05/Curbside`, with `dotnet watch` running in its integrated terminal
- **Browser**, right half — three tabs: `/`, `/Trucks`, `/Trucks/Details/2`

## 1a · The shell you've been ignoring *(slides 2–3)*

### The gap, shown live *(slides 2–3)* — **do this before saying anything about layouts**

- [ ] 🎞️ **GO TO SLIDE 2** — *Last week vs. tonight*
- [ ] **Land the contrast — it is the whole reason for tonight:** *"last week you built pages from data. Every one of them arrived wrapped in a shell you didn't write — navbar, head, footer. Tonight you take that shell over, starting with the one file that wraps every page"*
- [ ] 🎞️ **GO TO SLIDE 3** — *A question*: the whole of `Views/Home/Index.cshtml`, and *"who wrote everything else?"* Ask it off the slide, then swipe back to **VS Code and the browser side by side** — that file in the editor, View Source on `/` in the browser

Don't ask the question rhetorically; make them look at both halves. Use the **home page** — it's the smallest file in the project, so the gap is the widest and the whole thing fits on screen without scrolling. Two windows, thirty seconds.

- [ ] **Editor:** open `Views/Home/Index.cshtml`. **The whole file is 8 lines**, and only 4 of them are markup — a `div`, an `h1`, a `p`. No scrolling; the room can see all of it at once. Say it: *no `<html>`, no `<head>`, no navbar, no footer*
- [ ] **Browser:** the `/` tab → **View Source** (`⌘⌥U` on a Mac — plain `⌘U` won't do it in Chrome; right-click → *View Page Source* always works)
- [ ] Scroll to the **top**: `<!DOCTYPE html>`, `<head>`, the stylesheet, the navbar. **None of it was in the file you just read**
- [ ] Search for this with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd>:

  ```text
  display-4
  ```

  Their content is **lines 40–43**, of **58**
- [ ] **Say the numbers:** *"Four lines of that page are yours. Fifty-four aren't."*
- [ ] **Point at the rendered page, not just the source** — a navbar, one centered heading, a footer. *"Almost everything you're looking at came from somewhere else."* On the home page the shell **is** the page, which is why we're starting here
- [ ] **Now ask it:** *"So who wrote it?"* — let the room answer before you open anything

### One more tab, so nobody thinks it's a home-page thing *(15 seconds)*

- [ ] Switch to `/Trucks` → View Source → same `<!DOCTYPE`, same navbar, same footer. **39 lines above their content and 15 below — identical to the home page.** Only the middle changed
- [ ] *"Two pages, same 54 lines of wrapper. That's not a coincidence, it's a file."* — then open `_Layout.cshtml`

> [!NOTE]
> Those counts are exact for the demo starter **as shipped**, and they shift the moment you start editing in a minute. If you rehearsed on a branded copy, re-check them rather than reading these aloud.

### The layout file

- [ ] Open `Views/Shared/_Layout.cshtml`. *"Here it is."* Scroll it top to bottom **once**, slowly, without editing. Name three things: `Views/Shared/` is for what belongs to no single page · the `_` prefix means "a piece, not a page" · it's all just Razor
- [ ] **Tie it back:** the 39 lines above and 15 below are literally this file, wrapped around their table
- [ ] Point at `@RenderBody()` inside `<main>`

## Lab A · Setup, and one file to read — 8 minutes

- [ ] **Say how the lab works, once:** *"The lab comes in five short blocks. After each part of my demo, you do the same thing to the Cryptid Registry. Every block but the last ends at a note in the lab README that says In class, stop here"*
- [ ] Show **what done looks like** — the answer key **running on localhost** + `dotnet test Cryptids.Checks` printing **6 / 6**. That's `week-05/lab/solution` in the answer-keys repo, opened in a **second VS Code window** (`File → New Window`) so Curbside keeps running in the first; `dotnet run --project Cryptids.Web` in one terminal, the checks in another. Under a minute, a target not a walkthrough. **Nothing is deployed for this** — Azure is their homework, not tonight
- [ ] **Close that window when you're done with it**, `Ctrl+C` first. Only Curbside should be on screen for the next part
- [ ] Setup, said once: **`git -C dotnet-web-starters pull` → copy `week-05` out and rename it → open the folder holding *both* projects → two terminals → `dotnet test Cryptids.Checks`**
- [ ] Say plainly: **the app arrives finished.** Nobody is blocked tonight by an unfinished week 4. Check 1 proves it
- [ ] **In-class target: checks 1–4.** Checks 5–6 can roll into homework by design
- [ ] *"Then open `_Layout.cshtml` and read it top to bottom. Do not edit it yet. The README has a table of the six lines that matter"*
- [ ] 👀 **Watch for:** `Cryptids.Web` opened instead of the folder above it — `MSB1009` in terminal 2. Anyone already editing the layout
- [ ] **Stop:** the note after **The one file you'll live in**. Where they should be: **`Passed: 1`**, the app running in terminal 1, and `_Layout.cshtml` open

## 1b · Break it, then brand it *(slides 4–5)*

### Break it #1 — `@RenderBody()`

- [ ] 🎞️ **GO TO SLIDE 4** — *`@RenderBody()`*. **The slide asks the question** — *"blank page, or error?"* Ask it, take the show of hands, then delete the line
- [ ] **Predict first:** *"I'm about to delete this line. Blank page, or error?"* Take a show of hands — most rooms say blank page
- [ ] Delete the `@RenderBody()` line, save, refresh any tab:
  ```
  InvalidOperationException: RenderBody has not been called for the page at
  '/Views/Shared/_Layout.cshtml'. To ignore call IgnoreBody().
  ```
- [ ] **Read it out loud.** The framework treats "a layout that never renders its body" as a bug and names it. Land the week-4 callback: **500 means my code** — and one line here broke *all three tabs*
- [ ] **RESTORE the line. Refresh and confirm a page loads before moving on** ⚠️

### The title, both halves

- [ ] 🎞️ **GO TO SLIDE 5** — *The title has two halves*
- [ ] **Both halves are on the slide — point at them there:** *"The view runs first and puts a value in. The layout runs second and reads it. That's the whole mechanism."*
- [ ] **Now the real files:** the layout's `<title>@ViewData["Title"] - Curbside</title>`, then `Views/Trucks/Details.cshtml`'s `ViewData["Title"] = Model.Name;`

### Break it #2 — the title

- [ ] Delete the `@{ ViewData["Title"] = Model.Name; }` block from `Details.cshtml`, save, refresh `/Trucks/Details/2`
- [ ] **Point at the browser tab**: `- Curbside`, dangling dash, nothing in front. The layout printed its half; the view stopped supplying the other
- [ ] **RESTORE it** — put the block back:
  ```html
  @{
      ViewData["Title"] = Model.Name;
  }
  ```
- [ ] Tab reads **Cheese Curd Cartel - Curbside**. *"That's a small thing that makes an app feel finished — and it's in your homework"*

### Brand it

- [ ] In `_Layout.cshtml`, change **two** things — the `<title>` suffix and the `navbar-brand` text — to `Curbside 🌮`
- [ ] Click through all three tabs. **Nothing else changed, and every page is different**
- [ ] **✓ CHECKPOINT:** the room can point at the file that owns the navbar

## Lab B · Tasks 2 and 3, the name and the titles — 8 minutes

- [ ] *"Task 2 is three edits in the layout: the navbar brand, the end of the title, and the footer. Task 3 gives each page its own title, and the details page takes its title from the creature"*
- [ ] Name the two exact strings the checks want: `Cryptid Registry` and `Field Reports Since 1893`
- [ ] 👀 **Watch for:** two of the three edits made and the footer forgotten — check 2 stays red. A fixed string for the details title. Every page a 500 — it's the layout, and the exception is in terminal 1
- [ ] **Stop:** the note after **Tasks 2 and 3**. Where they should be: **`Passed: 3`**

## 2 · The two files nobody opens *(slide 6)*

- [ ] Open `Views/_ViewStart.cshtml` — it really is the entire file:
  ```html
  @{
      Layout = "_Layout";
  }
  ```
- [ ] **Say it to the file on screen:** *"Nothing in your Index view (or any other view) mentions a layout. This is how the layout file is assigned by default to all views in the project"*

### Break it #3 — opt a page out

- [ ] Open `Views/Home/Privacy.cshtml` and add `Layout = null;`:
  ```html
  @{
      ViewData["Title"] = "Privacy Policy";
      Layout = null;
  }
  ```
- [ ] Refresh `/Home/Privacy` → an `<h1>` and a `<p>` on a white page. No navbar, no footer, no Bootstrap
- [ ] **View Source** — there isn't even an `<html>` tag. *"A view produces a fragment. The layout is what makes it a document"*
- [ ] **RESTORE** — delete the `Layout = null;` line ⚠️

### `_ViewImports`

- [ ] 🎞️ **GO TO SLIDE 6** — *`Views/_ViewImports.cshtml`*
- [ ] **Read the slide's two bullets:** the `@using` lines answer week 4's "where do views get their imports?" — **and `@addTagHelper` is why `asp-controller` works.** Flag it forward: *"it's also why the next thing we write works at all"*
- [ ] Now open the real `Views/_ViewImports.cshtml`:
  ```html
  @using Curbside
  @using Curbside.Models
  @addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
  ```
- [ ] **✓ CHECKPOINT:** nobody thinks the layout is magic anymore

## ☕ Break

## 3 · Partials *(slides 7–9)* — **the load-bearing segment**

> [!IMPORTANT]
> If §1a, §1b or §2 ran long, take the time out of §5 (drop the extra theme swaps), **not out of this**. The "one file, two places" moment is the one that can't be recovered by reading the notes later.

> [!NOTE]
> **We skip the classic footer partial.** If you've taught this before, the reflex is to cut the `<footer>` out of the layout first because it's easy. Don't: the layout is already on every page, so that partial has **one call site** and proves nothing — and it silently breaks the footer's styling, because `_Layout.cshtml.css` is scoped and its rules stop matching markup the layout no longer renders. Go straight to the card.

### The repetition problem

- [ ] 🎞️ **GO TO SLIDE 7** — *The problem partials solve*. Three places, copy-pasted, that will drift
- [ ] Frame the problem: *"you want that truck block on the index page as a card, and again in a 'nearby trucks' panel. The obvious move is copy-paste, and it's wrong for the obvious reason — two copies, two places to fix, and they drift"*

### The card, with a model

- [ ] 🎞️ **GO TO SLIDE 8** — *Making one — three steps*
- [ ] **Read the three steps off the slide before doing any of them** — *"create it, declare its model, render it handing one over. Three steps, and step two is the one people forget"*
- [ ] Create `Views/Shared/_TruckCard.cshtml` — **paste**:

  <details><summary>📋 paste: _TruckCard.cshtml</summary>

  ```html
  @model Truck

  <div class="card h-100">
      <div class="card-body">
          <h5 class="card-title">@Model.Name</h5>
          <h6 class="card-subtitle mb-2 text-muted">@Model.Cuisine · @Model.City</h6>
          <p class="card-text">Rating: @Model.Rating / 5</p>
          @if (Model.IsOpenLate)
          {
              <span class="badge bg-success">🌙 Open late</span>
          }
      </div>
      <div class="card-footer">
          <a href="/Trucks/Details/@Model.Id">Details</a>
      </div>
  </div>
  ```

  </details>

- [ ] ⚠️ **A brand-new `.cshtml` stops `dotnet watch` and waits for you** — it prints `Restart is needed to apply the changes.`, then `Do you want to restart your app?` with `Yes (y) / No (n) / Always (a) / Never (v)`. **Answer `a`.** Until you answer it rebuilds nothing, so the card grid you paste next never appears — on files that are perfectly correct
- [ ] **Point at line 1**: `@model Truck` — *"one truck, not a list. A partial is strongly typed exactly like a page, and that one line is what turns `@Model.Name` from a guess into something the editor can check"*
- [ ] Three things while it's on screen: *"name will be a file name, not a path"* (`Views/Shared/` is searched) · underscore in, `.cshtml` out · **`<partial />` is a tag helper** — callback to `_ViewImports` in §2
- [ ] Replace **all of** `Views/Trucks/Index.cshtml` — **paste**:

  <details><summary>📋 paste: Index.cshtml, table → card grid</summary>

  ```html
  @model List<Truck>
  @{
      ViewData["Title"] = "Trucks";
  }

  <h1>Curbside</h1>
  <p class="text-muted">@Model.Count trucks on the street.</p>

  <div class="row row-cols-1 row-cols-md-3 g-4">
      @foreach (var truck in Model)
      {
          <div class="col">
              <partial name="_TruckCard" model="truck" />
          </div>
      }
  </div>
  ```

  </details>

- [ ] Six cards, three across. **`model="truck"` is the handoff** — the loop variable goes in, the partial's `@Model` is that one truck
- [ ] 🎞️ **GO TO SLIDE 9** — *The page and the partial disagree*. This is the confusing bit; say it to the slide
- [ ] Say the mismatch out loud: *"the page's model is `List<Truck>`, the partial's is `Truck`. They don't have to match. This is the part that confuses people"*
- [ ] Week-2 callback: `row-cols-md-3` is *"the card grid you already know, finally pointed at real data"*
- [ ] Now the second location — at the **bottom** of `Views/Trucks/Details.cshtml`, below the "Back to all trucks" link — **paste**:

  <details><summary>📋 paste: "Also in this city" panel</summary>

  ```html
  @{
      var alsoHere = TruckData.All.Where(t => t.City == Model.City && t.Id != Model.Id).ToList();
  }

  @if (alsoHere.Count > 0)
  {
      <h2 class="h5 mt-4">Also in @Model.City</h2>
      <div class="row row-cols-1 row-cols-md-3 g-4">
          @foreach (var other in alsoHere)
          {
              <div class="col">
                  <partial name="_TruckCard" model="other" />
              </div>
          }
      </div>
  }
  ```

  </details>

- [ ] `/Trucks/Details/1` (Roll Models, Madison) → **"Also in Madison: The Gyro Wheel"**, rendered by the same card file
- [ ] `TruckData` resolves in the view because of `@using Curbside.Models` in `_ViewImports` — **that's §2's file paying off**
- [ ] `/Trucks/Details/5` (Pierogi Party, alone in Stevens Point) → no panel. The `@if` guard. *"'What if there are none' is a question worth always asking"*
- [ ] **Put the details tab back on `/Trucks/Details/1`** — it's still on `/Trucks/Details/5`, which has no panel and so no card to watch change

### One file, two pages

- [ ] 🎯 **THE MOMENT** — open `_TruckCard.cshtml`, change one obvious thing (`text-primary` on the title, or an emoji), save, and refresh **both** `/Trucks` and `/Trucks/Details/1`. **One edit, both pages.** Stop talking for a second and let it land
- [ ] **✓ CHECKPOINT:** the room can say the difference between a layout and a partial — one wraps around, one drops inside

## Lab C · Task 4, one card on two pages — 14 minutes

- [ ] *"The same three steps: create the partial, declare its model, render it. The code is all in the README to paste. What matters is where the card ends up, which is two different pages"*
- [ ] ⚠️ **Say that their second call site is different from yours.** Curbside's card goes on the index *and* the "Also in this city" panel — that panel works because two trucks share Madison. **No two cryptids share a region**, so it would be empty on every details page. Their second spot is the **home page**, featuring one creature. *"Same move, same partial, different second home — because a partial goes wherever you want it, which is the entire point."* Without this line they'll look for an Also-in panel that can't exist
- [ ] ⚠️ *"It is a new `.cshtml`, so terminal 1 stops and asks to restart. Answer `a`"*
- [ ] 👀 **Watch for:** the restart prompt waiting in terminal 1. `model="cryptid"` left off, so the partial gets the whole list. A misspelled file name. **Sweep the room for check 4** — it's tonight's target
- [ ] **Stop:** the note after **Task 4**. Where they should be: **`Passed: 4`**, and one edit to the card showing up on both pages

## ☕ Break

## 4 · Sections *(slides 10–11)*

- [ ] 🎞️ **GO TO SLIDE 10** — *The placeholder that was always there*
- [ ] Scroll to the last line inside the layout's `<body>` — *"we have scrolled past this for three weeks"*:
  ```html
  @await RenderSectionAsync("Scripts", required: false)
  ```
- [ ] *"`@RenderBody()` is the one required, unnamed placeholder. This is an optional, named one"*
- [ ] Add to the bottom of `Views/Trucks/Details.cshtml` — **type it**:
  ```html
  @section Scripts {
      <script>
          console.log("Truck file loaded: @Model.Name");
      </script>
  }
  ```
- [ ] Refresh `/Trucks/Details/2`, **View Source**, scroll to the bottom: the script is **below the footer and below jQuery** — not where you typed it. *"The layout decided where it goes"*
- [ ] Open the console: `Truck file loaded: Cheese Curd Cartel`. **The section can see the model** — it's still Razor, still in the view's context
- [ ] Load `/Trucks` and View Source: nothing extra. Optional means optional. *"That JavaScript block serves a single view. If we wanted to add JavaScript to serve all views, where would it go?"*
- [ ] **The answer is the line directly above.** Back in `_Layout.cshtml`, `~/js/site.js` sits immediately above the `RenderSectionAsync` line: *"site-wide JavaScript goes in the layout. That one has been loading on every page since week 3, and nobody has looked at it"*

### Break it #4 — `required`

- [ ] 🎞️ **GO TO SLIDE 11** — *`required: false`*. **The slide asks it** — *"which of the two pages breaks?"* Ask, then change the line
- [ ] In `_Layout.cshtml`, change `required: false` → `required: true`, save
- [ ] Visit `/Trucks` (no section) → **500**:
  ```
  InvalidOperationException: The layout page '/Views/Shared/_Layout.cshtml' cannot find
  the section 'Scripts' in the content page '/Views/Trucks/Index.cshtml'.
  ```
- [ ] Now visit `/Trucks/Details/2` → **still works**, because that page has the section. *"Same layout, two pages, one broken. That's what `required` means"*
- [ ] **RESTORE `required: false`** ⚠️
- [ ] 🔗 **Say the week-6 line now.** Open `Views/Shared/` and point at `_ValidationScriptsPartial.cshtml`, sitting there unused: *"a partial, meant to be rendered inside a Scripts section. Next week you build a form, and tonight's two ideas do a real job together"*
- [ ] **✓ CHECKPOINT:** everyone can say why scripts belong in a section rather than in the middle of the page

## Lab D · Task 5, a script for one page — 5 minutes

- [ ] *"One block at the bottom of your Details view. Then check two things: the console on a details page, and View Source on the index, where the script should not be"*
- [ ] Name the exact string the check wants: `Cryptid file loaded`
- [ ] 👀 **Watch for:** the `<script>` typed in the page without the `@section` around it — it runs, and check 5 stays red
- [ ] **Stop:** the note after **Task 5**. Where they should be: **`Passed: 5`**

## 5 · Bootswatch — one link, whole site *(slides 12–14)*

- [ ] 🎞️ **GO TO SLIDE 12** — *Bootswatch*
- [ ] ⚠️ **Say both halves before you touch it:** *"delete the old Bootstrap link — do not add a second one — and hard-refresh afterwards, or a cached stylesheet will look exactly like it did not work"*
- [ ] Open [bootswatch.com](https://bootswatch.com) on the projector and scroll the themes for ten seconds
- [ ] Frame it: **not a different framework — the same Bootstrap, recompiled with different variables.** Every class from week 2 still works
- [ ] In `_Layout.cshtml`, **replace** the Bootstrap line:
  ```html
  <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.min.css" />
  ```
  with:
  ```html
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootswatch@5.3.3/dist/united/bootstrap.min.css" />
  ```
- [ ] **Hard-refresh** (⌘⇧R / Ctrl+Shift+R). Whole site, different site
- [ ] ⚠️ **Hard-refresh at every single swap.** A cached stylesheet looks exactly like "it didn't work" and will eat five minutes if you let it
- [ ] Swap the theme name only — `vapor`, then `darkly` — hard-refreshing each time. *"One path segment"*

### Three things about that line

- [ ] 🎞️ **GO TO SLIDE 13** — *Three things about that line*
- [ ] **The slide has the three; these are the words:** *"the version is pinned on purpose — it has to match the Bootstrap already sitting in wwwroot/lib, so a version number in a CDN URL is not decoration. This link replaces that one, it does not join it — leave both in and they fight, and the lab checks for exactly that. And only the CSS moved: the local Bootstrap bundle is untouched, so dropdowns still work"*

### The navbar needs a word

- [ ] 🎞️ **GO TO SLIDE 14** — *Your Bootstrap still works*
- [ ] The navbar looks wrong on a dark theme — because the template hard-coded it. Fix it inside the `<nav>` you already have:
  ```html
  <nav class="navbar navbar-expand-sm navbar-toggleable-sm navbar-dark bg-primary mb-3">
  ```
  and drop `text-dark` from each `nav-link`
- [ ] **The reassurance, said out loud:** *"your Bootstrap knowledge is intact. The theme changed the variables. These are the same utility classes from week 2 and you still steer them"*
- [ ] **Week-2 callback:** *"you put a CDN link in one HTML file and styled one page. Same link tonight, and it styled a whole site — because now you know which file every page comes from"*
- [ ] **✓ CHECKPOINT:** the payoff has landed. Everyone wants to go pick a theme, which is exactly the right mood for the lab

## Lab E · Task 6, a theme — 10 minutes

- [ ] *"Last block, and it has no stop. Pick a theme, take the link tag from the README, and change the theme name in it. Delete the old Bootstrap line"*
- [ ] ⚠️ *"Hard-refresh after every swap"*
- [ ] Anyone still on task 4 finishes that first. *"The theme can wait for homework. The card is the one to finish in here"*
- [ ] 👀 **Watch for:** both stylesheet links left in. A theme that "didn't change" — hard-refresh. A white navbar on a dark theme — the note under task 6 has the fix
- [ ] **No stop.** This block runs until the wrap-up. Where they should be: **`Passed: 6`**, or **`Passed: 4`** with the rest going home

## 6 · Wrap-up, after the lab *(slide 15)*

- [ ] 🎞️ **GO TO SLIDE 15** — *Tonight, in one picture*. Walk the shell diagram once, top to bottom
- [ ] Homework: **their own app gets the same five moves**
- [ ] 🔗 Week 6: *"the shell holds a **form**"* — and `_ValidationScriptsPartial.cshtml` stops being a mystery
