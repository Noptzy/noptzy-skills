---
name: noptzy-web-prototype
description: Build a rough static HTML prototype before writing any real web code (bikin prototipe dulu, gambaran kasar UI, mockup html, biar hemat token). Researches the chosen library's components and current UI/UX and animation best practice, produces shareable HTML with sample data, then locks it as the reference for the real build. Loaded by noptzy-start after noptzy-web-ui-picker.
---

# Noptzy Web Prototype

Revising a static HTML page is cheap. Revising a React screen already wired to queries, forms, permissions and i18n is not. So the look is settled in HTML first, and the real build follows a locked reference.

The prototype is a **deliverable for the team**, not a scratch file. It gets shared, reviewed and kept.

## 1. Research before drawing

Two passes, both bounded. Record every URL in `## Sumber` of `.claude/keputusan-proyek.md`.

**Pass 1 — the chosen library.** Read its component list and docs, so the prototype only shows shapes the library can actually produce. Prefer the official docs, the registry listing, or the library's MCP server over memory. Note the real component names; they become the mapping table in §5.

**Pass 2 — UI and UX best practice for this kind of screen.** Search for current patterns for the specific surfaces being built, not generic advice: landing page structure and conversion patterns; dashboard shell and data-table patterns; login and register flows; empty, loading and error states; form layout; accessibility; and tasteful motion. Cap it at roughly 4–8 searches, prefer sources from the last year or two, and prefer original sources over listicles.

Do not skip pass 2 because the library has a demo. A library demo shows what the library can draw, not what the screen should say.

## 2. What gets prototyped, and in what order

Screens come in this order, because this is the order a real user meets them:

1. **`login`** and **`register`** — every project with a dashboard starts here. A dashboard prototype without its entry screens is incomplete.
2. The landing page, when the project has one.
3. The dashboard shell: sidebar, header, page header, theme toggle, command-palette entry.
4. One list screen in full: search, filters, sort, date presets, pagination, and its empty, loading and error states.
5. One form screen in a modal, with its validation errors and its edit review step.
6. One destructive confirmation dialog.

That set covers almost every pattern the rest of the app repeats. Stop there unless the user asks for more; a prototype of twenty screens is the expensive thing this skill exists to avoid.

## 3. Rules for the prototype itself

- **Static HTML + Tailwind via CDN.** No build step, no framework, no bundler. The user opens the file and it works.
- **No logic.** No fetches, no real validation. Buttons may toggle a dialog, a tab or the theme, and that is the limit.
- **Sample data only.** Invented names, invented numbers. Never real customer data, never real credentials, never a real token or endpoint.
- **Dark and light mode both,** with a visible toggle, and contrast checked at 4.5:1 in both. A prototype in one mode only is not done.
- **Checked at 360 px and at desktop width.**
- **Indonesian copy**, following the plain-language rules in `noptzy-web-core`: a clear title, one sentence saying what the page is for, one obvious primary action, and buttons that say what happens.
- **Motion is purposeful, not decoration.** One consistent duration and easing scale, entrance and state transitions only, `prefers-reduced-motion` respected. A hero effect is allowed when the chosen accent library provides one; a page where everything moves is a worse prototype, not a better one.
- **Approximation is expected.** React Aria and HeroUI components cannot be used in plain HTML, so the prototype imitates the library's look — spacing, type scale, radii, colour, density, layout — and does not pretend to be the real component. Say this to the user once, so the gap is not a surprise.

## 4. Where it lives

```
design/
  prototype/
    index.html
    login.html
    register.html
    dashboard.html
    members-list.html
    tokens.css
```

- `design/prototype/` is **exempt from the 200 LOC rule** and from the UI-and-logic split, like schema and generated files. It is still comment-free and kebab-case.
- One file per screen, plus one `tokens.css` holding the colour, spacing and type tokens for both themes. Those tokens are the thing that carries over to the real build, so they are written as CSS variables with the same names the real app will use.
- It stays in the repo as the design reference. It is not deleted after the build and it is never wired to the API.

## 5. Review, then lock

1. Send the files to the user and say which screens are included.
2. Take revisions **here**, not in the real build. This is the whole point of the step.
3. When the user accepts, record in `.claude/keputusan-proyek.md`: `Prototipe HTML: design/prototype/ (dikunci <tanggal>)`.
4. Write the mapping table in the same file — each prototype block against the real library component it becomes:

```markdown
## Pemetaan prototipe → komponen
- login.html form → HeroUI Form + Input + Button
- members-list.html tabel → DataTable (wrapper) di atas TanStack Table
- dashboard.html sidebar → komponen layout sendiri + HeroUI Navbar
```

5. Only then start `apps/web`. The real build follows the locked prototype; a visual change after the lock is a new decision, recorded in the same file, not a quiet drift.

## 6. What this step does not do

- It does not replace the real accessibility work. Keyboard traps, focus restoration and screen-reader behaviour are settled in the real components, with React Aria doing the work.
- It does not settle data shapes. Those come from the backend contract.
- It does not become production code. Nothing from `design/prototype/` is copied into `apps/web`; only the tokens and the layout decisions carry over.
