# Week 3 — Lesson Plan

**Topic:** How the web works; first ASP.NET Core MVC app; first Azure deploy
**Session length:** 3h 45m

> The pivot night: the biggest conceptual jump of the semester (client → server). Every segment ends with something *visibly working* — the demo app running, a URL binding to a method, code live on the internet. Momentum is the pedagogy tonight.

## Learning objectives

By the end of this session, students can:

1. Describe an HTTP request/response (verb, path, status code, body) and read one in DevTools.
2. Create and run an ASP.NET Core MVC app with `dotnet new mvc` / `dotnet watch`.
3. Trace a URL through the default route to a controller action and its view.
4. Add an action + view, and read a query parameter into an action.
5. Deploy an app to Azure App Service with `az webapp up`.

## Materials

- `slides.md` / `slides.html` — the deck (hosted at jgrissom.github.io/dotnet-web-dev)
- `lecture-notes.md` on your second screen — the script, with the troubleshooting appendix
- **Demo cue sheet:** [`demo/demo-script.md`](demo/demo-script.md) — keyed to slides ([clickable version](https://jgrissom.github.io/dotnet-web-dev/week-03/demo/script.html))
- [`deploy-guide.md`](deploy-guide.md) URL ready to put on screen for the Azure segment
- Terminal + VS Code (Teaching profile) ready; `~/Repos/dotnet-web-dev-course/instructor/week-03/` ready and empty — the demo app is created in it live
- Azure logged **out** before class if you want to demo the login flow honestly

## Timed agenda

| Time | Duration | Segment |
|------|----------|---------|
| 0:00 | 5 min | **Status check** *(deck on title slide)*. **No student work on the projector** — showing each other's apps starts in week 5. Tonight is triage: quietly collect anyone whose Azure activation (week 2 homework) failed and pair them with a neighbor for the deploy segment. That segment is the riskiest 40 minutes of the night; going in knowing who's blocked is worth more than a gallery. |
| 0:05 | 30 min | **How the web actually works** *(slides 2–5, demo §1)*. HTTP as text: request anatomy, response anatomy, verbs, status codes. Then DevTools Network tab on the hosted coffee page — real headers, real status codes. Land: 404 = routing, 500 = your code. |
| 0:35 | 12 min | **Your first server-side app** *(slide 6, demo §2a)*. `dotnet new mvc` → `dotnet watch` → working site. |
| 0:47 | 8 min | **Lab A · Setup** *(no slide)*. Launch with *what done looks like* — your finished copy running + `dotnet test` printing **6 / 6** — then the first run on a copy of their own starter: two terminals, `Failed: 5, Passed: 1`. It's the first week they run two terminals at once. **In-class target: checks 1–4 green** (brand, About, nav). Whatever they don't reach of checks 5–6, and the deploy, roll into homework by design — say so. **Stop at `Passed: 1`.** |
| 0:55 | 28 min | **Inside the app** *(slides 7–8, demo §2b)*. Anatomy tour (Controllers, Views, wwwroot — wave at bundled Bootstrap). Program.cs read as a story; the `pattern` line gets its drumroll. |
| 1:23 | 7 min | **Lab B · Task 2, make it yours**. You run the loop once first: read check 2's failure, fix the brand, re-run — the first red-to-green they see. Then they do it. **Stop at `Passed: 2`.** |
| 1:30 | 10 min | **☕ Break** |
| 1:40 | 35 min | **The MVC pattern** *(slides 9–12, demo §3a)*. The request's journey; routing table with predict-then-run URLs (include a 404); controllers/actions; Razor first taste + View Source proof. This is the load-bearing segment — protect it. |
| 2:15 | 8 min | **Lab C · Tasks 3 and 4, a page of your own**. An About action, its view, and the nav link — and the first restart prompt they answer themselves. **Stop at `Passed: 4`** — the in-class target. Sweep the room. |
| 2:23 | 10 min | **☕ Break** |
| 2:33 | 10 min | **A parameter** *(slide 13, demo §3b)*. A parameter-reading action, and `??` for the default. |
| 2:43 | 6 min | **Lab D · Tasks 5 and 6, a parameter**. **Stop at `Passed: 6`**, or wherever they are — these two can roll into homework. |
| 2:49 | 40 min | **To the cloud** *(slides 14–15, demo §4)*. What App Service is; then you deploy the demo app **live** while students work [`deploy-guide.md`](deploy-guide.md) steps 1–2 (install `az`, login) on their own machines. End with the demo app's Azure URL on screen — and phones out, everyone loads it. **Start a visible "working regions" list** (board/shared doc) — region availability varies per subscription, and the class crowd-sources the good ones within a week. |
| 3:29 | 6 min | **Lab E · Catch up**. Anything red, or steps 1–2 of the deploy guide. **No stop.** |
| 3:35 | 10 min | **Wrap-up** *(slides 16–17, demo §5)*. Homework: 6/6 + deploy + URL via Canvas. The summit slide: they now own the whole pipeline — browser → HTTP → routing → C# → HTML → Azure. |

## Instructor notes

- Demo from your **Teaching profile**; terminal font up for the projector. The demo app (`CommonGrounds.Web`) is created live in `~/Repos/dotnet-web-dev-course/instructor/week-03/` — different content from the lab on purpose.
- **The Azure segment is the riskiest 40 minutes** (network, logins, name collisions). Your deploy happens first so the room sees success before attempting theirs; students only *install + login* in class — their own deploy is homework via the guide. If the classroom network fights `az login`, fall back to hotspot for the demo and move on.
- Free-tier cold starts: the deployed app's first load can take ~30s. Deploy early in the segment, keep talking, refresh when it's warm.
- The lab starter is two project folders side by side (no solution file — folders all the way down, like everything else). Students open the parent folder and run `dotnet test FirstFlight.Checks` from there; `dotnet watch --project FirstFlight.Web` runs from there too.
- If time runs short: the summit slide (17) survives anything. Drop Lab E first, then Lab D — checks 5 and 6 roll into homework anyway. Keep Labs A, B and C: they are the in-class target, and they land the red-to-green habit.
