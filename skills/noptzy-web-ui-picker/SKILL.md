---
name: noptzy-web-ui-picker
description: Choose and verify the UI library for a landing page, a dashboard, or both (mau pakai library apa, pilih UI library, ganti library, coba library lain, HeroUI, Untitled UI, BoardUI, Arc UI, Aceternity, shadcn, template atau komponen). The candidate list is open, not fixed. Also covers how to wrap a library so it can be swapped later without touching feature code.
---

# Noptzy Web UI Picker

The user chooses the library. This skill narrows the field, verifies it, and keeps the choice reversible.

Inputs come from `.claude/keputusan-proyek.md`: jenis web, pendekatan UI, backend, and whether the project has a dashboard.

## 0. The list here is a shortlist, never a closed list

**No library in this skill is mandatory.** The tables below are a starting point so the conversation does not begin from nothing. Treat them as suggestions with known trade-offs, not as an approved-vendor list.

So:

- Always offer **`Lainnya (sebutkan sendiri)`** as an option when asking, and take whatever the user names, even if it is not mentioned anywhere in this skill.
- When the user wants options beyond these, **search the web for current candidates** rather than repeating this table. New registries and libraries appear constantly, and anything written here goes stale.
- When the user names a library, do not argue it back toward a table entry. Verify it (§2), check stack fit (§3), note any real risk in one line, and use it.
- A library the user is unhappy with is a reason to swap (§5), not a reason to keep it because a skill listed it.

## 1. Starting candidates

### Pendekatan = komponen saja

| Jenis web | Common starting points | Notes |
|---|---|---|
| Landing + dashboard | Landing: **shadcn CLI + Aceternity UI registry** (default). Dashboard: HeroUI v3; Untitled UI React | The landing stack is set in `noptzy-web-core/landing.md`; both halves share one set of design tokens. HeroUI is a package, so updates come from npm |
| Landing saja | **shadcn CLI + Aceternity UI registry** (default) | Comes with `motion`, Lenis and `react-useanimations`, set up per `noptzy-web-core/landing.md`. Alternatives when asked: Untitled UI React, Magic UI |
| Dashboard saja | plenty of options — see below | BoardUI is one of them, not the default |

**Dashboard candidates worth putting in front of the user**, since this is where the choice matters most and BoardUI's paid Pro tier is not always wanted:

| Candidate | Shape | Cost shape |
|---|---|---|
| shadcn/ui + official blocks | the baseline everything else extends; Base UI default since July 2026, Radix and React Aria also supported | free, MIT |
| HeroUI v3 | installed package, React Aria + Tailwind v4, maintained for you | free core |
| Untitled UI React | large curated set, app + marketing, React Aria | free tier and paid tiers |
| BoardUI | data tables, charts, agentic/AI components | free starter, paid Pro |
| Origin UI, ReUI, Shadcn Studio, Shadcnblocks, basecn, Coss UI, 21st.dev | shadcn-compatible registries of components and blocks | mixed free and paid |
| Mantine | full styled component library, not copy-paste | free, MIT |
| Intent UI, Justd, Kanpeki | React Aria + Tailwind, copy-paste | free |
| Arc UI (uiarc.dev) | React 19, copy-paste registry (`@uiarc`) installed through the shadcn CLI; CSS modules on CSS variables, no Tailwind | free MIT, paid Pro |

#### Differences between the candidates

Checked on 2026-12-17 against each library's own site, docs and GitHub. Everything here moves: re-verify with §2 before a final recommendation. Origin UI, ReUI, Shadcn Studio, Shadcnblocks, basecn, Coss UI, 21st.dev, Intent UI, Justd and Kanpeki were not compared in detail; take only their shape from the table above.

**What each one is**

| Library | Shape | Primitives | Styling | Dark switch | RTL |
|---|---|---|---|---|---|
| shadcn/ui | copy-paste through the CLI, not a package | Base UI (default since July 2026), Radix, React Aria | Tailwind v4, CSS variables | `.dark` | yes (`init --rtl`, `migrate rtl`) |
| HeroUI v3 | npm: `@heroui/react` + `@heroui/styles` | React Aria | Tailwind v4 + `@heroui/styles` | `.dark` or `data-theme="dark"` | partial |
| Untitled UI React | copy-paste through `npx untitledui@latest add` | React Aria | Tailwind v4.3, variables in `theme.css` | `.dark-mode` | not stated |
| BoardUI | copy-paste through `npx boardui@latest add` | React Aria | Tailwind v4, semantic tokens | `.dark` | yes (`DirectionProvider`) |
| Arc UI | copy-paste through the shadcn CLI, lands in `components/arc/` | own TSX, some items on Radix | CSS modules on CSS variables, no Tailwind | `data-theme="dark"` | not stated |
| Mantine | npm: `@mantine/*` | own, not stated | own CSS + PostCSS preset, no Tailwind | `MantineProvider` colour scheme | partial |

