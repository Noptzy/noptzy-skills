---
name: noptzy-web-core
description: Frontend standard for every Noptzy web app (bikin web, tambah halaman, tambah fitur frontend, bikin form, bikin tabel, aturan UI). TanStack Router SPA, UI and logic strictly separated, @web imports, two-tier RBAC, light and dark mode, and UX written for someone who has never used the app. Library-agnostic; the UI library comes from noptzy-web-ui-picker. Loaded by noptzy-start for any project with a web surface.
---

# Noptzy Web Core

**Every rule here blocks a merge.** Running code is not the bar: code that runs but breaks a rule here is debt. Do not copy an existing repo's shortcuts. Self-check with §22 before saying done.

| Layer | Tech |
|---|---|
| Framework | React 19 + TanStack Router SPA (file-based, `autoCodeSplitting`) + Vite |
| Server state | TanStack Query over a typed client generated from the backend's OpenAPI document |
| Client state | TanStack Store (selectors, `_stores/`) |
| Forms | TanStack Form kit (`createFormHook`) + Zod |
| Tables / virtual | TanStack Table / TanStack Virtual, behind the project's `DataTable` |
| Types | `openapi-typescript` from the backend's OpenAPI document |
| Headless UI | whatever the chosen library sits on — React Aria Components, Base UI, or Radix |
| Styling | Tailwind v4 + the chosen library + `cn()` + `cva`, design tokens for light and dark (§18) |
| Animation | `motion` — declarative variants |
| Landing routes | Aceternity UI via the shadcn CLI + `motion` + Lenis + `react-useanimations` — **read [landing.md](landing.md) before building any landing screen** |
| i18n | Paraglide, Indonesian first |
| Lint/format | Biome: tabs, double quotes, semicolons as-needed |
| Test | Vitest + Testing Library + MSW in `__tests__/` folders; Playwright for critical flows (§22) |
| Component workshop | **Ladle** — optional, all or nothing (§23) |

The UI library is whatever `.claude/keputusan-proyek.md` records. Everything below holds regardless of which one it is, because feature code only ever touches the project's own wrappers (`noptzy-web-ui-picker` §4).

## 1. Layout

**Split by RESPONSIBILITY, group by FEATURE.** A file holds one kind of thing for one feature; a folder holds one feature; a `libs/` folder holds one external library or one cross-cutting singleton.

```
apps/web/
  public/theme-init.js
  src/
    main.tsx
    router.tsx
    route-tree.gen.ts
    styles.css
    components/
      ui/            typography.tsx table.tsx guard.tsx empty-state.tsx
                     error-message.tsx section-boundary.tsx confirm-dialog.tsx
                     destructive-dialog.tsx inline-notification.tsx
                     data-table/ form/ index.ts
      features/
      layout/        app-shell.tsx page-header.tsx command-palette/ notification-center/
    libs/
      api/           client.ts unwrap.ts schema.d.ts permission.gen.ts index.ts
      auth/ errors/ toast/ rum/ presence/ theme/ driver/
      tanstack-query/ paraglide/ clsx/ constant/
    utils/
    routes/
      __root.tsx
      index.tsx
      _public.tsx
      _public/       login.tsx register.tsx forgot-password.tsx
                     reset-password.tsx verify-email.tsx invitation.tsx
      _authenticated.tsx
      _authenticated/
        _components/
        members.tsx
        audit/
          index.tsx _apis/ _hooks/ _schema/ _stores/ _constants/ _components/ __tests__/
```

- `route-tree.gen.ts` is generated. Never edit.
- **One concern per `_xxx` folder — never mix kinds.** `_apis` is API only, `_constants` constants only, `_stores` stores only. Module-scoped → the module's own `_xxx/`; truly global → `utils/` or `libs/constant/`.
- **Every folder exposes one `index.ts` barrel.** The outside imports the folder, not its internals. Exceptions: generated files and the primitives in `components/ui/*`.
- **Promotion path:** a feature starts as one file `<feature>.tsx`; promote to a folder when 3+ files of mixed kinds belong to it; split `_apis/<feature>.ts` into `keys.ts` / `queries.ts` / `mutations.ts` behind the barrel only when it nears 200 LOC. Never pre-promote, never pre-split.
- **Component placement:** feature-private → `<feature>/_components/`; reused by 2+ routes → `components/features/` (migrate all consumers in the same change); primitive or library wrapper → `components/ui/`; app shell → `components/layout/`.
- `routeFileIgnorePattern: "^(_apis|_hooks|_schema|_stores|_constants|_components|_data|__tests__)"`.

## 2. UI and logic never mix

Every file is exactly one of two kinds.

**UI files** — `.tsx` only, in `components/`, `_components/`, and route files:
- JSX, Tailwind classes, `cn()` / `cva` lookups, `<Typography>`, `<Guard>`, `<SectionBoundary>`, `motion` variants.
- Everything they render and every handler comes from **one** logic hook (`const view = useMembersTable()`) or from props.
- Must **not** contain `useQuery` / `useSuspenseQuery` / `useMutation`, API calls, `queryClient`, store writes, validation, formatting (`Intl`, date math, currency), computation over data (`filter`, `reduce`, `sort`, counting — mapping items to JSX is fine), permission checks other than `<Guard>`, or handler bodies with logic. An inline arrow may only forward an ID: `onPress={() => view.requestDelete(props.member.id)}`.

**Logic files** — `.ts` only, never `.tsx`, never JSX or class names: `_hooks/`, `_apis/`, `_schema/`, `_stores/`, `_constants/`, `utils/`, `libs/`.
- A component's hook returns a **view model**: ready-to-render values (formatted labels, tones, `isDeleteAllowed`), pagination meta, and named handlers.
- Pairing: `_components/members-table.tsx` ↔ `_hooks/use-members-table.ts`. A UI file with no behaviour needs no hook.
- Route files compose hooks and components only.

```ts
const membersRoute = getRouteApi("/_authenticated/members/")

export function useMembersTable() {
	const search = membersRoute.useSearch()
	const members = useSuspenseQuery({ ...memberListQueryOptions(search), select: toMemberRows })
	return {
		rows: members.data.rows,
		meta: members.data.meta,
		requestDelete: (memberId: string) =>
			membersDialogStore.setState((state) => ({ ...state, deletingMemberId: memberId })),
	}
}
```

```tsx
export function MembersTable(): ReactElement {
	const view = useMembersTable()
	return (
		<DataTable
			rows={view.rows}
			columns={memberColumns(view.requestDelete)}
			meta={view.meta}
			emptyMessage={m.members_empty()}
		/>
	)
}
```

Logic is unit-tested in `_hooks/__tests__/` and `utils/__tests__/` with MSW for HTTP. UI tests only check that the right things render and the right handler is wired.

## 3. Contract → types

The backend's OpenAPI document is the source of truth. There is no shared runtime code between web and api.

- The backend writes the OpenAPI document **and** a permission catalog generated from its permission enum → `src/libs/api/permission.gen.ts`.
- `openapi-typescript openapi.json -o src/libs/api/schema.d.ts` generates the types. Both run as one task (`pnpm gen:api`), are committed, and CI regenerates and fails on drift.
- Domain `T` types are **derived**: `type TMember = components["schemas"]["MemberListItem"]`. Never hand-written.
- Permission keys come only from `permission.gen.ts` (`PERMISSIONS`). Never hand-added, never fetched at runtime.

## 4. API client and the `unwrap` trio

```ts
export const api = createClient<paths>({ baseUrl: "/api", credentials: "include" })
```

- Envelopes: a single resource is `{ data }`, a page is `{ data, meta }`. **There is no `message` field** — users never see server text (§10).
- Never repeat the `{ data, error }` check in a `queryFn`. `libs/api/unwrap.ts` exports `unwrap`, `unwrapList`, `unwrapPage`; each takes the response and a fallback Paraglide message and **throws** the problem object on error, so boundaries and hook-level `onError` handle it.
- The only sanctioned `as` in the app lives inside the validated envelope guard in `unwrap.ts`.
- No free-standing fetch functions: the call + unwrap live inside `queryFn` / `mutationFn` in `_apis/`.

## 5. State model — which primitive owns what

