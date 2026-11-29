---
marp: true
theme: gaia
class: invert
paginate: true
style: |
  section pre {
    background: #151b23;
    border-radius: 8px;
  }
  section pre code {
    background: transparent;
    color: #e6edf3;
  }
  section pre .hljs-keyword { color: #ff7b72; }
  section pre .hljs-string { color: #a5d6ff; }
  section pre .hljs-title, section pre .hljs-title.function_ { color: #d2a8ff; }
  section pre .hljs-comment { color: #9198a1; font-style: italic; }
  section pre .hljs-attr, section pre .hljs-attribute { color: #79c0ff; }
  section pre .hljs-number, section pre .hljs-literal { color: #79c0ff; }
  section pre .hljs-built_in { color: #ffa657; }
  section pre .hljs-name { color: #7ee787; }
  section pre .hljs-selector-class, section pre .hljs-selector-pseudo { color: #7ee787; }
  section footer { color: #9fb2c1; font-size: 0.6em; opacity: 0.85; }
---


<!-- _paginate: false -->

# Week 15 — Polish

.NET Web Development · Week 15 of 16

**Tonight: the same app, easier to use**

1. **A message after every change** — and why it needs `TempData`
2. **Search and a filter** — in the address bar
3. **Pages** — `Skip` and `Take`
4. **A toast** — when a script changes something, it says so too

---

<!-- _footer: '🖥️ Demo §2 · one request, or until it’s read' -->

## One request, or until it's read

```
POST /Trucks/Create   sets the message, answers 302
GET  /Trucks          a second request: this one renders the page
```

| | Lives for | Survives a redirect? |
|---|---|---|
| `ViewData` | one request | no |
| **`TempData`** | **until it's read** | **yes** |

Week 6's redirect is why the message needs `TempData`.

---

<!-- _footer: '🖥️ Demo §3 · the address bar is the search' -->

## The address bar is the search

```
/Trucks?search=mil&city=Milwaukee
```

```csharp
public IActionResult Index(string? search, string? city)
```

Model binding, the same as week 3's `?name=Ada`.

**A GET, not a POST:** it changes nothing, so a result can be bookmarked, shared and reloaded, and reading stays public.

---

<!-- _footer: '🖥️ Demo §4 · a page is Skip and Take' -->

## A page is Skip and Take

| Page | `Skip((page - 1) * 12)` | `Take(12)` |
|---|---|---|
| 1 | 0 | rows 1–12 |
| 2 | 12 | rows 13–24 |
| 67 | 792 | rows 793–800 |

**The order matters:** `Where` → `Count` → `OrderBy` → `Skip` → `Take`

Search before you cut. Sort before you cut.

---

<!-- _footer: '🖥️ Demo §5 · wrap-up' -->

## Tonight, in one picture

| | |
|---|---|
| **The message** | `TempData`: survives the redirect, read once |
| **Search** | a GET, so the address bar holds the result |
| **Pages** | `Where`, `Count`, `OrderBy`, then `Skip` and `Take` |
| **The toast** | a script's own message, when nothing redirects |
