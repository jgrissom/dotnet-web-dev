# Week 16 — Lesson Plan

**Topic:** Final project presentations, one student at a time, each about ten minutes. Then the class ends.
**Session length:** 3h 45m, of which only the presentations and the close are used

> **Nothing new tonight.** Each student presents the app they started in week 4, live, from its deployed Azure site: it runs end to end, they show what they built across the term, they explain one design decision and why, and they say what's next. **40 points, four parts of 10**, the same parts students have seen in the syllabus. **There is no lab, no starter, no slides and no checks.**

## 🎯 The payoff moment — the demo's

**Each project, running live.** A topic a student picked in week 4 now has a layout and theme, validated forms, a SQL Server database with a second related table, accounts with an admin role, and an API its own JavaScript calls. Nothing is said about it from the front: the student runs it.

## 🎯 The payoff moment — the lab's

**There is no lab tonight.** The presentations are the students' keyboard time, on their own projects.

## Materials

- **Demo cue sheet:** [`demo/demo-script.md`](demo/demo-script.md) ([clickable version](https://jgrissom.github.io/dotnet-web-dev/week-16/demo/script.html))
- **The grading sheet**, below, printed
- **A way for a student's screen to reach the room**: a cable or adapter for the projector, or screen sharing on the call
- **A timer**, on your phone or a computer nobody is presenting from

## Timed agenda

| Time | Duration | Segment |
|------|----------|---------|
| 0:00 | 5 min | **Opening** *(demo §1)*. How the night runs, and the order. |
| 0:05 | 210 min | **Presentations** *(demo §2)*. About ten minutes each, changeover included. |
| 3:35 | 10 min | **Close** *(demo §3)*. What to do with their Azure app, then everyone goes home. |

> [!NOTE]
> **The table sums to 225 minutes, and the presentations row is the most a full room could use**: ten minutes each fills it at about twenty students. **A smaller room finishes early, goes straight to the close, and leaves.** The close happens whenever the last presentation ends, not at 3:35.

## The grading sheet

Print one, and fill in a row as each student finishes. **10 points per part**; a note says why a part lost points, for Canvas.

| Student | It runs | What they built | One decision, and why | What's next | Total /40 | Notes |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |

## Instructor notes

- **Ask one question at the end of each presentation**, about the decision they explained: *"Why that, and not something else?"* It's the part of the grade nobody else could have written for them.
- **Keep to about ten minutes.** Give a one-minute warning at nine.
- **Grading happens on paper, during the night**, and goes into Canvas's `Final Presentation` rubric afterwards. Nothing is machine-checked.
- **They present the deployed site**, as week 14 told them to. An admin feature needs their admin account, so they sign in during their ten minutes, or before their turn.
- **Week 3 told them the Azure cleanup happens in week 16.** The close says how, and says to wait until the final grade is in, because grading visits the live site. Nobody deletes anything in class.

## What could go wrong

| If | Then |
|---|---|
| The site takes a long time to load | A free-tier app that has been idle is asleep. Wait for the first page; the next one is quick. The README tells them to open it before their turn |
| The deployed site shows an error | Give them a minute: the Azure app setting for the connection string is the usual cause (week 7's homework). If it can't be fixed, let them run it on their own computer instead, and do the other three parts. *It runs* is the part at stake |
| A student's screen won't reach the room | Let them present from yours, signed in to their site with their admin account |
| The college's server or the network is down | Every site fails at the same step. Decide that night whether to reschedule *it runs*; the other three parts still happen |
| A student is absent | The syllabus says what it's worth and nothing more. Your call |