| State kind | Owner | Never |
|---|---|---|
| Server data | TanStack Query | `useState` |
| Client/UI state (filters, tab, dialog open) | TanStack Store in `_stores/` + selector | `useState` / `useReducer` |
| List filters, sort, page | URL search params (`validateSearch`, §14) | store or state |
| Form state | TanStack Form kit (`useAppForm`) | `useState` per field |
| Derived value | Query `select` / Store selector | `useMemo` |
| Stable identity | plain function in the hook | `useCallback` |
| DOM ref | TanStack Form `field.handleRef` / Virtual ref | `useRef` |
| Cross-cutting context | TanStack Router context | `useContext` |
| Deep/shared state | TanStack Store + custom hook | prop drilling |

React's own state hooks are banned in feature code. TanStack hooks and library hooks (`useReducedMotion`, the UI library's internals, `react-hotkeys-hook`) are allowed, as is anything inside `components/ui/`. Effects go into `beforeLoad`, loaders, route `onEnter`, or `useQuery` — never a component body. If a need is not on this table, stop and ask.

## 6. Query key factory + `queryOptions`

Each feature's `_apis/<feature>.ts` owns its `T` types, the key factory (**query and mutation keys**), `queryOptions` factories, and mutation hooks. Never inline a key.

```ts
export const memberKeys = {
	all: ["members"] as const,
	lists: () => [...memberKeys.all, "list"] as const,
	list: (search: TMemberListSearch) => [...memberKeys.lists(), search] as const,
	details: () => [...memberKeys.all, "detail"] as const,
	detail: (memberId: string) => [...memberKeys.details(), memberId] as const,
	update: (memberId: string) => [...memberKeys.all, "update", memberId] as const,
}

export function memberListQueryOptions(search: TMemberListSearch) {
	return queryOptions({
		queryKey: memberKeys.list(search),
		queryFn: async () =>
			unwrapPage<TMemberListItem>(
				await api.GET("/admin/members", { params: { query: search } }),
				m.members_load_failed(),
			),
		placeholderData: keepPreviousData,
		throwOnError: true,
		staleTime: 30_000,
	})
}
```

The same factory serves the route `loader: ensureQueryData(...)` and `useSuspenseQuery(...)`: the loader primes the cache, the component always renders the success state.

## 7. Mutations — factory key + hook-level lifecycle

```ts
export function useUpdateMember(memberId: string) {
	const queryClient = useQueryClient()
	const toast = useToast()
	return useMutation({
		mutationKey: memberKeys.update(memberId),
		mutationFn: async (input: TUpdateMemberPayload) =>
			unwrap<TMember>(
				await api.PATCH("/admin/members/{memberId}", { params: { path: { memberId } }, body: input }),
				m.member_update_failed(),
			),
		onSuccess: () => {
			toast.show({ title: m.member_updated(), tone: TOAST_TONE.success })
			return queryClient.invalidateQueries({ queryKey: memberKeys.all })
		},
		onError: (error) => toast.show({ title: extractErrorMessage(error), tone: TOAST_TONE.error }),
	})
}
```

- Every `useMutation` has a `mutationKey` from the factory.
- Toast and invalidation live in the **hook-level** `onSuccess` / `onError` — they still fire after the component unmounts. The caller's `mutate(values, { onSuccess })` only closes the dialog or navigates.
- **Return** `invalidateQueries()` so Query awaits it. Prefer invalidation over `setQueryData` unless the response carries the full entity.
- Field errors from a 422 are applied to the form by the form hook (§9); everything else is the friendly toast.
- Never signal success before it is true.
- Optimistic updates only for one-shot toggles (`onMutate` snapshot → `onError` rollback → `onSettled` invalidate). Transactional CRUD waits for the server.
- Every mutating request sends the form instance's `Idempotency-Key`.
- Single `QueryClient` from `libs/tanstack-query/` with a real `staleTime`, `refetchOnWindowFocus: false`, GETs retried 2× with backoff, mutations never retried. Never copy server data into a store.

## 8. Routing, public entry, RBAC entry

- **Layout = file + sibling folder pair.** `_public.tsx` / `_public/`, `_authenticated.tsx` / `_authenticated/`. Both must exist. Multi-tenant inserts `$orgSlug.tsx` + `$orgSlug/`.
- Router context carries `{ queryClient, session }` (+ `orgRole` when multi-tenant). `__root` `beforeLoad` resolves the session once; children read `context.session`.
- `_authenticated.tsx` redirects to `/auth/login`, keeping the return path, when there is no session.

**The public area is mandatory, including for a dashboard-only project.** A dashboard with no way in is not shippable, so these ship in the same pass as the first dashboard screen:

| Route | Always | Notes |
|---|---|---|
| `_public/login.tsx` | yes | after login, return to the original path |
| `_public/register.tsx` | yes | multi-tenant: creates the organization and its first `owner` in one call, then lands on an empty-state dashboard. Invite-only: reachable only with a valid invitation token, and without one it shows a plain message with a link to login — never a blank screen, never a dead end |
| `_public/forgot-password.tsx`, `_public/reset-password.tsx` | yes | identical response whether the email exists or not |
| `_public/verify-email.tsx` | when verification is on | |
| `_public/invitation.tsx` | multi-tenant, and always for invite-only | accept, then straight into the org |
| 403 and 404 pages | yes | friendly, with a way back |

Hiding the register link is not enforcement; the server decides (`noptzy-backend-common`).

- **Privileged pages gate in `beforeLoad`** with `requirePermission(context.queryClient, PERMISSIONS.x.y)` — tier 1 of §12.
- Router-level boundaries are the default loading and error surface: `defaultPendingComponent`, `defaultErrorComponent`, `defaultPreload: "intent"`, `scrollRestoration: true`.

```tsx
export const Route = createFileRoute("/_authenticated/members/")({
	validateSearch: memberListSearchSchema,
	beforeLoad: ({ context }) => requirePermission(context.queryClient, PERMISSIONS.members.list),
	loaderDeps: ({ search }) => search,
	loader: ({ context, deps }) => context.queryClient.ensureQueryData(memberListQueryOptions(deps)),
	component: MembersPage,
})
```

## 9. Forms

- **Form kit via `createFormHook`** in `components/ui/form/app-form.ts`: `useAppForm` + `withForm` bound to shared `fieldContext` / `formContext` and field components (`FieldInput`, `FieldSelect`, `FieldTextarea`). Feature forms compose the kit — never a raw `useForm`.
- **One named form hook per form: `_hooks/use-<feature>-form.ts`.** Submit, field-error mapping from a 422 (`applyServerFieldErrors(form, error)`), the summary toast for missing fields, and change detection for the edit review step all live there, never in the component.
- **Zod schema + `<resource>ToFormValues(item)` mapper + `EMPTY_<RESOURCE>` defaults live in `_schema/`**, mirroring the API's constraints (lengths, enums, formats).
- Validate on blur and on submit. Submit-time shaping (trim, empty → `null`). `FieldError` reserves its line height, so there is no layout shift.
- Edit forms seed `defaultValues` once from `useSuspenseQuery` data via the `_schema/` mapper; re-sync is an explicit `key` remount or `form.reset`.
- **Create and edit happen in a modal**, not a new page. Edit adds the review step from §17 inside the same modal; delete uses `DestructiveDialog`.

## 10. Loading, errors, and what users see

Loading and error are **structural**, not props. A component inside a boundary has no `isLoading` / `isError` / `error` props and no inline `{error && …}`.

- **Route boundaries first:** `loader: ensureQueryData` + `useSuspenseQuery(sameOptions)` + the router defaults.
- **Section boundaries** where one card loads or fails on its own: the single `SectionBoundary` component (`QueryErrorResetBoundary` → `ErrorBoundary` → `Suspense`). Never hand-nest the trio.
- `ErrorMessage` and `EmptyState` are the reusable fallbacks. Never repeat an inline error or empty block.
- **Empty ≠ error.** The list owns its empty state via `emptyMessage`; never branch `rows.length === 0` at the call site.
- All user-facing text comes from `extractErrorMessage(error)` in `libs/errors/`, which maps the problem `code` to Paraglide. It never returns server text.

Backend errors are RFC 9457 problem details with a stable `code` (`noptzy-backend-common`). The web maps codes; it never shows `message`, `title`, a raw status, or JSON.

| Situation | What the user sees |
|---|---|
| 5xx, unknown code, network failure, timeout | Toast: "Ada yang salah di sistem kami. Coba lagi sebentar lagi." + "Coba lagi" where it makes sense; request ID in small text for support |
| Validation (422), empty required fields | Inline error under each field **and** a summary toast: "2 kolom belum diisi: Nama, Nomor HP". Scroll to and focus the first invalid field |
| 401 | Redirect to login with "Sesi kamu sudah habis, silakan masuk lagi." and return to the same page after login |
| 403 | Inline on the page: "Kamu tidak punya akses ke halaman ini. Hubungi admin organisasimu." Never a blank page |
| 404 | Friendly page with a button back to the list or the dashboard |
| 409 | Dialog: "Data ini baru saja diubah orang lain." with "Muat ulang data" |
| 429 | Toast: "Terlalu banyak percobaan. Tunggu {n} detik lalu coba lagi." counting down from `Retry-After` |
| Offline | Persistent banner: "Kamu sedang offline. Perubahan belum tersimpan." |

