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

**Pass 0 — the user's own visual reference comes first.** When the user has a site, portfolio or product of their own, read it before drawing anything and carry over its palette, type, spacing, card shapes and tone; the library supplies components, not the look. A screen that looks like the library's demo or a generic template is rejected as slop. Note the reference in `## Sumber`.

**Pass 3 — look outside before drawing, every time.** Search the web for current references for each screen you are about to build: real products' versions of that screen (login, notification centre, list, empty state), imagery that fits the product's subject, and icon sets or animated icons that make the interface feel alive. Prefer reading real pages over memory. Use images only under a licence that allows it (Unsplash or Pexels licence, the user's own assets) or make the asset yourself (render it from code, draw it as SVG); never hotlink, never use a photo whose licence you have not checked, and store downloaded files inside `design/prototype/` with their source URLs listed in `## Sumber`. A screen built only from rectangles, text and generic icons will read as empty; real thumbnails, photos, logos and small purposeful motion are what make it feel alive.

## 2. What gets prototyped, and in what order

Screens come in this order, because this is the order a real user meets them:

1. **`login`** and **`register`** — every project with a dashboard starts here. A dashboard prototype without its entry screens is incomplete. They are **full pages in a split layout**: on desktop the left part (about 46%, at least 480 px) holds the logo and theme toggle at the top, the form centred in the middle (about 400 px wide) and one quiet line at the bottom; the right part is a full-height image panel with the same rounding as the dashboard cards, filled with **real imagery about the product's subject** (for a content tracker: a tilted mosaic of content photos that fade in once on load) and a short caption with the platform logos over a dark gradient at its foot. Below 1024 px the image panel disappears and the form takes the page. **Fields always stack top to bottom in one column**, never two columns side by side. Login for a single-admin product shows that account (avatar, name, email, "Ganti") and asks only for the password; register shows its setup steps as a compact "Langkah 1 dari 3" progress bar, not a wide stepper. Never a modal or a floating card over a dimmed dashboard, never a page of cards, never a slogan beside a fake product screenshot, never a lone narrow column on an empty page. Submitting with empty or invalid fields shows the error under each field and one summary toast.
2. The landing page, only when the project has one. A dashboard-only project gets no landing and no landing-style hero inside the app.
3. The dashboard shell: the **collapsible sidebar** (expanded and icon-rail states, plus the mobile drawer), page header, theme toggle, the inline search dropdown and the notification bell with its open popover. A dashboard without a sidebar is not a valid prototype (`noptzy-web-core` §17).
4. One list screen in full: search, filters, sort, date presets, pagination, and its empty, loading and error states.
5. One detail screen split into tabs, when the product has detail pages with more than one kind of information.
6. One form screen in a modal, with its validation errors and its edit review step.
7. One destructive confirmation dialog, and the toast that follows a successful action.

Before showing any screen, check it against `noptzy-web-core` §17: password fields masked with an eye icon inside the input, no pill-shaped notices, no label pills on cards, no status pills, no blank space inside a card.

That set covers almost every pattern the rest of the app repeats. Stop there unless the user asks for more; a prototype of twenty screens is the expensive thing this skill exists to avoid.

## 3. Rules for the prototype itself

- **Static HTML + Tailwind via CDN.** No build step, no framework, no bundler. The user opens the file and it works.
- **No logic.** No fetches, no real validation. Buttons may toggle a dialog, a tab or the theme, and that is the limit.
- **Sample data only.** Invented names, invented numbers. Never real customer data, never real credentials, never a real token or endpoint.
- **Dark and light mode both,** with a visible toggle, and contrast checked at 4.5:1 in both. A prototype in one mode only is not done.
- **Checked at 360 px and at desktop width.**
- **Indonesian copy**, following the plain-language rules in `noptzy-web-core`: a clear title, one sentence saying what the page is for, one obvious primary action, and buttons that say what happens.
- **No decorative status pills and no dead space,** per `noptzy-web-core` §17. The prototype is where both usually first appear, so they are removed here, before the lock.
- **Every list screen shows its four states** behind a small dashed "Pratinjau keadaan, hanya ada di prototipe" switch above the list: Ada data, Memuat (skeleton rows in the same layout), Kosong (what will appear + the first action), Gagal (friendly message, "Coba lagi", a short help code). The switch is a prototype-only review tool and never carries over to the real build.
- **Library CSS traps, check before naming or overriding.** Project CSS that is not in a cascade layer beats Tailwind's layered utilities, so a display utility (`lg:hidden`, `sm:hidden`) on an element whose project class sets `display` silently stops working; give such elements their own class with a media rule instead. Library class names collide with plain-sounding project names (HeroUI already owns `.search-field`, `.field-error`, `.kbd`), so search the library stylesheet before inventing a class, and when a library class fits, use it the library's way (HeroUI's `.field-error` only shows with `data-visible="true"`). An absolutely positioned element inside a horizontally scrolling wrapper (a screen-reader-only table caption) escapes it unless the wrapper is `position: relative`.
- **No native controls, no rounded slop, and colour with a job,** per `noptzy-web-core` §17: custom dropdowns instead of `<select>`, styled menus instead of `<details>`, pagination in the list footer with `1 2 … 4 5` and icon-only arrows, tinted tables, modals and notifications. Check every open popover, the search dropdown and the notification panel in the overlap pass too.
- **Motion is purposeful, not decoration.** One consistent duration and easing scale, entrance and state transitions only, `prefers-reduced-motion` respected. A hero effect is allowed when the chosen accent library provides one; a page where everything moves is a worse prototype, not a better one.
- **Approximation is expected.** React Aria and HeroUI components cannot be used in plain HTML, so the prototype imitates the library's look — spacing, type scale, radii, colour, density, layout — and does not pretend to be the real component. Say this to the user once, so the gap is not a surprise.
- **A rejected direction is rebuilt, not patched.** When the user rejects a screen as a whole ("jelek", "slop", "anggap ga pernah ada"), delete it and start again from the reference instead of adjusting its details. When they reject one element, change that element only and keep everything they already accepted.
- **Alternatives must look different.** When two variants are shown (for example a calm one and a more animated one), they differ in structure and look you can see in a still screenshot, not only in motion; otherwise show one.
- **The overlap check is exact.** It compares visible text and controls with menus, popovers, the date picker, search and notifications open, at desktop, laptop and phone widths, in both themes; it clips each element to the scroll containers it sits in and skips intentional layers (a dimmed backdrop, toasts). A screen is shown only at zero issues.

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
