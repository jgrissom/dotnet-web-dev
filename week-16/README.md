# Week 16 — Final Project Presentations

The last night of the course. **Each student presents their semester project, live, for 40 points**, and then the class ends. There is no lab, no new material, and nothing to copy in.

## Use in this order

| When | Document | What it is |
|------|----------|------------|
| Prep | 🗓️&nbsp;[lesson-⁠plan.md](lesson-plan.md) | The night's running order, and a grading sheet to print |
| In&nbsp;class | 🎨&nbsp;[demo/⁠](demo/) | *Presentations* — the cue sheet for the night; [clickable cue sheet](https://jgrissom.github.io/dotnet-web-dev/week-16/demo/script.html) |

## What to bring

- **Your deployed site's address, working.** You present the app you deployed to Azure, running live: the site your homework has been graded on. You show it on screen from your own computer, for about ten minutes.
- **Your admin account's email and password.** Since week 12 your app has a role that only the admin holds. You'll want to show what it unlocks.
- **Open your site before class, and again just before your turn.** A free-tier app that nobody has visited for a while is put to sleep, and its first page can take a long time to load. A second visit is quick.

## The four parts, 10 points each

| 10 points | What it asks |
|---|---|
| **It runs** | the finished application works, end to end |
| **You show what you built** | across the term, by running it |
| **You explain a design decision** | something you chose, and why |
| **You say what's next** | what you'd do next, or what you'd change |

**About ten minutes each**: around seven to present, and a few for questions from your instructor. Your instructor calls the order.

## After your final grade is in

Your Azure app is yours. **On the free tier it costs nothing, so you can leave it running** as something to show people. To delete it, wait until your final grade is in Canvas, since the grade is checked against the live site. Then list your apps and the resource group each one is in:

```bash
az webapp list --query "[].{app:name, group:resourceGroup}" -o table
```

and delete a group:

```bash
az group delete --name <YOUR-RESOURCE-GROUP>
```

⚠️ **That deletes everything in the group**, which may be more than one week's app. Read the list first. Your database is on the college's server, not in Azure, so this doesn't touch it.

## 📋 Before class, don't forget

- ⚠️ **Print the grading sheet** from the lesson plan, one row per student
- ⚠️ **Check that a student's screen can reach the room**: the projector with whatever cable or adapter the room has, or screen sharing on the call
- ⚠️ **The `Final Presentation` rubric is set up in Canvas**: four criteria of 10, matching the table above
- 💡 **The order of presenters**, written down

**Prev:** [Week 15 — TempData, Paging, Filtering and Search](../week-15/README.md)