`errors[].location` (`body.email`) maps to the form field `email`; errors without a location go to the toast. Submit is disabled while pending; each form instance creates one `Idempotency-Key` when the modal opens.

## 11. Components — shape, primitives, accessibility

- Every component annotates its return type `: ReactElement`.
- Feature components read `props.x` — no destructuring (`const Icon = props.icon` for component-typed props). `components/ui/` is the tolerated exception.
- **Few props.** Many props means redesign, not another prop. Extract inline JSX blocks into named components; optional props get defaults inside the component.
- **No `? :` ternaries in UI:** render-or-nothing → `{cond && <X/>}`; two or more branches → `ts-pattern` `match().with().otherwise()`; conditional classes → `cn()` or a `Record` lookup. `.with(...)` arms use typed constants, never raw strings. Never `return null`; the empty side is `<></>`.
- **Text via `<Typography variant=…>`** (`title`, `sub-title`, `section`, `paragraph`, `caption`, `label`, `muted`) — zero raw `<span>` for text. `cva` owns the variant → class map.
- **Lists via `DataTable`** (§14) or `Table` for small static data — zero raw `<table>` in feature code.
- **Use the chosen library's accessible primitives** for inputs, dialogs, menus, and file upload rather than hand-rolling them, always through the wrapper in `components/ui/`.
- Fallbacks and defaults live in the component or hook (`Typography` renders `-` for empty) — no `{x ?? "-"}` at call sites.
- Display values are normalized: never render a raw `SNAKE_CASE` enum; use a label map from `_constants/`.
- Group with `<Fragment>` / `<>`, never a wrapper `<div>` without layout purpose. Stable unique ID keys — never labels or indexes.
- One icon library for static icons; landing routes add `react-useanimations` for animated ones ([landing.md](landing.md)). Images `loading="lazy"` + explicit width and height + `object-fit`. Animation through named `motion` variant objects, never inline `animate={{…}}`, and `useReducedMotion` respected.
- Relative sizing (`rem`, `max-w-*`), `min-h-dvh` instead of `h-screen`.
- Every input has a label; all actions reachable by keyboard; focus trapped and restored in dialogs; visible focus rings; contrast ≥ 4.5:1; semantic table markup inside `DataTable`.

## 12. RBAC — two tiers, both required

- Permission keys are the typed `PERMISSIONS` constant from `permission.gen.ts`. **Never a raw permission string anywhere.**
- **Tier 1 — route guard:** `beforeLoad: requirePermission(...)`.
- **Tier 2 — `<Guard>`**, the only component that calls `hasPermission`:

```tsx
export function Guard(props: TGuardProps): ReactElement {
	const auth = useAuth()
	const isAllowed = props.permissions.every((permission) => auth.hasPermission(permission))
	return <>{isAllowed && props.children}</>
}
```

- **Every** mutation or action trigger is wrapped in `<Guard>`, even when it matches the route's key. The **read view** is guarded too: one view-level `<Guard>` around the table or detail body, and action cells get their own.
- Never per-module `useXPermissions` hooks or `can*` flags. Hide, don't disable. Both tiers are UX; the server enforces (`noptzy-backend-common`).

## 13. Naming, TypeScript, imports

- **`type` only — never `interface`.** Aliases are prefixed `T` (`TMemberRow`). No `I` or `E` prefixes. Enum-like values are `as const` objects (`MEMBER_ROLE`) with a derived `T` type.
- No `any`. No `as` except the `unwrap.ts` guard. `import type` for type-only imports.
- Types come only from `schema.d.ts`. No raw string literals for backend enum values, including inside `ts-pattern`.
- kebab-case for every file and folder. TanStack Router syntax is exempt: leading `_` / `__` and `$param` segments.
- `tsconfig`: `strict`, `noUnusedLocals`, `noUnusedParameters`, `verbatimModuleSyntax`, `allowImportingTsExtensions`.
- **Imports use the `@web/*` alias** for anything outside the current folder: `import { DataTable } from "@web/components/ui"`. Relative imports only within one feature's own folder and its `_xxx/` siblings, always with the `.ts` / `.tsx` extension. Never `../../..`.

```json
{ "compilerOptions": { "baseUrl": ".", "paths": { "@web/*": ["./src/*"] } } }
```

Vite resolves the same alias and Vitest inherits it; `tsconfig.json`, the Vite config and the Vitest config must all agree, or the alias works in the editor and fails at run time. The workspace package keeps its own scoped name in `package.json`.

The API is symmetrical: it uses `@api/*` → its own `src/*` (`noptzy-backend-ts` §11). **Neither alias crosses the app boundary** — `@api/...` never appears in the web app, not even for a type, because the only contract between them is the generated OpenAPI document (§3). Do not install npm packages from a real `@web/*` or `@api/*` scope; if one is ever needed, rename that app's alias to `#web/*` or `#api/*` and change it everywhere in the same commit.

- Biome ignores generated files (`route-tree.gen.ts`, `schema.d.ts`, `permission.gen.ts`, `paraglide/generated/`). `components/ui/*` carries relaxations — never copy those into feature code.

## 14. List pages

Every list has, at minimum:

- **A filter bar on every list, visible without opening anything.** It lives inside the list's card header, as a **second row under the title and its one-line description**: the search box on the left **stretches to fill all the space up to the filters**, and the filters and sort sit on the right, so the row has no gap in the middle. A list with no search (only one or two selects, such as a sort) keeps them on the right of the title row instead of starting an almost empty row. Menus opened from the header align to the right edge so they never spill off the screen. Each filter is a custom select trigger showing `Label  Value ▾` ("Platform  Semua"), outlined darker while it differs from its default. A "Hapus filter" button appears as soon as anything differs from the defaults and resets all of them at once.
- **Sort, minimum set, on every list, dashboard lists included:** **Terbaru** and **Terlama** (by the list's main date), **ascending and descending on the main number** written in words ("Views terbanyak" / "Views tersedikit", "Durasi terlama" / "Durasi tercepat"), and **A–Z / Z–A** on the name or title. Options are grouped under small headings (Waktu, Angka, Judul) in the sort listbox, and each maps to an allowed `sort` + `order` pair from the backend. Sortable column headers are buttons too: clicking one sorts by it (numbers start descending, text starts A–Z), clicking again flips the direction, the header carries `aria-sort` and a direction arrow, and the sort listbox and the header always agree. The sentence under the list title names the current order ("Diurutkan dari views terbanyak").
- **Filtered results say so:** the footer summary changes to "3 konten cocok dengan filter", and a filter that matches nothing shows a filtered-empty row ("Tidak ada yang cocok" + what to change + "Hapus filter"), which is different from the list's true empty state.
- **Date range** on dashboards and on audit, activity, transactions, files and any time-series list: a segmented control of presets **7 hari, 30 hari, 90 hari, 1 tahun, Semua** next to the library's **DateRangePicker** for a custom range. The field shows the range as dates (`25/10/2026 – 24/11/2026`) with the calendar icon button at its end. The popover shows **one month only, never two side by side**, to save space: the month and year on the left, previous and next arrows on the right, weekday initials, then the grid with days of the neighbouring months dimmed. The chosen range must stand out: the start and end days are **filled accent circles in bold**, and every day between them sits on a **visible filled band** in a stronger tint of the accent (checked in both themes, never a faint wash), rounded at the start, the end, and wherever the band meets a row or month edge. Days after today are disabled. The first click sets the start, the second sets the end, applies the range and closes the popover; a one-line hint under the grid says what to click next. Picking a preset updates the field, applying a custom range deselects the presets, and the period and its comparison are written where the numbers are shown ("25 Okt – 24 Nov 2026 · Dibanding 24 Sep – 24 Okt 2026"). The old minimum also stands: presets for 1 hari / 1 minggu / 1 bulan / 1 tahun / Semua plus a custom from–to picker. Audit defaults to 1 minggu.
- **Search** box, debounced 300 ms, minimum 2 characters.
- **Filters** for the list's enums.
- **Pagination bar in the list's own footer.** It sits in the footer strip of the container that holds the list (the caption bar under the table, where the list's name lives), never as a separate band inside the table body and never floating elsewhere on the page. Left: the list's name with the summary under it, `Daftar konten` / `Menampilkan 1–10 dari 42 konten`. Right, in this order: the page-size control `10 / halaman ▾` opening a custom listbox of **10, 20, 50, 100, 500, 1000** with a check on the current one, then the page numbers. Page numbers always show the first two, the last two and the current page, with `…` for every gap: `1 2 … 4 5`, `1 2 … 5 … 9 10`; all of them only when there are four pages or fewer. Previous and next are **icon-only chevrons** (`‹` `›`) with `aria-label` "Halaman sebelumnya" / "Halaman berikutnya", disabled at the ends; never the words `Sebelumnya` / `Berikutnya`, never `«` `»`. The current page is filled with the accent colour. Show the last page as `500+` when `isTotalExact` is false; disable pages beyond the offset cap. Page sizes 500 and 1000 render through TanStack Virtual, never as 1000 real rows.
- **Rows open their detail.** Clicking anywhere on a row (or pressing Enter on it) goes to that item's detail page. The row's action menu and checkboxes stop the click from bubbling, so they never navigate by accident.
- **Media items show a thumbnail**, not a logo. A post, video or file row shows its own image (16:9 for landscape video, 9:16 for vertical video, 1:1 for posts), with the platform at most as a small badge on the thumbnail. A brand logo alone never stands in for the content.
- Empty, loading (skeleton rows, not a spinner replacing the table), and error states with retry.

