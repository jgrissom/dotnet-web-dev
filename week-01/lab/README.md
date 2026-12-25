# Week 1 Lab — JS Refresher Gauntlet

Work through the 8 exercises in `exercises.js`. Each one is a small function with a `// TODO` — your job is to make it work.

**Time:** ~30 minutes in class, in four short blocks — each one follows the part of the demo it practices, and the first three end at an **In class, stop here** note. The blocks are: **setup and exercises 1–2** · exercises 3–4 · exercises 5–8 · and a last block for catching up, where we review 2–3 of them together. Anything you don't finish rolls into the homework.
**Pairs encouraged.** Talk through each one before typing.

## Setup

1. **You cloned the starters in [setup](../setup-guide.md#6-your-course-folder)**, so `dotnet-web-starters` is already sitting inside `dotnet-web`. Never cloned it? Open `dotnet-web` in VS Code, then `` Ctrl+` `` for a terminal standing in it:
   ```bash
   git clone https://github.com/jgrissom/dotnet-web-starters.git
   ```
2. **Copy the `week-01` folder into `dotnet-web`** — next to the clone, never inside it. Every week works this way: pull the clone, copy that week out, work on the copy.
3. **Stay where you are** — `week-01` is already in the VS Code Explorer, under `dotnet-web`. Expand it and open `exercises.js`. (Weeks 1 and 2 are plain HTML and JavaScript, so you work straight out of `dotnet-web`. From week 3 the .NET tooling wants each project opened on its own, and those labs say so.)
4. Open `index.html` in your browser (double-click is fine).
5. Open DevTools (**F12**) → **Console** tab. It should say **0 / 8 passing**.

The page runs a check for every exercise. The console shows ✅ or ❌ per exercise — refresh the browser after each save to re-run.

> [!TIP]
> **Optional — Live Server.** If you took the optional note in [setup](../setup-guide.md#2-vs-code--the-c-extension) you already have it: right-click `index.html` → **Open with Live Server**, and the page reloads itself on every save, so the manual refresh above goes away. Don't have it? Extensions panel → **Live Server** (Ritwick Dey) → Install takes seconds.
> **Nothing tonight needs it** — double-clicking `index.html` works fine. It earns its keep in the homework and again in week 2.

> [!TIP]
> **The goal — and the workflow:** take it one check at a time. Pick the first ❌, modify just that function, save, refresh, and watch it flip to ✅. Then move to the next one. Repeat until the console says **8 / 8 passing**. Don't try to write all eight and debug at the end — one red-to-green at a time is how real developers work too.

## The exercises

All in `exercises.js`. Every function there has braces around its body, so each one needs a `return`.

### Exercises 1 and 2

1. **`describeScore`** — [template literal](../lecture-notes.md#template-literals) practice
2. **`isPassing`** — comparison + [strict equality](../lecture-notes.md#equality--always)

> [!NOTE]
> **In class, stop here.** The console should say **2 / 8 passing**. Exercises 3 to 8 are still red, and that's expected — they come after the next parts of the demo. Finished early? Help a classmate get their page open and their console showing. Working at home? Carry straight on.

### Exercises 3 and 4

3. **`curve`** — [`map`](../lecture-notes.md#the-big-three-map-filter-find)
4. **`passingScores`** — [`filter`](../lecture-notes.md#the-big-three-map-filter-find)

> [!NOTE]
> **In class, stop here.** The console should say **4 / 8 passing**. Exercises 5 to 8 come after the next part of the demo. Finished early? Rewrite exercises 3 and 4 as classic `function` declarations, then back to arrows. Which reads better? Working at home? Carry straight on.

### Exercises 5 to 8

5. **`findStudent`** — [`find`](../lecture-notes.md#the-big-three-map-filter-find) on an [array of objects](../lecture-notes.md#arrays-of-objects--the-shape-of-real-data)
6. **`honorRollNames`** — chain [`filter` + `map`](../lecture-notes.md#the-big-three-map-filter-find)
7. **`formatStudent`** — [destructuring](../lecture-notes.md#destructuring-and-spread) + [template literal](../lecture-notes.md#template-literals)
8. **`addStudent`** — [spread](../lecture-notes.md#destructuring-and-spread) (no mutation!)

> [!NOTE]
> **In class, stop here.** The console should say **8 / 8 passing**. Not there yet? There's one more lab block tonight, after the last part of the demo. Finished early? Pick something from [Done early](#-done-early) below, or help a classmate. Working at home? Carry straight on.

## 🆘 Stuck?

Open this week's [lecture-notes.md](../lecture-notes.md) — every pattern these exercises need is in there, explained with examples. Find the pattern, understand it, then adapt it to the exercise (don't hunt for something to copy — the notes use different data on purpose). [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript) is your second stop.

## Rules

> [!IMPORTANT]
> - `const`/`let` only — no `var`
> - `===` only — no `==`
> - Exercise 8: mutating the original array fails the check on purpose
>
> These same rules carry deductions on the homework — build the habit here where it's free.

## 🚀 Done early?

- Rewrite exercises 5 and 6 as classic `function` declarations, then back to arrows. Which reads better?
- Bonus: add a `classAverage(students)` function that returns the mean GPA using [`reduce`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce) — we didn't cover it; the docs are the exercise.
