# Profile Card

A semantic, accessible, responsive profile card with zero dependencies.

## Live URL

> `https://tobi-035.github.io/profile-card`

---

## How to Run Locally

No install step needed.

```bash
# Option 1 — open directly in your browser
open index.html

# Option 2 — serve with a static server
npx serve .
# → http://localhost:3000
```

---

## All `data-testid` Attributes

| Element | `data-testid` |
|---|---|
| Card root (`<article>`) | `test-profile-card` |
| Name (`<h1>`) | `test-user-name` |
| Bio (`<p>`) | `test-user-bio` |
| Epoch time (`<time>`) | `test-user-time` |
| Avatar (`<img>`) | `test-user-avatar` |
| Social links container (`<nav>`) | `test-user-social-links` |
| GitHub link | `test-user-social-github` |
| Twitter link | `test-user-social-twitter` |
| LinkedIn link | `test-user-social-linkedin` |
| Hobbies list (`<ul>`) | `test-user-hobbies` |
| Dislikes list (`<ul>`) | `test-user-dislikes` |

---

## Semantic HTML Used

- `<article>` — card root
- `<header>` — name + bio section
- `<h1>` — name
- `<h2>` — section headings (hobbies, dislikes)
- `<figure>` + `<figcaption>` — avatar
- `<nav>` — social links
- `<section>` — hobbies and dislikes
- `<ul>` / `<li>` — all list content
- `<time datetime="...">` — epoch timestamp
- `<footer>` — status strip

---

## Accessibility Notes

- Avatar has descriptive `alt` text
- All links have `aria-label` with "(opens in new tab)" hint
- Time element has `aria-live="polite"` so screen readers announce updates
- All section headings use `aria-labelledby` to associate with their `<section>`
- Focus styles use `:focus-visible` — visible to keyboard users, not mouse
- Social links use `target="_blank"` with `rel="noopener noreferrer"`
- Color contrast meets WCAG AA throughout

---

## Responsiveness

| Breakpoint | Layout |
|---|---|
| `≤ 640px` (mobile) | Single column — avatar + socials inline, then text below |
| `641px–900px` (tablet) | Two columns — 180px avatar left, content right |
| `> 900px` (desktop) | Two columns — 220px avatar left, content right |

---

## Time Display

`Date.now()` is called on load and every 1000ms via `setInterval`. The `<time>` element shows the raw millisecond value and keeps its `datetime` attribute updated to the ISO 8601 equivalent.