Rules:
- All list state lives in the URL, validated by `validateSearch` with the same enums as the API, so lists are shareable and refresh keeps the view.
- Changing any filter, sort, range, search or page size resets `page` to 1.
- `placeholderData: keepPreviousData` so the table does not flash; prefetch the next page when `hasNext`.
- Request only the columns shown, via `view` (e.g. `view=compact` on mobile).
- Never filter, sort or paginate on the client on top of a server list.

One file per piece under `components/ui/data-table/`: `data-table.tsx`, `pagination-bar.tsx`, `page-size-select.tsx`, `page-number-buttons.tsx`, `build-page-numbers.ts`, `sort-select.tsx`, `date-range-presets.tsx`, `custom-date-range-picker.tsx`, `search-input.tsx`, `list-empty-state.tsx`, `list-error-state.tsx`, `list-skeleton-rows.tsx`, `use-list-search-params.ts`, `list-search-schema.ts`, `index.ts`, `__tests__/`. `build-page-numbers.ts` is tested for page 1, the last page, `totalPages` 0 and 1, and the inexact-total case.

## 15. File uploads

Presigned flow (`noptzy-backend-common`):
1. Validate type and size in the browser before asking for an upload URL.
2. Upload with `XMLHttpRequest` (fetch has no upload progress) so there is a real progress bar; cancel via `xhr.abort()`.
3. Retry network failures 3× with backoff; request a fresh presigned URL if the old one expired.
4. Call confirm. States: `pending → uploading → confirming → ready | failed`.
5. One file = one task; multiple files upload with concurrency 2–3, never all at once.

Files: `upload-file-to-storage.ts`, `use-file-upload.ts`, `validate-file-before-upload.ts` (logic) and `file-upload-progress.tsx` (UI), tests in `__tests__/`. Use the library's drop-zone and progress primitives through the wrapper — never a bare `<input type=file>`.

## 16. Performance and resilience

- Budgets: initial JS ≤ 200 KB gzipped; each route chunk ≤ 100 KB gzipped. Checked in CI; a regression fails the build.
- Core Web Vitals targets: LCP < 2.5 s, INP < 200 ms, CLS < 0.1. Measured on real users by `noptzy-observability-lite`.
- Every route defines `errorComponent` and `pendingComponent`; a global boundary catches the rest and offers reload.
- A network-status banner appears on network errors. GETs retry 2× with backoff; mutations never.
- Dates, numbers and money use `Intl` in `id-ID` and `Asia/Jakarta`.

## 17. UX rules — design for someone who knows nothing

**Assume the user has never seen this app, does not know our terms, is not technical, and will click the wrong thing.** Every screen must work without a tutorial.

**Words.** Plain Indonesian, no jargon: "Anggota" not "Member", "Simpan perubahan" not "Submit", "Hak akses" not "Role". Buttons say exactly what happens: "Tambah anggota", "Hapus 3 file" — never "OK" or "Proses". Every message says what happened and what to do next.

**Every page.** A clear title and one sentence under it saying what the page is for. One obvious primary action, secondary actions quieter. Breadcrumbs or a back button; never a dead end. Empty state explains what will appear and offers the first action ("Belum ada anggota. Tambah anggota pertamamu"), never just "No data". Loading states say what is loading; skeletons keep the layout stable.

**Forms.** Fields stack in one column, top to bottom, on login, register and every short form (two columns only inside a wide settings card, never on auth pages). Label above every field and **nothing under it by default**: no helper sentence ("Dipakai untuk masuk", "Ketik sekali lagi"), no "Contoh: …" line, no constraint reminder. An example the user truly needs goes in the placeholder (`https://youtu.be/…`); a constraint ("minimal 12 karakter") appears only as the field's error when it is broken. When every field in a form is required, mark none of them; when only some are, mark the optional ones "opsional". Prevent mistakes instead of reporting them: date pickers instead of typed dates, masks for phone and rupiah, selects instead of free text, save disabled until something changed. Long forms split into steps with progress ("Langkah 2 dari 3").

**Password fields.** Always masked (`type="password"`) by default. The only way to reveal it is an **eye icon button inside the input**, at its end: eye when hidden, eye-off when shown, `aria-label` "Tampilkan password" / "Sembunyikan password" and `aria-pressed` reflecting the state. Never a text button ("Tampilkan", "Show") beside or inside the field, never revealed by default, and revealing resets to masked when the form is submitted or the page changes. Keep `autocomplete="current-password"` or `"new-password"` so password managers still work.

**App shell and cards — change only what was rejected.** The main area sits flush against the sidebar, divided by a hairline, and the sidebar header and the top bar share one height and one hairline; the main area is never an inset rounded card floating on the canvas. **Cards keep the bento shape**: a tinted outer frame (about 6 px of padding, about 28 px radius) around a white inner panel (about 22 px radius), with a caption strip under the inner panel for pagination, totals or form actions that belong to the whole card. Buttons, inputs, popovers, dialogs and toasts keep the library's default rounding (pill buttons included). When the user rejects one rounded element, change that element only; never flatten every radius in response.

**No empty corner in a card header.** A card header has the title and one-line description on the left and something useful on the right: the list's filters and sort, the card's main action ("Simpan perubahan", "Atur jadwal", "Buka folder data"), or the period the numbers cover ("25 Okt – 24 Nov 2026 · Dibanding 24 Sep – 24 Okt"). If nothing belongs there, merge the card into its neighbour instead of leaving a gap. Actions that save the whole card go in that header, not in a separate strip below it.

**Sidebar layout.** Top to bottom: the logo row (same height as the top bar), the primary action as a full-width button with its keyboard shortcut ("Tambah konten  N"), the page links with a count on the right where one exists ("Konten 42"), a data-sources or secondary section under a sentence-case muted heading ("Sumber data", never UPPERCASE TRACKED), and the account row pinned to the bottom above a hairline. The active page is a solid ink row (dark in light mode) with its icon in the accent colour, not a white card with a border and not an accent tile around the icon. The collapse toggle lives either at the left of the top bar, before the breadcrumb, or on the right edge of the sidebar header (the `sidebar-polish` placement); it is never a row at the bottom of the sidebar. On mobile the same button opens the drawer. A source with a problem shows an icon plus words in the warning ink ("⚠ Login ulang"), never a coloured dot on its logo.

**App shell — the sidebar is mandatory.** Every dashboard has a **sidebar**, on every authenticated page, never a top-nav-only layout and never a landing-style hero. The sidebar can be **collapsed to an icon rail and expanded again** by a visible toggle (and `Ctrl+B`); collapsed icons show their label as a tooltip; the state is remembered per user. On mobile it becomes a drawer opened from a menu button. It holds the page navigation, the command-palette entry, and the account menu at the bottom. Same order and same icons on every page.

