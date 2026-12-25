# Week 3 Demo Script — CommonGrounds goes dynamic

Terminal + VS Code cue sheet, in lecture order, keyed to the slides. Type the *first* instance of every pattern; paste the rest from here.

> [!TIP]
> **Clickable version:** [the hosted script](https://jgrissom.github.io/dotnet-web-dev/week-03/demo/script.html) — checkboxes survive refreshes; Reset button for next run.

> [!TIP]
> **This sheet is the running order. The deck is a prop it tells you to pick up.**
>
> What you are showing has two states and you swipe between them: **the slides**, or **VS Code and the browser side by side** (so the editor, the page and the terminal are all visible together — those never need a swipe between them). This sheet stays private on your laptop or tablet.
>
> **🎞️ means swipe to the slides.** Every 🎞️ line says the same thing: *put that slide up, talk to it.* There are no exceptions and no cue that means "not yet" — if a slide would give away a punchline, its cue is further down, at the moment it's due. Everything that isn't a 🎞️ line happens in the other state, so **you don't need a cue to come back** — the next ordinary bullet is what to do there.
>
> Lost your place? **The nearest 🎞️ above you is the slide that should be showing** — and every slide's footer names the section and beat of this sheet it belongs to, so you can go the other way too.

## 0 · Before class

**The set, at curtain:**

```
dotnet-web-dev-course/
└─ instructor/
   └─ week-03/
      └─ first-flight/         ← the lab starter, untouched, for Labs A and B
                               ← §2a creates CommonGrounds.Web beside it, live
```

Tonight's demo app does not exist yet — building it in front of the room *is* §2a. The only thing in the folder before you start is the lab starter, which you don't open until Lab A. **Every week keeps its own folder here**, so nothing is ever deleted to make room for the next one.

- [ ] **Make tonight's folder** (harmless if it's already there):
  ```bash
  mkdir -p ~/Repos/dotnet-web-dev-course/instructor/week-03
  ```
- [ ] ⚠️ **Rehearsed already? Clear just this week's app**, or §2a's `dotnet new mvc` refuses a folder that already holds a project:
  ```bash
  rm -rf ~/Repos/dotnet-web-dev-course/instructor/week-03/CommonGrounds.Web
  ```
  💡 **Check it took:** `ls ~/Repos/dotnet-web-dev-course/instructor/week-03` shows **no `CommonGrounds.Web`**. `first-flight` being there is fine — that's the next step's job.
- [ ] **Have the lab starter ready too — Labs A and B walk the room through it.** A copy of week 3's starter, renamed exactly as students rename theirs:
  ```bash
  rm -rf ~/Repos/dotnet-web-dev-course/instructor/week-03/first-flight
  cp -R ~/Repos/dotnet-web-starters/week-03 ~/Repos/dotnet-web-dev-course/instructor/week-03/first-flight
  ```
  💡 **Check it took:** from that folder, `dotnet test FirstFlight.Checks` ends `Failed: 5, Passed: 1` — the state the room will be in. ⚠️ **Re-run those two lines after any rehearsal**, or Lab A opens on a starter you already fixed and the first beat has nothing to show
