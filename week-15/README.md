# Week 15 — TempData, Paging, Filtering and Search

The flex week, and the polish night, running on week 14's apps. The app works; tonight it gets easier to use. A curator adds a truck and the page says nothing, and `ViewData` can't fix that, because week 6's redirect is a second request — so `TempData` carries the message. The list gets a search box and a filter in the address bar, then pages, with `Skip` and `Take` in the one order that works. Last, a lab task with no demo: a change a script makes, which never redirects, says so with a toast. Moving the queries into a service, and where `_context` has been coming from since week 7, is the lab's Stretch 1 and Parts 4–6 of the notes; it was cut from the demo on 2026-11-29. **No table changes and no migration.** **This is the last teaching week on purpose: a lost session anywhere before it, or a 15-week semester, skips it. It has no homework, and nothing depends on it.**

## Use in this order

| When | Document | What it is |
|------|----------|------------|
| Prep | 🗓️&nbsp;[lesson-⁠plan.md](lesson-plan.md) | Timed 3h45 agenda + instructor notes |
| Prep&nbsp;/⁠&nbsp;in-⁠class&nbsp;script | 📖&nbsp;[lecture-⁠notes.md](lecture-notes.md) | Full lecture content, adapting it to your own app, **troubleshooting section** |
| Projected&nbsp;in&nbsp;class | 🎞️&nbsp;[slides.md](slides.md) | The deck (GFM, one slide per `##`) — [**present it live**](https://jgrissom.github.io/dotnet-web-dev/week-15/) (arrow keys, `F` for fullscreen) |
| In&nbsp;class,&nbsp;live-⁠coding | 🎨&nbsp;[demo/⁠](demo/) | *Curbside gets polished* — picks up where week 14 left it; [clickable cue sheet](https://jgrissom.github.io/dotnet-web-dev/week-15/demo/script.html) |
| In&nbsp;class,&nbsp;80&nbsp;min&nbsp;in&nbsp;five&nbsp;blocks | 🧪&nbsp;[lab/⁠](lab/) | *The Registry gets polished* — 5 `dotnet test` checks; 1/5 green out of the box; each block follows the part of the demo it practices, and all but the last end at an *In class, stop here* note (answer key in the private answer-keys repo) |
| With&nbsp;the&nbsp;homework | ✅&nbsp;[homework-⁠checks.js](homework-checks.js) | Student self-check — for the optional stretch, worth no points (**nothing runs on load — `recheck()` is the only path**; it only reads, leaves the browser signed in, and **can't see the message or the service**) |
| Optional,&nbsp;after&nbsp;class | 📤&nbsp;[stretch.md](stretch.md) | **Optional, no points.** The same four moves on their own app: a confirmation message, a search box, pages and one service |

## What students walk out with

**A list a visitor can actually use.** They can say why `ViewData` can't cross a redirect and use `TempData` instead; add a search and a filter with a GET form, so a result is a URL; build a query in stages and say when it runs; page a list in the one order that works, with a page number nobody can break; carry a search through its page links; and show a toast when a script changes something without a redirect.

## 📋 Before class, don't forget

- **Deployed-app gallery** — 2–3 student Azure URLs picked in advance; 2 minutes each
- ⚠️ **Copy `week-15/demo-starter/Curbside` out of the private answer-keys repo**, set your connection string and `Admin:Email` (`set` only — the id ships), then `dotnet ef database drop --force`, `dotnet ef database update`, `dotnet watch`, **register `ada@example.com`**, Ctrl+R, sign in again — **after your last rehearsal**. §3's insert needs exactly seven trucks at curtain, eight once §1 adds Noodle Nomad
- **One integrated terminal** — `dotnet watch` owns it; nothing tonight needs a second
- ⚠️ **§4 needs a Ctrl+R before its first reload** — the one restart tonight
- **mssql panel signed in, closed** — §3 runs one insert that takes Curbside to 800 trucks
- Remind students to `git pull` the starters repo for the week-15 folder
- **Say there is no homework.** The stretch is optional and worth no points

**Prev:** [← Week 14 — Consuming Your API, Production, and Team Git](../week-14/README.md) · **Next:** [Week 16 — Final Project Presentations →](../week-16/README.md)