**Page chrome on every dashboard page.** Top to bottom: a **breadcrumb** (`Reach / Konten / Resep nasi goreng`, every part but the last a link), the **header** (the page title, one per page), the **sub header** (one sentence saying what the page is for, plus the page's primary action on the right), then the content. The **search** sits in the top bar on every page as a real input ("Cari konten, halaman, atau cara…", `Ctrl+K` focuses it), and its results open as an **inline dropdown under the input, not a modal**: the page stays visible behind it and nothing dims. Results are grouped into **sections, each with a title and a one-line sub description** on the same row ("Konten — Buka detail konten yang sedang kamu lacak", "Halaman — Pindah ke bagian lain Reach", "Tindakan — Lakukan sesuatu tanpa mencari tombolnya", "Panduan — Tur singkat yang menunjukkan langkahnya satu per satu"). Each result has a leading visual (the item's own thumbnail for content, a tinted icon tile for pages and actions), a title, a muted description line and a plain muted hint on the right ("Buka", "Jalankan", "3 langkah"), not a chip. The typed text is **highlighted** in each title. Arrow keys move a visible active row, Enter opens it, Esc closes; a footer strip shows those three keys. On mobile a search icon opens the same panel full width under the top bar with its own input. The **Panduan** section starts the matching driver.js tour ("Cara menambah konten", "Cara menghapus konten", "Cara memperbarui sesi"), so a user never has to ask how to do something. Each tour is the one registered in `libs/driver/tours/` (§19).

**Notification center on every dashboard page.** A bell icon button in the top bar, next to the search, with a count badge in the accent colour while anything is unread (`aria-label` "Pemberitahuan, 3 belum dibaca"). It opens a popover anchored to the bell (full width under the top bar on mobile) containing, top to bottom: the title "Pemberitahuan" with a one-line description and a **"Tandai semua dibaca"** button on the right; filter tabs **Semua** and **Belum dibaca**, each with its count, and a gear icon linking to notification settings; the list, **grouped under time labels** ("Hari ini", "Kemarin") that stick while scrolling, with repeated events batched into one item ("28 konten diperbarui", not 28 items). Each item **shows its real subject**, never a generic icon tile: the content's own thumbnail, the platform's logo, or the stacked logos of the platforms involved, with a small round kind badge on its corner (trend, heart, warning, check, plus) in that kind's colour. Next to the title sits the time; under it one sentence saying what happened and why it matters, then, when it helps, one line of evidence or a next step: a mini sparkline with the number ("71 rb views kemarin"), progress toward the next milestone ("74,5 rb menuju 100 rb"), or the action buttons ("Perbarui sesi" / "Nanti saja"). **Unread** is shown by a faint neutral wash on the row, a thin ink edge on its left and a heavier title, plus "Belum dibaca" for screen readers — never a dot, never a coloured wash, and never a coloured kind label with a dot before it. A footer shows "Menampilkan 4 dari 28" with "Lihat semua ›". Marking read removes the wash, clears the badge and confirms with a toast. An empty filter explains itself ("Semua sudah dibaca. Kabar baru muncul di sini saat ada lonjakan atau masalah.").

**No native controls.** Every visible control is the library's component or a styled wrapper, never the browser's default look: no native `<select>` dropdown, no default `<details>`/`<summary>` disclosure triangle used as a menu, no browser number spinners, no default file input, no default date picker, no search-input clear "×", no default checkbox or radio. Menus, listboxes and popovers are buttons with `aria-expanded` that open a styled panel, close on outside click and Esc, and return focus to their trigger.