- [ ] **Have VS Code's Open Folder dialog land somewhere sane** — open `~/Repos/dotnet-web-dev-course/instructor/week-03` once beforehand so the picker starts there in §2a and you aren't navigating your home directory on the projector
- [ ] **Teaching profile in VS Code** (gear, bottom-left → **Profiles** → *Teaching*): C# and mssql extensions only, **no C# Dev Kit** — so your editor matches theirs pixel for pixel, with no Solution Explorer they don't have. Bump both font sizes **in that profile** so they stick: `terminal.integrated.fontSize` (start around **18** — §2 and §4 are read from the terminal all night) and `editor.fontSize` (around **16**)
- [ ] **Say it before you start: *"lids down while I demo — after each part, you do the same thing to First Flight."*** You build *CommonGrounds*; their lab is *First Flight*. **The predict-then-run beats are where they participate**
- [ ] Azure app name chosen (`cg-web-XXXX`); logged out of `az` if demoing the login
- [ ] **[Common Grounds Coffee](https://jgrissom.github.io/dotnet-web-dev/week-02/demo/) open in a tab for §1** — the finished coffee shop from week 2's demo. ⚠️ **Slide 3's example request is a `GET` for this exact page** (`GET /dotnet-web-dev/week-02/demo/`, `Host: jgrissom.github.io`), so the panel you open in §1 shows the very request the slide just described — say so when you get there

**🖥️ On screen, at curtain** — checklist above done, this is what the room walks in to; tonight's app does not exist yet:

- **VS Code** — nothing open. §2a creates `CommonGrounds.Web` live, and the Open Folder dialog is pre-landed on `~/Repos/dotnet-web-dev-course/instructor/week-03` so the picker starts there
- **Browser** — one tab on week 2's finished Common Grounds page, which is the exact request §1 opens the Network panel on

## 1 · Real HTTP in DevTools *(slides 2–5)*

### The exchange, live

- [ ] 🎞️ **GO TO SLIDE 2** — *Tonight: the pivot*
- [ ] **Land the word *pivot*:** *"two weeks on the client. Tonight we add the server."*
- [ ] ⚠️ **Say what *pivot* does not mean, because the word oversells it:** *"From tonight you write both: the C# that answers the request, and the HTML that goes back. That is what the V in MVC is — week 5 you style it, week 6 you put a validation script on it."*
- [ ] 🎞️ **GO TO SLIDE 3** — *HTTP is just text*
- [ ] **The slide is the wire; the panel is a picture of it:** *"that is what actually travels — a verb and a path going out, a status and a body coming back. Everything I am about to open in DevTools is a nicer drawing of exactly these two blocks"*
- [ ] On the **Common Grounds** tab — week 2's coffee shop, already open from §0: F12 → **Network Tab** → refresh browser
- [ ] 🎯 **Point at the top request and tie it to the slide you just showed:** *"that first line is the slide. Same verb, same path, same host — except this one actually happened, three seconds ago, because I pressed refresh"*

### Verbs and status codes

- [ ] 🎞️ **GO TO SLIDE 4** — *Verbs*, then find the verb live in the panel
- [ ] **The third column is a calendar — say it:** *"every request in that panel tonight is a GET. POST turns up in week 6 when we build forms, and PUT and DELETE not until the Web API in week 13. One verb carries the whole night"*
- [ ] In your web browser dev tools Network Tab, click the first request → **Headers**: *"there's the verb, the path, and the status"*, `content-type: text/html`
- [ ] 🎞️ **GO TO SLIDE 5** — *Status codes*
- [ ] **Read the right-hand column, not the codes:** *"two of these are promises. There will be a 404 tonight and I will cause it on purpose. And a 500 means my C# threw — that one is always the server's error, never the browser's"*
- [ ] Status says **`304` instead of `200`?** Even better — that's the browser asking "changed since last time?" and the server answering "use your cached copy" (no body sent). Hard-refresh (**Ctrl/Cmd+Shift+R**) to force a full `200` — show both, name the difference
- [ ] Click a CSS file's request: *"same anatomy, different `Content-Type`"* — *everything* is this exchange
- [ ] Type a garbage path (`…/demo/nope.html`) → **404** in the list, red. *"Status codes are clue #1"*
- [ ] **✓ say it:** *"two weeks of 'the browser asks' — tonight we build the thing that answers"*

## 2a · Create it and run it *(slide 6)*

### Two commands

- [ ] 🎞️ **GO TO SLIDE 6** — *Two commands to a working site*
- [ ] **The second command is the one that changes the day:** *"`dotnet new mvc` builds it, `dotnet watch` runs it and restarts on every save. If you used Live Server last week, it is that loop, ported to C#. And read the first bullet — a styled, working site before either of us writes a line of code"*
- [ ] **VS Code → File → Open Folder** → navigate to `~/Repos/dotnet-web-dev-course/instructor/week-03`, then use the dialog's **New Folder** button to create **`CommonGrounds.Web`** *inside* it — and open **that**, not `week-03` itself
  - ⚠️ **The folder you open becomes the project name** — that's what slide 6's comment means by *name = folder name*. Open `week-03` by mistake and the next command builds `week-03.csproj`, with `namespace week_03` in `HomeController.cs` and `@using week_03` in `_ViewImports.cshtml`. All three are on the projector during the anatomy tour, and slide 7 says `CommonGrounds.Web/`
  - 💡 **Done it anyway?** Quickest recovery is to delete what got scaffolded and redo it — renaming a project means the `.csproj`, the namespaces and `_ViewImports.cshtml`, which is not a thing to do in front of the room
- [ ] Integrated terminal:
  ```bash
  dotnet new mvc --no-https
  dotnet watch
  ```
- [ ] Browser opens → a working, styled site from **two commands**. Let that breathe *(the slide behind you says two — don't say three)*

## Lab A · Setup — 8 minutes

- [ ] **Say how the lab works, once:** *"The lab comes in five short blocks. After each part of my demo, you do the same thing to your own app, First Flight. Every block but the last ends at a note in the lab README that says In class, stop here"*
- [ ] ⚠️ **Leave `CommonGrounds.Web` open and `dotnet watch` running in it — you come back to it.** For everything in the lab blocks use a **second VS Code window**: `File → New Window`
- [ ] Show **what done looks like** — the answer key **on your own machine**, in `~/Repos/dotnet-web-dev-answer-keys/week-03/lab/solution`, opened in that second window: `dotnet run --project FirstFlight.Web`, then in a second terminal `dotnet test FirstFlight.Checks`, printing **6 / 6**. Under a minute, a target not a walkthrough. **Nothing is deployed for this** — putting theirs on Azure is the homework
- [ ] 🛑 **`Ctrl+C` the answer key before you go any further.** It and the starter are the same project, so they want the **same port** — leave it running and the next command dies on `Failed to bind to address http://127.0.0.1:5185: address already in use`. Stopping it also means only one First Flight is on screen: two of them, near-identical, is how you edit one and refresh the other's tab and debug a file that was already right
- [ ] **Then show the first run — on a copy of *their* starter.** In the same second window, open `instructor/week-03/first-flight` and say which is which: *"that was the finished one. This is exactly what you're about to copy out — same six checks, none of them done"*
- [ ] **Terminal 1 — the app.** Browser opens:
  ```bash
  dotnet watch --project FirstFlight.Web
  ```
- [ ] **Terminal 2 — the checks.** The `+` in the terminal panel. **Stay in `first-flight`; don't `cd` anywhere:**
  ```bash
  dotnet test FirstFlight.Checks
  ```
- [ ] **`Failed: 5, Passed: 1`.** ⚠️ **This is the moment two terminals makes sense, so say it here rather than as a rule:** *"the first terminal never gave me a prompt back — `dotnet watch` is still running in it. That's not a preference, it's why you need a second one"*
- [ ] ⚠️ **Name the error they'll hit, before they hit it:** run the checks from inside `FirstFlight.Web` and you get `MSBUILD : error MSB1009: Project file does not exist.` — *"that one means you're in the wrong folder. `cd ..` and run it again"*
- [ ] **Name tonight's target:** *"six checks, and the first one is free — it only proves the harness runs. Tonight I want you at four. Anything after that, and the deploy, is the homework"*
- [ ] 💡 **Nothing in the lab is collected** — worth saying once, because it changes how they use the checks: *"I never run `dotnet test` on your repo. The points come from the deployed site. This is how you get there, not what I grade"*
- [ ] 👀 **Watch for:** `week-03` opened from inside the clone. One of the two project folders opened instead of `first-flight`. A copy with no second terminal
- [ ] **Stop:** the note at the end of **Setup**. Where they should be: `dotnet test` prints **`Passed: 1`**, and the app is running in terminal 1

## 2b · Tour it *(slides 7–8)*

### The anatomy tour

- [ ] **Back to the `CommonGrounds.Web` window** — it's still running

- [ ] 🎞️ **GO TO SLIDE 7** — *Project anatomy* · *"let's take a look at the project anatomy"*. The folder map is on it; now walk the real thing
- [ ] **Anatomy tour in VS Code** (keep `dotnet watch` running): `Controllers/HomeController.cs` → `Views/Home/` → `Views/Shared/_Layout.cshtml` (point at the navbar markup — *"bootstrap classes, recognize them?"*) → `wwwroot/lib/bootstrap` (*"the locally bundled delivery I promised"*)
- [ ] Prove the loop: in `Views/Home/Index.cshtml` change `Welcome` → `Common Grounds, now with a server` → save → browser refreshes itself (`dotnet watch`!)

### Program.cs, five acts

- [ ] 🎞️ **GO TO SLIDE 8** — *`Program.cs` — a five-act story*
- [ ] **Point at the five numbers on the slide first**, then open the real file and walk them. *"Five acts. Every ASP.NET app you ever open starts with these"*
- [ ] Open `Program.cs`, narrate the **five acts** — full script below; point at `builder.Build()` as the dividing line ("above: describing an app · below: configuring a real one")

  <details><summary>🎭 The *"five-act narration"* (read-aloud)</summary>

  1. **The shopping list** (`CreateBuilder` → `AddControllersWithViews`) — *"we're starting a list of what this app will need; MVC goes on the list. Nothing is running — this is a recipe."*
  2. **Build the machine** (`builder.Build()`) — *"now a real web server is assembled from that list. Everything below configures a machine that exists."*
  3. **The gauntlet** — *"every request walks this pipeline in order. In *production* a crash shows a friendly error page — in dev you *want* the raw stack trace, that's the `if`. `UseRouting` reads the URL and decides where it's headed. `UseAuthorization` is the bouncer — bored until week 11, nobody has badges yet. `MapStaticAssets`: asking for a file in `wwwroot`? Just hand it over — that's how Bootstrap's CSS gets served with zero C#."*
  4. **The map** 🥁 — *"`MapControllerRoute` — the headliner. This one `pattern` turns URLs into method calls. The rest of tonight lives inside those braces."*
  5. **Open the doors** (`app.Run()`) — *"start listening, forever. Everything above was setup; this line *is* the server."*

  *(**Not in this file** — a fresh `dotnet new mvc` has no `public partial class Program { }`. Their **lab starter** does, and the lab README tells them to leave it alone, so expect the question during the lab rather than here: "it lets the checks project see the app.")*

  </details>
- [ ] **✓ CHECKPOINT:** app running, room has seen every folder earn its name

## Lab B · Task 2, make it yours — 7 minutes

- [ ] **In your First Flight window, run the loop once for them.** Read check 2's failure off the screen — it says what it *wanted*, not just that it broke:
  ```
  the home page doesn't say "First Flight" anywhere. That's task 2, and it's two edits: …
  ```
- [ ] **Fix it in front of them:** the navbar brand in `Views/Shared/_Layout.cshtml` and the `<h1>` in `Views/Home/Index.cshtml`, both to **First Flight**. Save — **the browser updates itself.** Point at that; it's `dotnet watch` earning its keep
- [ ] **Terminal 2 again:** `dotnet test FirstFlight.Checks` → check 2 goes green. *"One check. That's the whole rhythm — read the red, change one thing, run it again"*
- [ ] *"Now the same on yours. Two files: the layout, and the home page"*
- [ ] **Close your First Flight window when they start**, `Ctrl+C` in terminal 1 first — you're done with it until the last block, and only `CommonGrounds.Web` should be on screen for the next part
- [ ] 👀 **Watch for:** one edit made and not the other. **Check 2 goes green after either one**, so look at their page: the navbar and the heading should both say First Flight. The checks typed into terminal 1, where nothing happens
- [ ] **Stop:** the note after **Task 2**. Where they should be: **`Passed: 2`**

## ☕ Break

## 3a · The MVC journey: Menu *(slides 9–12)*

### Routing, predicted

- [ ] 🎞️ **GO TO SLIDE 9** — *The request's journey*
- [ ] 🎯 **Trace the arrow with your finger — this is the whole night in one picture:** *"URL comes in, routing picks a method, the method picks a view, HTML goes out. Everything after tonight is detail on top of this"*
- [ ] 🎞️ **GO TO SLIDE 10** — *Routing: the pattern decoded*. **The slide is the exercise:** it maps four URLs to a class and a method, and its last line says one of them 404s without saying which. **Take the rows in order — read the URL aloud, ask the room whether it loads or 404s, and only then type it in the browser**
  - 🎯 **`/Menu` is the one you type, and it's worth slowing down for.** *(Row 4 would 404 for the same reason — you don't try it.)* The table is not wrong: routing really does resolve `/Menu` to `MenuController.Index()`. There is just no such class yet — you write it on the next slide. *"Routing worked. It found the address and knocked. There was nobody home"*
- [ ] Predict-then-run the routing table with URLs in the browser: `/` · `/Home/Privacy` · then `/Menu` → **404!** ("no `MenuController` exists — yet")

### The controller

- [ ] 🎞️ **GO TO SLIDE 11** — *Controllers and actions*
- [ ] **Two bullets, and the second is the one that matters:** *"an action is just a public method. And there is no wiring, no registration, no config file — convention over configuration. That word `Menu` in the URL is what finds this class"*
- [ ] Create `Controllers/MenuController.cs` — **type it**:
  ```csharp
  using Microsoft.AspNetCore.Mvc;

  namespace CommonGrounds.Web.Controllers;

  public class MenuController : Controller
  {
      public IActionResult Index()
      {
          ViewData["Title"] = "Menu";
          return View();
      }
  }
  ```
- [ ] Refresh `/Menu` → **a 500 and a stack trace: no view.** Read the error out loud — it names both places it looked, `/Views/Menu/Index.cshtml` and `/Views/Shared/Index.cshtml`. Convention, visible *"looking for a view called Index"*

### The view

- [ ] 🎞️ **GO TO SLIDE 12** — *Views and Razor — first taste*
- [ ] **Point at the `@`** — *"that is the only new character on the slide. Everything around it is ordinary HTML"*
- [ ] Create `Views/Menu/Index.cshtml` — **type it**:
  ```html
  @{
      ViewData["Title"] = "Menu";
  }
  <h1>Today's Menu</h1>
  <p>Espresso · Cold brew · Chai — proper data arrives in week 7.</p>
  ```
- [ ] ⚠️ **A brand-new `.cshtml` is the one edit hot reload can't apply** — `dotnet watch` stops and asks **`Do you want to restart your app? Yes (y) / No (n) / Always (a) / Never (v)`**. **Answer `a`.** Miss it and `/Menu` still shows *"The view 'Index' was not found"* — byte-identical to the beat you just did, so you'd be debugging a file that is already correct, in front of the room. **No prompt? Press `Ctrl+R` in the watch terminal**
- [ ] `/Menu` works. **✓ say it:** *"URL → method → view, and nobody registered anything anywhere"*
- [ ] View Source on `/Menu`: no Razor in sight — the server rendered pure HTML

## Lab C · Tasks 3 and 4, a page of your own — 8 minutes

- [ ] *"An action and a view called About, on the Home controller you already have. Then a link to it in the navbar. The Privacy page is your example for both"*
- [ ] ⚠️ *"When you create the view, look at terminal 1. It stops and asks if you want to restart your app. Answer `a`"*
- [ ] 👀 **Watch for:** *The view 'About' was not found* with the file right there — the prompt is waiting in terminal 1. `About.cshtml` created in `Views/Shared/` or in a new folder instead of `Views/Home/`
- [ ] **Stop:** the note after **Tasks 3 and 4**. Where they should be: **`Passed: 4`** — tonight's in-class target. **Sweep the room here**

## ☕ Break

## 3b · The MVC journey: a parameter *(slide 13)*

### A parameter

- [ ] 🎞️ **GO TO SLIDE 13** — *Passing data in*
- [ ] **Point at the parameter and the `??`** — *"the name in the query string has to match the name of the parameter. That is the entire mechanism, and the `??` is what makes it optional"*
- [ ] Add to `MenuController` — **type it**:
  ```csharp
  public IActionResult Special(string? item)
  {
      return Content($"Today's special: {item ?? "espresso"}!");
  }
  ```
- [ ] Predict-then-run: `/Menu/Special?item=chai` → `/Menu/Special` → `/Menu/Special?item=oat%20milk%20latte`
- [ ] **✓ CHECKPOINT:** the room can trace `?item=chai` from URL bar to `string? item` to the response

## Lab D · Tasks 5 and 6, a parameter — 6 minutes

- [ ] *"The action I just wrote, with your words in it. It is called Hello, it takes a name, and it says stranger when nobody gives one"*
- [ ] 👀 **Watch for:** a parameter that isn't called `name`, so it's always `null`. `Hello` written in a new controller instead of `HomeController`
- [ ] **Stop:** the note after **Tasks 5 and 6**. Where they should be: **`Passed: 6`**, or still working — these two roll into the homework if the clock wins

## 4 · Ship it *(slides 14–15)*

### What Azure is

- [ ] 🎞️ **GO TO SLIDE 14** — *Azure App Service*
- [ ] 🎯 **The one-line difference is the whole reason for tonight:** *"GitHub Pages handed out files. App Service runs the C# — same kind of public URL, but now there is a process on the other end executing a method every time somebody asks"*
- [ ] (If demoing login) `az login` → school account → subscription table prints

### az webapp up

- [ ] 🎞️ **GO TO SLIDE 15** — *One command to the cloud*
- [ ] ⚠️ **Read the comment on the first line out loud before anything else:** *"inside the web project folder. `az webapp up` ships the folder you are standing in, and standing in the wrong one is the single most common way this goes wrong"*
- [ ] In the `CommonGrounds.Web` window, stop `dotnet watch`. From **inside** `CommonGrounds.Web/`:
  ```bash
  az webapp up --name cg-web-XXXX --sku F1 --os-type Linux \
    --runtime DOTNETCORE:10.0 --location northcentralus
  ```
> [!IMPORTANT]
> **While it churns (~2–3 min), set the room going first, then narrate.** The beats below are in order, and **the command finishes when it finishes** — you stop wherever you've got to, mid-sentence if need be.

- [ ] **Give them the task before you explain anything** — otherwise they watch a progress bar with you: *"open the deploy guide and do steps 1 and 2 — install the CLI, then log in. Stop there. Don't run the deploy command tonight; that one is homework, and I want you watching this one first"* *(the guide is [deploy-guide.md](../deploy-guide.md) — the URL is already on screen from the segment opener)*
- [ ] **What it's doing, in three moves:** *"it zips up the folder I'm standing in, ships it, and on the other end Azure is building a small Linux server to run it on. That third one is why this takes minutes instead of seconds"*
- [ ] **Why only the first one is slow:** *"most of this wait is the server being created, not my code being copied. Deploy the same app again later and it's much quicker, because the machine already exists"*
- [ ] **What the free tier buys, and what it costs:** *"F1 is free, and free means it falls asleep when nobody's using it. The first request after a nap takes about thirty seconds to wake it up. That's not a bug and it isn't your code — you'll all meet it"*
- [ ] 🎯 **The contrast worth landing while you have the time:** *"GitHub Pages put files on a server. This is renting a machine that runs a process — every request that arrives calls a C# method and waits for the answer"*
- [ ] **Still going?** Name what you're waiting for: *"it ends with a blob of JSON, and the one line I want out of it is the URL"*
- [ ] ⚠️ **If it fails on the name** — `--name` has to be globally unique across all of Azure. Change the digits and re-run; say what happened rather than hiding it, because it's the error most likely to hit them tonight
- [ ] URL prints → open it → **`/Menu/Special?item=victory`** on the projector
- [ ] **✓ the moment:** phones out — everyone loads *your* URL. C# they watched being written, answering the whole room's requests
- [ ] Segue to the last lab block: *"back to First Flight, for anything that is still red"*

## Lab E · Catch up — 6 minutes

- [ ] *"This is the last block, and it has no stop. Finish anything red. If you are at six, finish steps 1 and 2 of the deploy guide, so the homework starts at the deploy itself"*
- [ ] ⚠️ *"If you are at four, you are where I wanted you tonight. Five, six and the deploy are the homework"*
- [ ] **No stop.** This block takes whatever time is left before the wrap-up

## 5 · Wrap-up, after the lab *(slides 16–17)*

- [ ] 🎞️ **GO TO SLIDE 16** — *Before next week*. The homework
- [ ] **Land the last line:** *"the Cryptid Registry you built out of flat HTML in week 2 — next week you build it again in C#, and this time the pages come off a model"*
- [ ] 🎞️ **GO TO SLIDE 17** — *The semester, from tonight's summit*. Where the next thirteen weeks go
- [ ] 🎯 **Trace the chain, then land the last line:** *"browser, HTTP, routing, C#, HTML, Azure — every link in that chain ran on screen tonight, and the last one is your homework. Week 7 adds a database. Everything between here and there is refinement of a pipeline you have already watched work"*