**What it costs and what the dashboard gets for free**

| Library | Licence and paid part | Free: charts, date range, sidebar, shell pieces | Paid or not confirmed | Agent tooling |
|---|---|---|---|---|
| shadcn/ui | MIT, nothing paid | Recharts charts, range calendar, `Sidebar`, `Toast`, Dialog, Drawer, Command, `dashboard-01` block | no shipped data table (a TanStack Table guide); file upload not stated | MCP, skill |
| HeroUI v3 | core Apache-2.0; Pro for templates and parts | `Table`, `DateRangePicker`, `Toast`, `Drawer`, `Modal` | all charts, `Sidebar`, `AppLayout`, `Command`, `DropZone`, `DataGrid`, dashboard templates are Pro; Pro price not found | MCP, `llms.txt`, skills, AGENTS.md |
| Untitled UI React | free base; Pro one-time, Solo $349 (list $499) | base components, CLI, starters | tables and 60 dashboard examples are paid; charts, date range, toast, sidebar tiers not confirmed | MCP claimed, unverified |
| BoardUI | MIT; Pro $179 for a year, $249 lifetime, $449 for 5 developers | `Data Table`, `Date Range Picker`, `Sidebar`, `Toast`, `Command Palette`, `File Upload`, 2 of 19 chart cards | 17 chart cards, 19 of 20 page templates, agent components are Pro | MCP, skill, rules files |
| Arc UI | MIT; Pro $75 a year or $125 lifetime (launch price, list $149 and $249) | line, bar, donut, sparkline, gauge, treemap charts, sortable table, `Date range picker`, `Toast`, Command palette, notification centre | `Sidebar`, `Data grid`, KPI drilldown, metrics dashboard screen are Pro | MCP, skill, `llms.txt` |
| Mantine | MIT, no paid tier seen | `@mantine/charts` (Recharts), `@mantine/dates`, notifications, spotlight, dropzone, `@mantine/form` | core table, app shell, drawer not checked | `llms.txt`, MCP, skills |

**Reading it for Noptzy**

- `noptzy-web-core` already owns the `DataTable` (TanStack Table) and the forms (TanStack Form). A library's own table and form matter little. What you take from it is the primitives, the styling, charts, date range, the shell and overlays.
- Tailwind v4 is the project's styling. shadcn, HeroUI, Untitled UI and BoardUI share it. Arc UI and Mantine bring a second styling system; next to the Tailwind landing (shadcn + Aceternity) that breaks "one foundation" (§3), so they fit a dashboard-only project, with their source kept inside `components/ui/` (§4).
- Three different dark switches (`.dark`, `.dark-mode`, `data-theme`). Map the library's switch onto the project's class from `theme-init.js` (`noptzy-web-core` §18) before the first component is copied (§3).
- Free charts: Arc UI, shadcn, Mantine. HeroUI has none free; BoardUI has two. Free sidebar: shadcn, BoardUI; Pro in HeroUI and Arc UI.
- Maturity: shadcn about 130k stars; HeroUI and Mantine about 31k and 32k with releases in December 2026; BoardUI and Arc UI about 1.5k each. Arc UI has one maintainer, 31 commits, and its own pages disagree on the free component count (121 to 124). Its Pro registry needs `ARC_PRO_TOKEN`: keep it in the environment, never in `components.json` or the repo.
- Install through the official path (§2): Arc UI's files land in `components/arc/`; move them into `components/ui/` and apply §4 before any feature uses them.

Verify each one before recommending it; the cost column above is a shape, not a price.

### Pendekatan = template jadi

| Jenis web | Starting points |
|---|---|
| Landing + dashboard | Untitled UI page examples; a HeroUI Pro template, only after verifying it exists and covers both |
| Landing saja | Untitled UI marketing pages, Launch UI (MIT), Page UI, Magic UI Pro |
| Dashboard saja | `shadcn-admin` (satnaing, free, Vite), `next-shadcn-admin-dashboard` (free, Next.js), BoardUI Pro templates |

A template still goes through `noptzy-web-prototype` first.

### Looking at designs rather than code

