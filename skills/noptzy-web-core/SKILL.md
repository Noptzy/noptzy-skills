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
      layout/        app-shell.tsx page-header.tsx command-palette/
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
- One icon library. Images `loading="lazy"` + explicit width and height + `object-fit`. Animation through named `motion` variant objects, never inline `animate={{…}}`, and `useReducedMotion` respected.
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

- **Sort**: Terbaru / Terlama always, plus per-list options such as Nama A–Z / Z–A, each mapping to an allowed `sort` + `order` pair from the backend.
- **Date range** on audit, activity, transactions, files and any time-series list: presets **1 hari, 1 minggu, 1 bulan, 1 tahun, Semua**, plus a custom from–to picker. Audit defaults to 1 minggu.
- **Search** box, debounced 300 ms, minimum 2 characters.
- **Filters** for the list's enums.
- **Pagination bar**: `Baris [10 | 50 | 100]`, `Sebelumnya`, page numbers with ellipsis (`1 2 … 681`), `Berikutnya`. Show the last page as `500+` when `isTotalExact` is false; disable pages beyond the offset cap.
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

**Forms.** Label above every field, helper text with an example ("Contoh: 0812 3456 7890"), required marked "wajib", optional marked "opsional". Prevent mistakes instead of reporting them: date pickers instead of typed dates, masks for phone and rupiah, selects instead of free text, save disabled until something changed. Long forms split into steps with progress ("Langkah 2 dari 3").

**Incomplete profile or required setup.** An **inline notification** inside the page — not a toast, not a modal: "Profilmu belum lengkap: Nomor HP dan Foto belum diisi." + "Lengkapi sekarang" opening the form scrolled to the first missing field. On the profile page each missing field gets an inline hint plus "4 dari 6 data terisi". Dismissible for the session, returns until complete. The API supplies `missingProfileFields`, so the rule lives in one place.

**Delete — destructive confirmation.** Always a dialog. Red destructive styling; the title names the item ("Hapus anggota Budi Santoso?"); the body says what will be lost and whether it can be undone. Focus starts on **Batal**. The destructive button repeats the action ("Ya, hapus Budi"). High-impact deletes require typing the item's name. Bulk delete states the count. After success: toast with **Urungkan** for 10 seconds when the item is soft-deleted.

**Edit — confirmation before saving.** Saving changes to an existing record switches the same modal to a review step listing only what changed, before → after: "Hak akses: Anggota → Admin". Buttons "Periksa lagi" (focused) and "Ya, simpan". Nothing changed → save disabled, no dialog, no request. On failure the form keeps everything typed. Leaving with unsaved changes asks "Perubahan belum disimpan. Tetap keluar?".

**Feedback.** Every action gives it: spinner and "Menyimpan…" while pending, then a toast. Toasts top-right on desktop, bottom on mobile, auto-dismiss after 5 s (errors stay), never more than 3 stacked, `aria-live`.

**Layout.** Icons come with a text label (icon-only for universal symbols, still with tooltip and `aria-label`). Tap targets ≥ 44 × 44 px; works from 360 px up. Same things in the same place on every page. A "?" help icon next to anything a beginner would not understand.

## 18. Dark and light mode

- Both modes are required for every screen, component, chart and empty state. A feature is not done if it only looks right in one.
- Default follows the system; a toggle offers **Terang / Gelap / Ikuti sistem**. Saved to the user's profile and mirrored in `localStorage` (wrapped in `try/catch`).
- Colours only through design tokens (CSS variables). No hard-coded hex in components. Every token has a light and a dark value.
- No flash of the wrong theme: `public/theme-init.js` loaded in `<head>` sets the class before first paint (an external file, because the CSP forbids inline scripts).
- Contrast ≥ 4.5:1 in **both** modes. Status colours stay distinguishable in both and are never the only signal — add icon and text.

## 19. Tours and feature search

**Tours (driver.js), added once a feature is stable.** 3–7 steps, auto-start on first visit to that feature, skippable and restartable from a "Lihat tutorial" button. Steps target `data-tour="members-add-button"` attributes, never CSS classes. One file per tour in `libs/driver/tours/`, registered in `tour-registry.ts`. Completion stored per user on the server. Popovers follow the theme tokens and never cover the element they explain. A Playwright check opens each tour and asserts every `data-tour` target exists.

**Command palette.** `Ctrl+K` / `⌘K` plus a visible search box "Cari fitur atau bantuan…" in the header. Searches pages, actions and tutorials. The index is static, built from the route and tour registries, with Indonesian synonyms ("hapus user", "keluarkan anggota", "lupa password"), fuzzy and typo-tolerant. Every entry declares `permissions: [PERMISSIONS.x.y]` and renders inside `<Guard>`, so the palette never calls `hasPermission` itself and never shows what the user cannot open. Shows recents and suggestions before typing; "Tidak ditemukan" offers "Lihat semua tutorial". UI in `components/layout/command-palette/`, logic beside it as `.ts`, `Ctrl+K` via `react-hotkeys-hook`.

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

## 23. Component workshop (Ladle) — optional, and all or nothing

**Ladle** is the choice here when the project wants one: it is React-only, which this stack is, Vite-native and near-zero-config, with TypeScript, accessibility and theme support built in, and it uses **CSF — the same story format as Storybook**, so the decision is reversible and the story files are portable either way.

What it is for: rendering one wrapper component at a time, outside the app, in the states that are awkward to reach by clicking — empty, loading, error, zero rows, one row, a thousand rows, a 200-character name, wrapped Indonesian labels, disabled — and in both themes. It overlaps two things that already exist, so it gets exactly one job and no more: `design/prototype/` settles the look before the build, and §22 is what *verifies* behaviour. **Ladle shows; tests check.** If only one of the two gets built, build the tests.

The rule is all or nothing:

- **If it is installed, every primitive in `components/ui/` has a story**, covering its states, in light and dark.
- **If those stories do not exist, it is not installed.** A workshop with zero stories starts up, shows an empty sidebar, and still costs dependencies, CI time and upgrades. Installed-and-empty is the worst of both, and it is the state a project generator's add-ons leave behind.
- Stories are UI files and follow §2 and §13: `.tsx`, kebab-case, no logic, sample data only.
- Feature components get no stories by default — they are covered by §22 and by the locked prototype.
- Stories can be imported into Vitest, so one state is defined once and used by both the workshop and the component test. Prefer that over describing the same state twice.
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
[ ] list pages follow §14 (sort, date presets, search, 10/50/100, page numbers, URL state)
[ ] light and dark both correct; contrast checked in both; no hard-coded hex
[ ] beginner test passed (§17): plain Indonesian, clear title + description, one primary action, helpful empty state
[ ] one concern per _folder; barrels; kebab-case; comment-free; no temporary files
[ ] matches the locked prototype, or the change is recorded
[ ] tests in __tests__/ folders, never beside the source
[ ] worst cases covered (§22.1): every server error, offline, slow, empty/one/many, hostile text, permissions, session expiry
[ ] 5-8 Playwright flows against a real app and real API, no mocks, no arbitrary sleeps
[ ] Ladle either has a story per components/ui primitive in both themes, or is not installed
```