**No clashing colours.** Colours that fight each other are a bug, the same as an overlap. A surface carries one tint at most, and anything on it is neutral or belongs to that same tint: no coloured wash behind items that carry their own colours (an unread or selected row gets a neutral wash plus one thin accent edge, not an accent-tinted background under blue, amber and pink icon tiles), no accent-coloured text or button inside a warning, success or danger surface (actions there use the neutral secondary style, or the danger style for destructive ones), no brand-coloured logos on an accent fill (inside an accent-filled card logos turn monochrome in the card's ink), and no second accent hue next to a status colour. Check every screen in dark mode too, where muddy mixes show first. **Every button must read as a button on every surface it sits on**, in both themes: the secondary style has its own fill clearly lighter than the surface plus a 1 px outline (a grey fill that melts into a dark card, popover or warning banner is a bug), the ghost style is muted text that gains a fill on hover, and small chips or tracks inside popovers (evidence strips, progress tracks) use a foreground-based tint so they stay visible on any background.

**Type for numbers and labels.** Numbers use the interface font with tabular figures (`font-variant-numeric: tabular-nums`) so columns line up; never a monospace font for data, dates or counts. Labels, section headings, table headers and captions are sentence case in the normal letter spacing; no UPPERCASE with wide tracking anywhere.

**Restrained palette, lively behaviour.** A screen uses a neutral base, one strong accent area at a time and at most three to five supporting hues, each with a job (a metric, a status, a platform). When a screen feels flat, add meaning and motion, not more coloured fills: real thumbnails and logos instead of generic tiles, small evidence lines (sparklines, progress toward a goal), and purposeful micro-interactions. Before building a screen, search the web for references (real products' versions of the screen, imagery that fits the subject, icon sets and animated icons), and use licensed images or assets you make yourself, with sources recorded.

**Purposeful micro-interactions.** Motion explains a change or confirms an action, and nothing loops. The set to reuse: the bell rings once on load while anything is unread; notification kind badges pop in and their icons draw themselves when the panel opens; a chart's line draws itself and its fill fades in when the shown metric changes; a refresh icon spins once on hover, a plus turns a quarter on hover, an outbound-link arrow nudges up-right, navigation icons pop slightly on hover, the theme icon tilts. Durations stay between 150 and 700 ms with one easing curve, icons animate on hover or on a state change rather than constantly, and `prefers-reduced-motion` turns all of it off while keeping the final state visible.

**Colour with a job.** Tables, modals and notifications are never plain grey boxes, and the colour always says something:
- **Tables:** a tinted header row; the leading metric shows its value in bold with a thin bar in the metric colour scaled to the largest value on the page; the first three ranks are emphasised; the platform is identified by the badge on the thumbnail and its name in muted text; the hovered row gets a thin accent edge on the left. No coloured dots in headers or before names.
- **Modals:** a soft wash at the top of the dialog in the dialog's tone (accent for create, danger for delete) and a tinted icon tile beside the title. Create dialogs show what is accepted (the supported platforms as small logo chips). Destructive dialogs show the exact item being removed, with its thumbnail and what is lost ("84 catatan angka ikut terhapus"), on a danger-tinted card.
- **Notifications:** each kind has its own tile colour and kind label, unread rows carry the accent wash, the badge and active filter use the accent.
The tints come from the metric and status tokens in both themes, never a new hard-coded hex, and text on a tint still meets 4.5:1.

**No dots as labels or status, anywhere.** A coloured dot before a word ("● Views", "● YouTube", "● Lonjakan", "● Online") or on its own as an unread or warning marker is banned in tables, legends outside charts, notifications, sidebars and cards. Identity comes from the real logo, icon or thumbnail; state comes from an icon plus words; unread comes from a wash, an edge and weight. The only coloured marks allowed are inside a chart (a small square swatch in a tooltip or legend next to the series name) and counts in a badge.

**Metric cards above a chart are tabs.** When a page shows several numbers (Views, Likes, Komentar, Disimpan, Dibagikan) and a chart, every number gets its own chart, and the cards are the tabs that switch it (`role="tablist"`, arrow keys move between them). The selected card takes the accent fill and **widens a little** to show more detail beside its main number (the per-platform split with logos and values, or 7-day total and daily average on a detail page); the others stay on the plain card surface, carrying their metric colour only in the icon and the sparkline (a faint tint of it on hover), so one strong colour block is on screen at a time. On narrow screens the selected card spans the full row instead. The chart below names the metric ("Likes per hari"), its total and its peak, and its tooltip breaks the day down per source. A platform that cannot supply a number says so in the card and the chart description instead of showing zero.

**No rounded slop.** No decorative rounded box behind a page header, no glowing or dotted panel wrapped around a title, no glowing gradient border that follows the cursor, no pill-shaped frame around a block of text for looks. Radius belongs to real containers (cards, inputs, buttons, dialogs, popovers) and follows one scale; a heading sits on the page, not inside an ornamental rounded tile.

**Full width.** Dashboard content uses the width it is given. No `max-width` that leaves empty bands on the left and right of a wide screen; cap width only for running text (≈ 70 characters). Tables, charts and card grids grow with the window.

**Collapsed sidebar.** When the sidebar is collapsed to its rail, every item is an icon centred in the rail, every control fits inside the rail (the primary action becomes an icon button the size of the other items, the account becomes its avatar), and every item has a tooltip with its label. Nothing pokes out past the rail's edge. A count is hidden while the rail is collapsed: never a dot, never a pill. When the project uses `sidebar-polish`, padding and row height come from its knobs (`--sb-pad`, `--sb-row`, `--sb-icon`, `--sb-gap`, `--sb-radius`), set once on the app shell, never from raw pixel offsets.

**On/off choices are switches.** A setting that is on or off, or a list of things to show or hide (columns to display, notifications to receive, platforms to track), uses the library's **Switch**, one per row with its label on the left. Checkboxes are only for selecting rows in a table and for agreeing to terms.

**Nothing overlaps.** No element covers another: text over text, a button over a border, a tooltip over its own title, a popover clipped by a table cell, a chart label over a line. Check it the same way every time — a Playwright pass that compares the bounding boxes of visible text and controls inside each container, with menus, tooltips and dialogs opened — before showing a screen. Popovers render in a layer above the table (portal or `position: fixed`), never inside a cell that clips them.

**Charts are calm and readable.** Smooth lines (monotone curve), a soft area fill, few gridlines, axis labels in the muted text colour. Tooltips keep a fixed line height so the date, the total and each row never touch, and they flip to stay inside the chart.

**Detail pages — tabs, not one long scroll.** When a detail page has more than one kind of information (overview, history, settings, logs), split it into **tabs** using the library's Tabs component: the sidebar moves between sections of the app, tabs move between parts of one record. The active tab lives in the URL (`?tab=riwayat`) so refresh and sharing keep it. Each tab holds one topic; the header above the tabs (title, key numbers, primary action) stays the same across tabs. A simple page with one kind of information has no tabs.

**Incomplete profile or required setup.** An **inline notification** inside the page — not a toast, not a modal: "Profilmu belum lengkap: Nomor HP dan Foto belum diisi." + "Lengkapi sekarang" opening the form scrolled to the first missing field. On the profile page each missing field gets an inline hint plus "4 dari 6 data terisi". Dismissible for the session, returns until complete. The API supplies `missingProfileFields`, so the rule lives in one place.

**Delete — destructive confirmation.** Always a dialog. Red destructive styling; the title names the item ("Hapus anggota Budi Santoso?"); the body says what will be lost and whether it can be undone. Focus starts on **Batal**. The destructive button repeats the action ("Ya, hapus Budi"). High-impact deletes require typing the item's name. Bulk delete states the count. After success: toast with **Urungkan** for 10 seconds when the item is soft-deleted.

**Edit — confirmation before saving.** Saving changes to an existing record switches the same modal to a review step listing only what changed, before → after: "Hak akses: Anggota → Admin". Buttons "Periksa lagi" (focused) and "Ya, simpan". Nothing changed → save disabled, no dialog, no request. On failure the form keeps everything typed. Leaving with unsaved changes asks "Perubahan belum disimpan. Tetap keluar?".

**Feedback.** Every action gives it: spinner and "Menyimpan…" while pending, then a toast. **Use the library's Toast and all of its variants, not one generic box:** `success` for things that worked, `warning` for partial results ("14 konten TikTok dilewati"), `danger` for failures, `accent`/info for neutral guidance ("Halaman login TikTok terbuka"), and default with a fitting icon (trash after a delete, gear after a setting). Long work uses the **loading toast that turns into the result** (spinner "Mengambil angka terbaru…" → success "Angka diperbarui"), never two separate toasts. Toasts carry an action when there is a next step ("Urungkan", "Lihat", "Perbarui sesi", "Buka folder"). They stack with the newest in front, expand on hover, pause their timer while hovered, show at most 3, auto-dismiss after 5 s except `danger`, which stays until closed, and sit top-right below the top bar on desktop, bottom on mobile, with `aria-live`. The toast region renders **above open dialogs** (the browser's top layer or the library's portal), so a validation toast is never hidden behind a modal's backdrop; inside a form the same error also appears inline under the field. No action finishes silently: a create, edit, delete, import, refresh or failed request always ends in a toast or, for something the user must acknowledge (a failed bulk job, a session that expired), a centered confirmation modal in the SweetAlert style — icon, one-line title, one sentence, one or two buttons. Every delete goes through the destructive confirmation below; there is no delete without it.

**Layout.** Icons come with a text label (icon-only for universal symbols, still with tooltip and `aria-label`). Tap targets ≥ 44 × 44 px; works from 360 px up. Same things in the same place on every page. A "?" help icon next to anything a beginner would not understand.

**No decorative status pills.** Never place a small rounded chip holding a coloured dot, a pulsing dot or a tiny icon plus a tagline, above a heading or anywhere else, as ornament: "Tanpa daftar, langsung pakai", "Baru", "Sekarang beta", "Sistem aktif". It reads like live status and reports nothing. Put the message in the heading or the sentence under it, or drop it. A real state (a scan verdict, a job status) is shown where it applies, as icon plus words, from real data.

**No decorative pills on cards or notices either.** The same ban covers three shapes that keep reappearing:
- A **pill-shaped notice** — a rounded capsule holding a dot or icon and a short message ("● TikTok perlu login ulang · 2 hari"). A problem the user must act on is an inline notification (the library's Alert) spanning its container, with the full sentence and the action button; a passing result is a toast.
- A **label pill on a card or metric** — a tinted capsule around the card's own name ("👁 Views", "Komentar"). A card's label is plain text, optionally with a plain icon before it, no background, no capsule.
- A **status pill** — "Online", "Aktif", "Terhubung" in a coloured capsule. Status is an icon plus words in the row it describes, in normal text colour.

**No dead space.** Every element either hugs its content or fills its row on purpose. Never stretch a pill, tab, button or badge wider than its label so it carries empty padding, and never force equal-width columns on a segmented control whose labels differ in length. A tab group hugs its tabs (`inline-flex`, each tab sized to its label); if the labels do not fit at 360 px, shorten the labels instead of stretching or wrapping them.

**No empty space inside a card.** A card or container that holds content ends where its content ends. It is never stretched taller than its content because a sibling in the same row is taller, and it never carries a blank band at the bottom or side. When two cards share a row and their content differs in height, rebalance: move content so the column heights match, give the shorter card real content that belongs there, align to `items-start`, or stack them. No fixed `min-height` or `h-full` on content cards to "even things out".

## 18. Dark and light mode

- Both modes are required for every screen, component, chart and empty state. A feature is not done if it only looks right in one.
- Default follows the system; a toggle offers **Terang / Gelap / Ikuti sistem**. Saved to the user's profile and mirrored in `localStorage` (wrapped in `try/catch`).
- Colours only through design tokens (CSS variables). No hard-coded hex in components. Every token has a light and a dark value.
- No flash of the wrong theme: `public/theme-init.js` loaded in `<head>` sets the class before first paint (an external file, because the CSP forbids inline scripts).
- Contrast ≥ 4.5:1 in **both** modes. Status colours stay distinguishable in both and are never the only signal — add icon and text.

## 19. Tours and feature search

**Tours (driver.js), added once a feature is stable.** 3–7 steps, auto-start on first visit to that feature, skippable and restartable from a "Lihat tutorial" button. Steps target `data-tour="members-add-button"` attributes, never CSS classes. One file per tour in `libs/driver/tours/`, registered in `tour-registry.ts`. Completion stored per user on the server. Popovers follow the theme tokens and never cover the element they explain. A Playwright check opens each tour and asserts every `data-tour` target exists.

**Search (command palette).** `Ctrl+K` / `⌘K` focuses the visible search input in the header; results drop down inline under it, never in a modal, grouped into titled sections with sub descriptions as §17 describes. Searches content, pages, actions and tutorials. The index is static, built from the route and tour registries, with Indonesian synonyms ("hapus user", "keluarkan anggota", "lupa password"), fuzzy and typo-tolerant. Every entry declares `permissions: [PERMISSIONS.x.y]` and renders inside `<Guard>`, so the palette never calls `hasPermission` itself and never shows what the user cannot open. Shows recents and suggestions before typing; "Tidak ditemukan" offers "Lihat semua tutorial". UI in `components/layout/command-palette/`, logic beside it as `.ts`, `Ctrl+K` via `react-hotkeys-hook`.

## 20. Local development

Vite proxies `/api` → the backend port so cookies stay same-origin. In staging and production Nginx serves the SPA and proxies `/api` (`noptzy-env-deploy`).

## 21. Adding a frontend feature

1. **Contract first:** the endpoint exists; `pnpm gen:api` regenerates `schema.d.ts` and `permission.gen.ts`.
2. `_apis/<feature>.ts`: `T` types, key factory (query **and** mutation keys), `queryOptions`, mutation hooks with hook-level `onSuccess` / `onError`, all through `unwrap*`.
3. `_schema/`: Zod schema, `toFormValues` mapper, `EMPTY_` defaults, list search schema.
4. `_hooks/`: `use-<feature>-form.ts` and one view-model hook per behavioural component.
5. `_stores/`: dialog and selection state.
6. `_constants/`: label maps, tone maps, option lists.
7. `_components/`: UI only — `DataTable` + columns, kit form fields, `ConfirmDialog` / `DestructiveDialog`, every action in `<Guard>`, text via `Typography`, `data-tour` on tour targets.
8. Route file: `validateSearch` + `beforeLoad: requirePermission` + `loader: ensureQueryData` + view-level `<Guard>`; composes hooks and components only.
9. `__tests__/` for hooks, schema and utils, covering the full worst-case matrix in §22.1 — not only the success path. Add a Playwright flow only if this feature is one of the critical ones in §22.3.
10. Check both themes, 360 px, keyboard-only, and the beginner test in §17.
11. Follow the locked prototype in `design/prototype/`; a visual change after the lock is recorded in `.claude/keputusan-proyek.md`.

## 22. Testing — three layers, and worst cases in every one

The API half has the same obligation (`noptzy-backend-common` §11). Neither half is exempt because the other one is covered.

| Layer | Tool | Answers |
|---|---|---|
| Logic | Vitest + fakes + MSW, in `__tests__/` | does this hook, schema or util behave, including when things go wrong |
| Component | Vitest + Testing Library (jsdom) | does this component render the right thing and wire the right handler, in every state |
| End-to-end | Playwright, real browser against a real built app and a real API | does the whole thing actually run |

**Test files live in a `__tests__/` folder inside the same directory as the source, one file per source file** — never beside it:

```
src/routes/_authenticated/members/_hooks/use-members-table.ts
src/routes/_authenticated/members/_hooks/__tests__/use-members-table.test.ts
```

### 22.1 Worst cases — the frontend matrix

A test file that only checks the success path is incomplete here exactly as it is on the backend. For every feature, cover what applies:

1. **Happy path**, and that the right handler was called with the right ID.
2. **Every server error the feature can receive**: 500 and an unknown code → the generic toast and **no server text anywhere in the output**; 422 → inline error per field plus the summary toast plus focus moved to the first invalid field; 401 → redirect with the return path; 403 → inline message, not a blank page; 404 → the friendly page; 409 → the reload dialog; 429 → the countdown from `Retry-After`.
3. **Network failure and offline**: the banner appears, the retry works, and a mutation is not reported as successful.
4. **A slow response**: the pending state shows, submit is disabled, and a double click produces **one** request with one `Idempotency-Key`.
5. **Empty, one, and many**: the empty state renders (and is not the error state), one row renders, and a thousand rows do not freeze the table.
6. **Hostile content**: a 200-character name, long Indonesian labels that wrap, emoji and unicode, whitespace-only input, and a `%` or `_` in a search box — nothing overflows and nothing is interpreted.
7. **Permissions**: with the permission the action renders, without it `<Guard>` hides it, and the view-level guard hides the body.
8. **Session expiry mid-form**: the warning appears, unsaved input is not silently lost, and the redirect keeps the return path.
9. **Form specifics**: validation on blur and on submit, nothing-changed leaves save disabled with no request, server field errors land on the right fields, and a failed submit keeps everything typed.
10. **Both themes and 360 px**, and the flow completed with the keyboard only.

MSW is what makes most of this cheap: the scenario is a handler that returns the status or the delay you want, so an error path is as easy to test as a success path. There is no excuse for skipping them.

### 22.2 Chaos on the frontend

The backend's chaos work (`noptzy-load-chaos`) proves the server degrades correctly. The frontend's job is proving it stays usable while that happens, so the equivalents belong here:

- MSW scenarios that inject latency, random 500s, and dropped connections across a whole flow, not one request — the app must not end up in a state where a spinner never resolves or a dialog cannot be closed.
- A Playwright run against a backend with a fault injected (the storage or cache experiment from `noptzy-load-chaos` §7): uploads fail cleanly, presence badges disappear instead of erroring, and every other page keeps working.
- Reload in the middle of a multi-step form, and two tabs doing the same mutation.

### 22.3 Playwright — what it is for, and what it is not

Playwright opens a real browser against the real built app and the real API. It is **not** a replacement for unit tests: it is slow, it is the easiest layer to make flaky, and a failure tells you something broke without telling you where. So it is the thinnest layer, not the thickest.

What only it can catch: the app does not boot at all. A missing environment variable, a broken route tree, a CSP that blocks `theme-init.js`, a cookie that never arrives because of a `SameSite` mistake, a generated client that no longer matches the API — every one of those passes unit tests and fails a real browser.

So: **5 to 8 flows, no more.**

1. Register → organization created → landed on the empty-state dashboard.
2. Login → the intended page → logout.
3. Forgot password → reset → login with the new password.
4. One list page: search, filter, sort, change page size, page forward, and a shared URL restoring the same view.
5. Create → edit with the change-review step → delete with the destructive confirmation, each ending in its toast.
6. A permission-denied page as a lower-privileged user.
7. Theme toggle, with no flash of the wrong theme on reload.
8. Every registered tour: open it and assert each `data-tour` target exists, so a removed button cannot leave a broken tour.

Rules: run against a built app and a real API started by the compose file in CI, never against mocks (mocking here removes the only thing this layer proves). Seed data through the API or the seed command, never by clicking. Select by role and accessible name, never by CSS class. No arbitrary sleeps — wait for the state. Each test creates and cleans up its own data so they can run in parallel. On failure keep the trace, the screenshot and the video.

**Where it lives:** `apps/web/e2e/`, outside `src/`.

```
apps/web/e2e/
  playwright.config.ts
  flows/      register.e2e.ts  login.e2e.ts  reset-password.e2e.ts  ...
  support/    seed.ts  sign-in.ts
```

- **Black box.** It reaches the app through `BASE_URL` and the API through `API_URL`, both from the environment. It imports nothing from `src/` except the generated `schema.d.ts`, for typed seeding.
- **Files are `*.e2e.ts`**, and the config sets `testMatch: "**/*.e2e.ts"`. Vitest gets `exclude: ["e2e/**"]` and the app `tsconfig` excludes `e2e/`, so neither tool picks up the other's files.
- **The stack is started by CI, not by this folder.** API, database and cache come from the compose file; `webServer` only serves the built web.
- **`@playwright/test` is a dev dependency of `apps/web`.** The browsers are installed only in the CI e2e job. The suite is its own moon task, `e2e`, in `apps/web/moon.yml`, so `moon run :test` stays fast.
- **`test-results/` and `playwright-report/` are git-ignored.** Traces and videos are CI artefacts.

**Accessibility scan inside the flows.** `@axe-core/playwright` is a dev dependency of `apps/web`. A flow that ends on a page the user lands on (login, a list, a detail page) runs `new AxeBuilder({ page }).withTags(["wcag2a", "wcag2aa"]).analyze()` and asserts that `violations` is empty. The theme-toggle flow runs it in both themes, so contrast is checked in light and dark (§18). A false positive is silenced for that one case with `.exclude(selector)` or `.disableRules(rule)`, with the reason in the pull request; never a blanket disable. Axe finds only part of the accessibility problems, so it adds to the keyboard checks and to `fixing-accessibility`, and replaces neither.

## 23. Component workshop (Ladle) — optional, and all or nothing

**Ladle** is the choice here when the project wants one: it is React-only, which this stack is, Vite-native and near-zero-config, with TypeScript, accessibility and theme support built in, and it uses **CSF — the same story format as Storybook**, so the decision is reversible and the story files are portable either way.

What it is for: rendering one wrapper component at a time, outside the app, in the states that are awkward to reach by clicking — empty, loading, error, zero rows, one row, a thousand rows, a 200-character name, wrapped Indonesian labels, disabled — and in both themes. It overlaps two things that already exist, so it gets exactly one job and no more: `design/prototype/` settles the look before the build, and §22 is what *verifies* behaviour. **Ladle shows; tests check.** If only one of the two gets built, build the tests.

The rule is all or nothing:

- **If it is installed, every primitive in `components/ui/` has a story**, covering its states, in light and dark.
- **If those stories do not exist, it is not installed.** A workshop with zero stories starts up, shows an empty sidebar, and still costs dependencies, CI time and upgrades. Installed-and-empty is the worst of both, and it is the state a project generator's add-ons leave behind.
- Stories are UI files and follow §2 and §13: `.tsx`, kebab-case, no logic, sample data only.
- Feature components get no stories by default — they are covered by §22 and by the locked prototype.
- Stories can be imported into Vitest, so one state is defined once and used by both the workshop and the component test. Prefer that over describing the same state twice.
- **Off by default.** The starting layout installs no workshop. A project that wants one gets Ladle. A Storybook that arrives with a template or generator counts as installed: write the stories, or delete `.storybook/`, the `storybook` and `@storybook/*` dependencies and their scripts.
- **It lives in `apps/web`.** Config in `.ladle/`, stories as `<primitive>.stories.tsx` next to the primitive in `components/ui/` (Ladle's default glob is `src/**/*.stories.{js,jsx,ts,tsx,mdx}`), `ladle serve` to develop and `ladle build` for a static build.
- **Themes come from `.ladle/components.tsx`.** Its `Provider` receives `globalState.theme` and applies the project's dark-mode class (§18), so both themes render with the project tokens.
- **Primitives need no router or query context**, so a story needs nothing beyond that provider. A component that needs `Link`, a loader or a query client is a feature component and gets no story.
- It is a development tool; a published build is never public without authentication.

## 24. Self-check — every box blocks

```
[ ] UI files are .tsx with no queries, mutations, API calls, validation, formatting or data computation; logic files are .ts with no JSX
[ ] every behavioural component reads one view-model hook from _hooks/; route files only compose
[ ] type only, T-prefixed; zero interface / I / E; zero any; zero as (except unwrap's guard)
[ ] cross-folder imports via @web/* (api side: @api/*); same-folder relative imports with extensions; no ../../ climbing; no @api/* import anywhere in the web
[ ] the UI library is imported only inside components/ui/; feature code imports the wrapper
[ ] every component annotates : ReactElement; feature components read props.x
[ ] types only from schema.d.ts; generated files untouched; PERMISSIONS.* everywhere, never raw strings
[ ] zero React state hooks in feature code; no effects in component bodies
[ ] zero ? : ternaries in UI; ts-pattern .with() on typed constants
[ ] text via Typography; lists via DataTable / Table; library primitives for inputs and uploads
[ ] loading/errors via router boundaries + SectionBoundary; empty != error; list owns emptyMessage
[ ] no server text shown anywhere; extractErrorMessage maps codes to Indonesian; 422 → inline + summary toast
[ ] _apis: key factory with query AND mutation keys, queryOptions, mutation hooks; never inline keys
[ ] toast + returned invalidation in hook-level onSuccess; onError toast in the hook; mutate callback only closes or navigates
[ ] loader ensureQueryData + useSuspenseQuery on the same options; real staleTime
[ ] forms: useAppForm kit; use-<feature>-form.ts; schema + mapper + EMPTY_ in _schema/; create/edit in a modal
[ ] delete → DestructiveDialog; edit → review step with only changed fields; success → toast
[ ] incomplete data → InlineNotification, not toast or modal
[ ] RBAC: beforeLoad requirePermission AND <Guard> on every action and on the read view
[ ] public area exists: login, register, forgot/reset password, invitation where applicable, 403 and 404
[ ] list pages follow §14 (sort, date presets, search, URL state, rows open detail, thumbnails for media)
[ ] every list has a visible filter bar in its header: search + category filter + sort with at least Terbaru, Terlama, terbanyak/tersedikit on the main number and A–Z/Z–A, as a row under the title with the search stretching to the filters (no middle gap); sortable headers with aria-sort; "Hapus filter"; filtered-empty row
[ ] dashboards have preset range buttons plus the library DateRangePicker: one month only, bold filled start/end, a clearly visible band between, applies on the second click, comparison period shown
[ ] no clashing colours: one tint per surface, neutral washes for unread/selected rows, no accent text or buttons on status surfaces, monochrome logos on accent fills, checked in dark mode
[ ] numbers in the UI font with tabular figures, no monospace font; no uppercase tracked labels anywhere
[ ] secondary buttons have their own fill plus outline and stay distinct on cards, popovers and warning banners in dark mode
[ ] notifications grouped by time, each with its real subject (thumbnail or logo) plus a kind badge, an evidence line or action where useful, repeated events batched
[ ] references for the screen, its imagery and its icons were searched on the web first; every image is licensed (Unsplash, Pexels, the user's own) or self-made, with its source recorded
[ ] login and register are split pages (form left, real imagery right), single-column fields, no modal, no page of cards
[ ] one strong colour block at a time; unselected metric cards plain with colour only in icon and sparkline
[ ] purposeful, non-looping micro-interactions (bell ring, badge pop, chart draw, icon hover) within 150–700 ms, off under reduced motion
[ ] metric cards above a chart are tabs: one chart per metric, selected card accent-filled and slightly wider with extra detail
[ ] zero coloured dots as labels, status or unread markers; identity by logo/icon, state by icon + words, unread by wash + edge + weight
[ ] toasts use the library Toast variants (success, warning, danger, accent, default with icon), loading → result, actions, stacking, above dialogs
[ ] main area flush against the sidebar (no inset rounded frame); cards keep the bento shape (outer frame + inner panel + caption); library default radii kept, pill buttons included
[ ] no card header with an empty right side: filters and sort, the card's action, or its period sit there
[ ] no helper text under fields, no "wajib" tags when every field is required; constraints only as errors
[ ] sidebar: logo row aligned with top bar, primary action with shortcut, counts, ink active row with accent icon, sentence-case section heading, account at bottom, collapse toggle in the top bar
[ ] pagination lives in the list's footer: summary, custom 10/20/50/100/500/1000 listbox, `1 2 … 4 5` page numbers, icon-only ‹ › with aria-labels, no "Sebelumnya"/"Berikutnya"
[ ] every dashboard page has breadcrumb, header, sub header, the inline search (dropdown with titled, described sections, never a modal) and the notification bell; search starts driver.js tours
[ ] notification popover: title + "Tandai semua dibaca", Semua/Belum dibaca tabs with counts, tinted icon tiles, kind label + time, unread dots, footer "Menampilkan x dari y · Lihat semua"
[ ] zero native controls (select, details/summary menus, spinners, default file/date inputs, search clear button)
[ ] tables, modals and notifications carry colour with a job (metric dots, value bars, tinted tiles, tone washes) from tokens, in both themes
[ ] no rounded slop: no decorative rounded or glowing box behind a header or title
[ ] content uses the full width; no empty gutters on wide screens
[ ] collapsed sidebar: icons centred, nothing wider than the rail, tooltips on every item
[ ] on/off choices use Switch, not checkbox
[ ] zero overlapping elements, checked with the Playwright overlap check, including open popovers, tooltips and charts
[ ] light and dark both correct; contrast checked in both; no hard-coded hex
[ ] beginner test passed (§17): plain Indonesian, clear title + description, one primary action, helpful empty state
[ ] zero decorative status pills (dot or icon + tagline); zero dead space: pills, tabs and buttons hug their labels, no equal-width tabs with uneven labels
[ ] no pill-shaped notices, no label pills on cards or metrics, no status pills; problems are inline Alerts, results are toasts
[ ] no card stretched taller than its content; no blank band inside any card
[ ] password fields masked by default, revealed only by an eye icon button inside the input
[ ] every dashboard page has the collapsible sidebar (icon rail ↔ expanded, remembered, drawer on mobile)
[ ] complex detail pages are split into tabs with the active tab in the URL
[ ] every mutation ends in a toast or a SweetAlert-style modal; every delete uses DestructiveDialog
[ ] one concern per _folder; barrels; kebab-case; comment-free; no temporary files
[ ] matches the locked prototype, or the change is recorded
[ ] tests in __tests__/ folders, never beside the source
[ ] worst cases covered (§22.1): every server error, offline, slow, empty/one/many, hostile text, permissions, session expiry
[ ] 5-8 Playwright flows in apps/web/e2e/ against a real app and real API, no mocks, no arbitrary sleeps
[ ] axe scan with zero violations on the pages the flows end on, in both themes
[ ] Ladle either has a story per components/ui primitive in both themes, or is not installed and no `.storybook/` is left behind
[ ] accessibility pass with `fixing-accessibility` on every new page: keyboard order, focus trapped and restored in dialogs, labels, contrast in both themes
[ ] landing routes pass the Done list in landing.md
```
