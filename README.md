# .NET Web Development — 16-Week Course

Full-stack web development with **ASP.NET Core MVC on .NET 10**, **Entity Framework Core**, **SQL Server**, **ASP.NET Core Identity**, and **Bootstrap 5**, ending with an introduction to **Web API**.

**Format:** 16 weeks · 1 meeting/week · 3 hours 45 minutes per session
**Prerequisite:** C# programming course

## Course Map

| Week | Topic | Folder | Status |
|------|-------|--------|--------|
| 1 | Course intro, environment setup, rapid JavaScript refresher (fundamentals, arrays/objects, DOM & fetch highlights) |  [`week-⁠01/`](week-01/) | ✅&nbsp;Ready |
| 2 | Bootstrap 5: grid, components, utilities; Bootswatch themes; Google Fonts; build & deploy a static site to GitHub Pages |  [`week-⁠02/`](week-02/) | ✅&nbsp;Ready |
| 3 | How the web works (HTTP, client/server); ASP.NET Core MVC fundamentals: project anatomy, MVC pattern, first controller & view; first deploy to Azure App Service | [`week-⁠03/`](week-03/) | ✅&nbsp;Ready |
| 4 | Routing, controllers, passing data to views; Razor syntax deep dive | [`week-⁠04/`](week-04/) | ✅&nbsp;Ready |
| 5 | Razor layouts & partials: the site shell — applying the Bootstrap you already know; Bootswatch swap in `_Layout.cshtml` | [`week-⁠05/`](week-05/) | ✅&nbsp;Ready |
| 6 | Models, forms, model binding, validation (data annotations); POST-Redirect-GET | [`week-⁠06/`](week-06/) | ✅&nbsp;Ready |
| 7 | EF Core + SQL Server: DbContext, migrations, seeding; pointing deployed apps at the school SQL Server | [`week-⁠07/`](week-07/) | ✅&nbsp;Ready |
| 8 | EF Core CRUD: scaffolding and reading generated code, async actions, edit & delete, adding a column to a live table | [`week-⁠08/`](week-08/) | ✅&nbsp;Ready |
| 9 | EF Core relationships (1-many, many-many), LINQ queries, ViewModels | [`week-⁠09/`](week-09/) | ✅&nbsp;Ready |
| 10 | Midterm project: extend your semester project into a finished build, tying weeks 3–9 together | [`week-⁠10/`](week-10/) | ✅&nbsp;Ready |
| 11 | ASP.NET Core Identity: registration, login, customizing IdentityUser | [`week-⁠11/`](week-11/) | ✅&nbsp;Ready |
| 12 | Identity pt. 2: roles, claims, `[Authorize]`, securing the app | [`week-⁠12/`](week-12/) | ✅&nbsp;Ready |
| 13 | Intro to Web API: controllers vs. minimal APIs, JSON, testing endpoints | [`week-⁠13/`](week-13/) | ✅&nbsp;Ready |
| 14 | Consuming your API with JavaScript fetch; production concerns (config, secrets); 🤝 in-class pair lab: branch → pull request → review → merge conflict | [`week-⁠14/`](week-14/) | ✅&nbsp;Ready |
| 15 | ⚡ **Flex week** — polish topics: TempData, paging/filtering/search, with dependency injection & services as a lab stretch. *No homework, and the first thing to give way*: lose a session anywhere before it, or run a 15-week semester, and it is skipped. Nothing depends on it, and its topics live on as stretch goals | [`week-⁠15/`](week-15/) | ✅&nbsp;Ready |
| 16 | Final project work & presentations *(individual)* | [`week-⁠16/`](week-16/) | ✅&nbsp;Ready |

> [!IMPORTANT]
> **The semester project starts in week 4.** Week 4's homework has each student build a list-and-details site on a topic they choose, and every week after that extends *that same app*: a real layout and theme (5), forms and validation (6), the hard-coded list moves into SQL Server (7), full CRUD (8), a second related table (9), and the midterm builds on whatever they've got. Choose the topic with week 9 in mind — it needs to support a second, related list.
>
> **Every graded artifact in this course is individual** — including the final project. Team git (branching, pull requests, code review, resolving a merge conflict) is taught in week 14's **in-class lab**, on a throwaway repo, where it costs nobody points and nobody's own project gets touched.

## How to use this repo

**Tap/click a week folder** (or the link in the course map above) — each one opens to its own index page with the documents in the order you use them.

**Students: you read this repo in your browser — there is nothing here to clone.** The code you copy each week lives in **[dotnet-web-starters](https://github.com/jgrissom/dotnet-web-starters)**, which holds nothing but week folders. **Each week is one copy:** `git pull` it, copy the `week-NN` folder out to wherever you keep your projects, and work on the copy — never inside the clone. Slides are also hosted at **https://jgrissom.github.io/dotnet-web-dev/**.

**Instructors** — the weekly rhythm:

1. **Prep (before class):** read `lesson-plan.md` for the timed agenda, then skim `lecture-notes.md` — the expanded, speakable version of the slides, with asides and a troubleshooting appendix.
2. **In class:** present the slides — `slides.md` in VS Code with the **Marp for VS Code** extension, the exported `slides.html` in any browser (`F` for fullscreen, arrow keys — works offline), or the hosted Pages site. Keep `lecture-notes.md` open on a second screen as your script.
3. **After class:** `homework.md` is the assignment. Lab answer keys live in the **private** [dotnet-web-dev-answer-keys](https://github.com/jgrissom/dotnet-web-dev-answer-keys) repo — never in this one.
4. **Drafting future weeks:** work on a branch; merge to `main` when the week goes live. Everything on `main` is public immediately.
5. **Lost a session, or a short semester?** Week 15 is the designated flex week — it is last on purpose, so skip it and week 16 stays put. It carries no homework, and nothing is written to depend on it.

## Weekly Package

Each `week-NN/` folder contains:

- `README.md` — index for that week: what's here, in what order
- `lesson-plan.md` — timed instructor agenda for the 3h45m session *(instructor)*
- `slides.md` — slide deck in GitHub-flavored markdown, one slide per `##` section, Marp-enabled *(projected)*
- `slides.html` — standalone exported deck for presenting. Regenerated **automatically** by the `Export and publish slide decks` workflow whenever a `slides.md` is pushed; decks are also published to **https://jgrissom.github.io/dotnet-web-dev/**
- `lecture-notes.md` — full lecture content with code examples *(instructor script)*
- `lab/README.md` — in-class lab instructions. The starter code it tells you to copy lives in [dotnet-web-starters](https://github.com/jgrissom/dotnet-web-starters) *(answer keys live in the private answer-keys repo)*
- `homework.md` — assignment due before the next session *(student-facing)*

## Toolchain

- .NET 10 SDK (LTS)
- VS Code with the **C#** extension (projects are created/run with the `dotnet` CLI; no C# Dev Kit)
- VS Code **SQL Server (mssql)** extension — no local SQL Server install; students connect to the **school SQL Server** (externally accessible, each student has their own account) for both dev and deployed apps
- A modern browser with dev tools (Chrome/Edge recommended)
- Git + GitHub account
- **Azure for Students** account (free — students activate it in week 3)

## Deployment story

Nothing in this course stays on localhost — every assignment ships:

| What | Where | Starting |
|------|-------|----------|
| JavaScript review work (weeks 1–2) | **GitHub Pages** | Week 1 homework |
| All .NET homework (MVC, Identity, API) | **Azure App Service** (VS Code Azure extension / `az webapp up`) | Week 3 homework |
| Databases (dev **and** deployed) | **School SQL Server** — externally accessible, per-student accounts | Week 7 |