When the user wants to compare how things *look* before naming a library, Mobbin is the faster route than opening ten docs sites: search it for the screen type (dashboard, settings, onboarding, pricing) and show real examples. Keep it to inspiration; the library choice still follows §2 and §3.

## 2. Verify before recommending

Pricing, licence, version and maintenance status all move. Before a final recommendation, run a short search (2–4 queries) and confirm:

1. Current price and licence, and whether the free tier covers this project.
2. Last release or commit — is it still maintained.
3. React and Tailwind version compatibility against the project.
4. Package (HeroUI, Mantine) or copy-paste source (Untitled UI, Aceternity, shadcn registries). This changes §4.
5. Whether it ships a CLI, a `shadcn` registry, or an MCP server — prefer the official install path over hand-copying files.

Record every URL in `## Sumber` of `.claude/keputusan-proyek.md`. If something cannot be verified, say so plainly instead of stating it as fact.

## 3. Stack fit

- Confirm **Vite + TanStack Router** (the default in `noptzy-web-core`) or Next.js. Aceternity and Page UI are written Next-first; most components still run in plain React, but check each one rather than assuming.
- **One foundation, at most one accent.** Three libraries means three radii, three shadow scales and three type scales fighting each other, plus all of their bundles.
- Two libraries on the same base (React Aria + Tailwind v4) still need their tokens reconciled **before** the first component is copied.
- Motion libraries are a real cost: most Aceternity and Magic UI components pull one in. On a landing, `motion` is already part of the default stack; anywhere else, check it against the bundle budget in `noptzy-web-core` before adding one for a single effect.

## 4. Wrapping — the mechanism that keeps the choice reversible

This section is what makes §5 cheap. It is the most important rule in this skill.

The project rules say UI files hold no logic, files stay under 200 LOC, there are no comments, and names are kebab-case. Copy-paste libraries routinely break all four, and every library has its own prop names.

So:

1. **Library source and library imports live only in `src/components/ui/`**, renamed to kebab-case. That folder carries the same lint relaxations and LOC exemption as shadcn primitives. Strip comments and lint suppressions on the way in.
2. **Feature code never imports the library.** It imports the project's own wrapper: `import { Button, DataTable, Typography } from "@web/components/ui"`. A grep for the library's package name outside `components/ui/` should return nothing.
3. The wrapper fixes the project's own API — `Typography`, `DataTable`, `Guard`, `ConfirmDialog`, `DestructiveDialog`, `InlineNotification`, `EmptyState`, `ErrorMessage`, `SectionBoundary`, form fields — and delegates to the library where it has an equivalent. Feature code does not change when the library does.
4. **A package-based library needs no copying at all** — wrap it, import the package only inside `components/ui/`. This is its main practical advantage over copy-paste.
5. Never re-implement a primitive that already exists in `components/ui/`. Search first.
6. When a copied component imports a React state hook, either replace it with the TanStack equivalent required by `noptzy-web-core`, or leave it inside `components/ui/` where the relaxation applies. It never leaks into a feature file.
7. Colours, spacing and type come from the project's design tokens (CSS variables, both themes), not from the library's own palette utilities. Tokens are the other half of what makes a swap survivable.

## 5. Swapping a library later

Expected, not exceptional. With §4 followed, the work is bounded:

1. Keep the same wrapper names and the same props. The new library goes in behind them.
2. Replace the inside of `components/ui/` one wrapper at a time. The app stays runnable throughout, because feature code never referenced the old library.
3. Map the new library's tokens onto the existing CSS variable names rather than renaming variables across the app.
4. Check both themes and 360 px again, per `noptzy-web-core`.
5. Update `.claude/keputusan-proyek.md`: the new library, the date, the reason, and the new source URLs. Keep the previous entry as history.

Honest cost: with wrappers, a swap touches `components/ui/` plus the token file, so it is hours, not a rewrite. Without wrappers, a swap touches every screen. If feature files are already importing a library directly, fix that first — introduce the wrappers, migrate imports, then swap.

Trying two libraries side by side is also fine: build the same prototype screen in each (`noptzy-web-prototype` §2), compare, and only then wire one into `components/ui/`.

## 6. Output

Keep the answer short:

- The pick, in one line.
- One reason it fits this project.
- One alternative.
- One risk: price, licence, maintenance, or stack fit.
- One line that the choice can be swapped later, and roughly what that costs.

Do not compare the whole table back at the user. Write the choice into `.claude/keputusan-proyek.md`, then hand over to `noptzy-web-prototype`.
