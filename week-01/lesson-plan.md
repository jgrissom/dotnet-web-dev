# Week 1 — Lesson Plan

**Topic:** Course introduction, environment setup, rapid JavaScript refresher
**Session length:** 3h 45m

> Students arrive knowing both C# and JavaScript — this session *calibrates* their JS to the modern idioms this course uses, it doesn't teach the language. Move fast; the refresher doubles as a diagnostic for who's rusty.

## Learning objectives

By the end of this session, students can:

1. Describe the course roadmap and what they'll build by week 16.
2. Verify a working toolchain: .NET 10 SDK, VS Code with the C# and mssql extensions (mssql connected to the school SQL Server), Git.
3. Write modern-idiom JavaScript: `const`/`let`, `===`, template literals, arrow functions, `map`/`filter`/`find`, destructuring, spread.
4. Select DOM elements, handle events, and make a `fetch` call with `async`/`await`.

## Materials

- `slides.md` / `slides.html` — the deck (also hosted at jgrissom.github.io/dotnet-web-dev)
- `lecture-notes.md` open on your second screen — the script, with expected outputs
- `setup-guide.md` URL ready to put on screen; **server address + credentials handout** printed
- Lab starter ships in the starters repo (`dotnet-web-starters/week-01/`) — nothing to post
- **Demo canvas:** the console + the hosted DOM/fetch playground ([demo/](demo/) → [https://jgrissom.github.io/dotnet-web-dev/week-01/demo/](https://jgrissom.github.io/dotnet-web-dev/week-01/demo/)); `demo/demo-script.js` has every console example in slide order for pasting when typing runs slow
- Install links posted to Canvas ahead of time (ask students to pre-install if possible)

## Timed agenda

| Time | Duration | Segment |
|------|----------|---------|
| 0:00 | 20 min | **Welcome & syllabus** *(slides 1–7)*. Introductions, grading, late policy, the **AI policy + explain-it standard** (slide 4 — set the tone kindly but clearly: AI for explanations is fine, submitted code must be yours to explain, 3+ commits per homework), course arc: "By week 16 you will have built a database-backed, secured web app and an API." Show a finished demo app if available. |
| 0:20 | 45 min | **Environment setup workshop** *(deck idle — students in the guide)*. Students work through [`setup-guide.md`](setup-guide.md) at their own pace — 6 steps, each with a ✓-verify checkpoint (.NET 10 SDK, VS Code + C# extension incl. an F5 breakpoint test, mssql extension → school SQL Server, Git + `git config`, GitHub account, the `dotnet-web` course folder with the starters clone in it). Put the guide's URL on screen, **distribute the server address + credentials handout**, then circulate and troubleshoot — the guide does the walking, you do the unblocking. Mention Azure for Students exists but activation waits until week 3. Fast finishers help neighbors. |
| 1:05 | 10 min | **☕ Break** |
| 1:15 | 10 min | **Why JavaScript in a .NET course?** *(slide 8)* Where JS fits: browser is the client, .NET is the server; preview of week 14 where their JS calls their own API. |
| 1:25 | 35 min | **Refresher: modern JS idioms** *(slides 9–14, demo §4)*. Rapid-fire — `const`/`let` (`var` is retired), `===` only, template literals, truthiness, arrow functions, default parameters. Frame as "the dialect this course speaks," not new material. Live-code in browser console. |
| 2:00 | 8 min | **Lab A · Setup, exercises 1 and 2** *(no slide)*. Launch with under a minute of *what done looks like*: your finished copy in the browser, console showing **8 / 8 passing** — a target, not a walkthrough. Then students copy `week-01` out of the starters clone they made in setup — into `dotnet-web`, beside the clone. Work in pairs encouraged. **Stop at `2 / 8 passing`.** |
| 2:08 | 10 min | **Refresher: arrays** *(slides 15–16, demo §5a)*. `const` with a `push`, then `map`/`filter`/`find` as `Select`/`Where`/`FirstOrDefault`. |
| 2:18 | 5 min | **Lab B · Exercises 3 and 4**. The same `map` and `filter`, inside functions. **Stop at `4 / 8 passing`.** |
| 2:23 | 10 min | **☕ Break** |
| 2:33 | 20 min | **Refresher: objects** *(slides 17–21, demo §5b)*. Object literals, two names or two objects, destructuring, spread, arrays-of-objects as the shape of all future data. |
| 2:53 | 10 min | **Lab C · Exercises 5 to 8**. `find` on objects, the chain, destructuring, spread. **Stop at `8 / 8 passing`** — or `6 / 8`, with 7 and 8 left for Lab D. |
| 3:03 | 25 min | **DOM & fetch highlights** *(slides 22–23, demo §6)*. `querySelector`, `textContent`, `addEventListener`, then one complete `fetch` + `async`/`await` example against a public JSON API — all demoed on the hosted playground page (see Materials). Sets up week 14; keep it a tour, not a deep dive. |
| 3:28 | 7 min | **Lab D · Catch up, and the tricky ones together**. Anyone red finishes; then review 2–3 of the trickiest exercises on screen. **No stop.** |
| 3:35 | 10 min | **Wrap-up** *(slide 24, demo §7)*. Assign homework (`homework.md`) — emphasize Part 4: their code goes **live on GitHub Pages** tonight, and from week 3 every .NET assignment deploys to Azure. Preview week 2: **Bootstrap** — they'll build and deploy a styled, personalized site. Remind students setup must be working before next class. |

## Instructor notes

- Demo from your **"Teaching" VS Code profile** (gear icon → Profiles) — only the C# and mssql extensions enabled, no C# Dev Kit — so your editor matches the students' pixel-for-pixel (no Solution Explorer they don't have, same F5 flow). Bump the font size for the projector in that profile too.

- No local SQL Server install — students connect to the school SQL Server (it's externally accessible, so it works from home too). Common connect failures: typo in the server address, Windows Authentication selected instead of **SQL Server Authentication**, or school Wi-Fi quirks. Have the [setup troubleshooting appendix](lecture-notes.md#appendix-setup-troubleshooting) handy. Students who can't finish must complete setup before week 2 (it's part of the homework).
- Everything is VS Code on every platform (code via the C# extension, database via the mssql extension) — there are no macOS/Linux special cases this semester.
- Keep the JS material moving; they know C# *and* JS, so the C# bridges ("arrow functions are lambdas", "`map` is `Select`, `filter` is `Where`") are calibration, not instruction. If the room is clearly solid, compress the refresher segments and give the time to the lab blocks — the lab is the real diagnostic.
- The DOM/fetch segment is a highlights tour, not mastery — students see the patterns again in context during week 2 (Bootstrap interactivity) and week 14 (calling their own API).
- If time runs short, exercises 7–8 in the lab roll into homework. Cut Lab D before you cut Lab A, B or C: those three are where each part of the demo gets practiced.
