---
name: noptzy-start
description: Entry point for any new or existing Noptzy project (buat project baru, bikin web, bikin landing, bikin dashboard, scaffold API, setup repo). Asks the six decisions (web type, template vs components, backend language, environments, tenancy, load tier), writes .claude/ project files, then loads only the skills that match. Run this before any other noptzy- skill.
---

# Noptzy Start

The single entry point. Every other `noptzy-*` skill is loaded from here, never guessed at.

Non-negotiable: **ask first, scaffold second.** Never start writing files before the decisions below are recorded.

## 0. Is there already a decision file?

Check `.claude/keputusan-proyek.md` first.

- **Exists** → read it, state the stack back in one line, and skip to §4. Ask only about what the current task needs and the file does not answer.
- **Missing** → go to §1.

## 1. Ask — first round (one AskUserQuestion call, four questions)

Skip any question the user already answered in their message.

1. **Jenis web** — `Landing saja` / `Landing + dashboard` / `Dashboard saja` / `Tanpa web (API saja)`
2. **Pendekatan UI** — `Komponen saja` / `Template jadi`. Skip when "Tanpa web".
3. **Backend** — `Go` / `TypeScript` / `Rust` / `Tanpa backend`. Default `Tanpa backend` when "Landing saja".
4. **Environment** — `Staging + production` / `Production saja`

## 2. Ask — second round (only when a backend was chosen)

1. **Tenancy** — `Multi-tenant (per organisasi)` / `Single-tenant` / `Belum yakin`. "Belum yakin" → scaffold single-tenant and say so; adding tenancy later is a defined migration.
2. **Tingkat beban** — `Standar (minimal 1.500 RPM)` / `Tinggi (minimal 500 RPS)`
3. **Pendaftaran** — `Terbuka (siapa saja bisa daftar)` / `Hanya undangan (admin yang mengundang)`. Ask this whenever the project has a dashboard.

### Every dashboard ships its public entry routes

A dashboard is not reachable without them, so **"Dashboard saja" still means a public area gets built.** This is not optional and is never deferred to "later".

Minimum, always:

| Route | Purpose |
|---|---|
| `/auth/login` | sign in |
| `/auth/register` | the way into the product |

With **multi-tenant**, register creates the organization **and** its first `owner` in one transaction; the new owner lands on an empty-state dashboard, not on a blank page. Invited people never go through register, they go through the invitation route below.

With **single-tenant**, register creates a plain `user`. If the product should not let strangers in, that is the invite-only answer, not a missing page.

Follows from the auth flows in `noptzy-backend-common`, so build them in the same pass:

| Route | Needed when |
|---|---|
| `/auth/forgot-password`, `/auth/reset-password` | always, as soon as there is a password |
| `/auth/verify-email` | email verification is on |
| `/auth/invitation` (accept an invitation) | multi-tenant, and always for invite-only |
| `/auth/logout` feedback, 403 and 404 pages | always |

When **Pendaftaran = hanya undangan**: `/auth/register` exists but is reachable only with a valid invitation token, and without one it shows a plain message with a link to login. It is never a dead end and never a blank screen. The server enforces this; hiding the link is not enforcement.

These routes are public, so they live under `_public.tsx` + `_public/` and are part of the prototype in §5 — a login and register screen are the first two screens the prototype shows, before any dashboard screen.

There is no 3.000 RPS tier. If the user asks for more than 500 RPS, say the tiers here top out at 500 RPS and ask whether to treat it as a custom target (then record the number verbatim in the decision file and size from measurement, not from this skill).

Load tiers in one line each:

| Tier | Sustained target | Shape |
|---|---|---|
| Standar | ≥ 1.500 RPM (25 RPS) | 2 vCPU / 4 GB, 2 small API replicas, no PgBouncer, no separate worker unless there are jobs |
| Tinggi | ≥ 500 RPS | 6 vCPU / 8 GB, 2 API replicas, separate worker, Postgres gets its own machine as the first scale-out step |

## 3. Write the project files

Create these before any code. Paths are relative to the repo root.

```
CLAUDE.md
.claude/
  keputusan-proyek.md
  skills/
  agents/
    peninjau-kode.md
  commands/
    fitur-baru.md
  settings.json
```

### 3.1 `.claude/keputusan-proyek.md`

The one source of truth for later sessions. Comment-free, kebab-case filename, written in Indonesian.

```markdown
# Keputusan proyek

- Jenis web: landing + dashboard
- Pendekatan UI: komponen saja
- Library UI: HeroUI v3 (dashboard); Aceternity UI lewat shadcn CLI (landing)
- Motion landing: motion + Lenis + react-useanimations
- Backend: Go
- Environment: staging + production
- Tenancy: multi-tenant
- Tingkat beban: standar (minimal 1.500 RPM)
- Pendaftaran: terbuka
- Halaman publik: login, register, lupa password, reset password, verifikasi email, terima undangan
- Observability: noptzy-observability-lite (Beszel, Uptime Kuma, GlitchTip, Umami)
- Prototipe HTML: design/prototype/ (dikunci 2026-11-20)
- Skill versi: <commit sha repo skill>

## Sumber
- <url dokumentasi library yang dipakai>
- <url best practice UI/UX yang dipakai>
```

### 3.2 `CLAUDE.md`

Short. It is read on every turn, so it carries only the rules that must never be missed, and points at the skills for the rest.

```markdown
# Aturan proyek

Baca `.claude/keputusan-proyek.md` sebelum mengubah apa pun.

## Kode
- Setiap file < 200 LOC, kecuali schema, seed, migrasi, generated, dan `design/prototype/`
- Satu file satu tanggung jawab
- Tanpa komentar sama sekali; kode harus self-documenting
- Nama file dan folder kebab-case
- Tanpa script sementara di mana pun; repo harus bersih
- Test di folder sendiri, satu file test per file sumber, wajib worst case
- Sebelum menulis kode: pakai yang sudah ada di repo, lalu stdlib, lalu dependensi yang sudah terpasang; dependensi baru paling akhir
- Jangan menambah fitur, abstraksi, atau opsi yang tidak diminta; bug dicari akarnya, bukan gejalanya
- Dua aturan di atas tidak menghapus aturan noptzy: struktur hexagonal, wrapper `components/ui/`, tanpa kontrol native, dan matriks worst case tetap wajib

## Web
- File UI hanya UI, tanpa logic; logic di file `.ts` terpisah
- Import lintas folder pakai alias `@web`
- Error server tidak pernah ditampilkan mentah
- Wajib dark dan light mode
- Anggap pengguna tidak paham apa-apa

## Jangan
- Jangan buat script pengecek aturan
- Jangan sentuh `.env`, `*.gen.*`, `schema.d.ts`, `route-tree.gen.ts`
```

### 3.3 `.claude/settings.json`

Deny-first on anything that can leak or destroy. Adjust to the chosen stack, keep it short.

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./deploy/env/*.env)",
      "Bash(rm -rf:*)",
      "Bash(git push --force:*)"
    ]
  }
}
```

### 3.4 `.claude/agents/peninjau-kode.md`

A read-only reviewer run before merge. It reports; it never edits, and it is not a checker script.

```markdown
---
name: peninjau-kode
description: Tinjau perubahan terhadap aturan proyek sebelum merge. Hanya membaca dan melaporkan.
tools: Read, Grep, Glob, Bash
---

Tinjau hanya file yang berubah. Laporkan temuan paling berat dulu, dengan path dan nomor baris.

Periksa:
1. File > 200 LOC yang bukan pengecualian
2. Komentar apa pun, termasuk TODO, kode dikomentari, dan penekan lint inline
3. Nama file atau folder bukan kebab-case
4. File UI yang berisi query, mutation, panggilan API, validasi, format, atau perhitungan data
5. Import lintas folder tanpa alias `@web`, atau `../../`
6. Teks error dari server yang sampai ke pengguna
7. Mode gelap atau terang yang belum ditangani
8. Test yang hanya happy path
9. File sementara, sisa, atau folder tanpa tujuan
10. Daftar data tanpa batas ukuran halaman, atau `COUNT(*)` per request
11. Endpoint mutasi tanpa cek izin di server
12. Panggilan keluar tanpa timeout

Jangan perbaiki apa pun. Jangan jalankan build atau test kecuali diminta.
```

### 3.5 `.claude/commands/fitur-baru.md`

```markdown
---
description: Jalankan urutan fitur baru sesuai skill backend dan web proyek ini
---

Baca `.claude/keputusan-proyek.md`, lalu ikuti bagian "Adding a feature" pada skill backend proyek ini dan §3.21 pada noptzy-web-core, berurutan. Kontrak API dulu, UI terakhir.

Fitur: $ARGUMENTS
```

### 3.6 Repo tooling that must actually run

Scaffolding a task is not the same as the task working. Each of these is a real failure seen in a working repo, so check the behaviour, not the presence of a config file.

**The formatter must write.** `biome format` and `gofmt` without a write flag only *report* — they never fix an indent. A task named `format` that does not change files is the most common dead task in a monorepo, and it fails silently because exit code 0 looks like success. So define three separate tasks and keep them distinct:

```yaml
tasks:
  format:
    command: 'biome format --write'
    options:
      runInCI: false
  fix:
    command: 'biome check --write'
    options:
      runInCI: false
  check:
    command: 'biome ci'
    options:
      runInCI: true
```

`format` fixes indentation and quoting, `fix` also applies safe lint fixes, and `check` is the read-only gate CI runs. The same split applies to Go (`golangci-lint fmt` to write, `golangci-lint run` to gate) and Rust (`cargo fmt` to write, `cargo fmt --check` to gate).

**The monorepo tool must be installed by the repo, not by the shell.** When `moon` comes only from a nix or devenv shell, anyone outside that shell gets `moon: command not found`, and CI quietly works around it by calling package scripts directly — at which point the moon tasks are never exercised and can rot. Add `@moonrepo/cli` to the root `devDependencies` so `pnpm moon run :check` works anywhere, and keep nix for the services.

**The pinned toolchain versions must match CI.** `.moon/toolchain.yml` pinning Node 22.11 and pnpm 9 while CI installs Node 22.x and pnpm 10 means two different toolchains build the same code, and a lockfile or engine difference shows up only in one of them. One version per tool, written in both places.

**CI runs the same tasks a developer runs.** If CI calls package scripts while developers call moon tasks, a green local run proves nothing about CI. Run `moon run :check`, `moon run :test`, `moon run :build`.

**Never `--if-present` for tests.** It exits 0 when a package has no test script, so a package with zero tests reports success forever. Every app declares a test task; a package that genuinely has nothing to test says so explicitly.

**Never `passWithNoTests`.** Vitest's `passWithNoTests: true` makes a run that collected nothing exit 0, so a broken `include` glob, a renamed folder or a deleted suite reports success forever. Leave it off; a package with genuinely nothing to test says so by having no test task, not by passing an empty run. Treat "collected 0 tests" as a failure everywhere, including Go's `no test files` on a package that should have them.

**Pin every dependency version.** A range of `"latest"` resolves at install time, so the lockfile becomes the only thing holding the version, and any lockfile refresh can move a major version of the router, the query client or the form library without a single line changing in the diff. Use a caret range on an explicit version (`"^1.4.2"`), never `"latest"`, and let the update bot propose the bumps.

**Remove tooling that is installed but unused.** A test library with no tests, a devtools package that is never wired, an adapter the library no longer needs — each costs install time, CI time, an upgrade path and a false sense that it is covered. If it is not wired up in this commit, it does not belong in `package.json`. The same goes for a project generator's add-ons: enabling all of them produces exactly this kind of dead weight, so turn on only what the project uses.

**One place for agent rules.** `CLAUDE.md` is it. Do not keep a second, tool-specific rules file (`.cursorrules`, `.windsurfrules`, `AGENTS.md`) with different content — two sources of truth means whichever tool is open decides which rules apply. A single-line pointer from the tool-specific file to `CLAUDE.md` is fine.

**One documented way to set up a development machine.** A nix or devenv shell, a devcontainer and a platform-specific setup script are three paths that all rot separately. Pick the one the team actually uses, make it the documented path, and delete or clearly mark the rest as unsupported.

**Verify once, at the end of scaffolding,** by running them and reporting what each returned:

| Task | Proven by |
|---|---|
| formatter | a deliberately misindented file is rewritten |
| lint / check | fails on a known violation, passes once it is fixed |
| test | **collects and runs a non-zero number of tests** on both halves — a run that collects nothing is a failure, not a pass |
| build | succeeds for api and web |
| e2e | the Playwright suite in `apps/web/e2e/` runs against the built app and a real API, and at least the login flow passes |

A task nobody has executed is not done. If something cannot be run in the current environment (no network for installs, no Docker), say so plainly and name what is unverified rather than implying it works.

## 4. Load the matching skills

Load only what the decisions call for. Loading all eleven wastes the session.

| Decision | Skills to load |
|---|---|
| Any web | `noptzy-web-ui-picker` → `noptzy-web-prototype` → `noptzy-web-core`, in that order |
| Web with a landing | also `noptzy-web-core/landing.md` before the first landing route |
| Backend Go | `noptzy-backend-common` then `noptzy-backend-go` |
| Backend TypeScript | `noptzy-backend-common` then `noptzy-backend-ts` |
| Backend Rust | `noptzy-backend-common` then `noptzy-backend-rust` |
| Any deployed project | `noptzy-env-deploy`, `noptzy-observability-lite` |
| Any backend | `noptzy-load-chaos` |

`noptzy-backend-common` always comes before a language skill: the language skill assumes its contract and only adds what is language-specific.

### Optional skills from outside Noptzy

Never loaded by default. Open one only when its trigger happens, and pin it like §6 before a project depends on it.

| Skill | Open it when |
|---|---|
| `security-audit` (Cloudflare) | a backend feature is finished: a diff review of that change. Before launch, when the project has auth or tenancy: a full audit, only on the user's yes after `advise.cjs` shows its cost |
| `fixing-metadata` | a landing route is built, or any page will be shared or indexed |
| `fixing-accessibility` | a landing or a dashboard page is built, before its self-check |
| `fixing-motion-performance` | a landing with `motion`, Lenis or Lottie is built |
| `shadcn` | the landing installs components through the shadcn CLI |
| `landing-page-copywriter` | landing copy is written during the prototype |
| `seo-audit` | the user asks about ranking, indexing or traffic |
| `vercel-composition-patterns` | a component API grows boolean props and needs restructuring |
| `web-design-guidelines` | the user asks for a UI review |
| `create-design-md` | the prototype is locked and the user wants a DESIGN.md |
| `improve-ui` | an existing project (§7) needs a UI audit |
| `sidebar-polish`, with `collapsible-sidebar` | a dashboard sidebar is built or fixed; the sidebar rules of `noptzy-web-core` win on any conflict: no dots, no pills |
| `ponytail` | ad hoc and at level `lite`, never during the scaffold; the code rules of §3.2 and the noptzy skills win over its simplifications |

Not loaded in a Noptzy project: `design-engineer-router` and `brainstorming`. Both trigger on every task and compete with this skill as the entry point.

## 5. Order of work

1. Decisions and `.claude/` files (this skill).
2. UI library chosen and verified (`noptzy-web-ui-picker`).
3. **HTML prototype, reviewed and locked** (`noptzy-web-prototype`). Nothing in `apps/web` is written before the user accepts the prototype.
4. Backend contract: migration → queries → domain → use-case → handler → OpenAPI document.
5. Frontend from the generated contract, following the locked prototype (`noptzy-web-core`).
6. Environments, deploy, observability.
7. Load and chaos tests against the chosen tier.
8. Security review before launch (`security-audit`, §4): the full audit for a project with auth or tenancy, run on the finished code and the deployed configuration notes. Findings are fixed or recorded in `.claude/keputusan-proyek.md` before go-live.

Backend and prototype can run in parallel; the frontend cannot start before both the contract and the locked prototype exist. A diff review of each backend feature can run as soon as the feature is done, long before step 8.

## 6. Keeping the skills up to date

The skills live in the user's own repository. Rules:

- Pin to a commit SHA in `.claude/keputusan-proyek.md`, never "latest".
- Updating means: fetch the new SHA, show the user the diff of the skills in use, and only then bump the pin. Skill text is instructions to an agent, so an unreviewed change silently changes how every project is built.
- Never give write access to that repository to anyone who should not be able to change how projects get built.
- Copy only the chosen skills into `.claude/skills/`; leave the rest out of the project.

## 7. Existing projects

When the repo already has code, this skill still runs, but §5 becomes a review instead of a scaffold:

1. Record the decisions from what the code actually does, not from what it should do.
2. Load the matching skills.
3. Report the gaps against them, worst first, and ask what to fix. Do not mass-rewrite a working repo in one turn.
4. Never copy an existing shortcut forward into new code because the repo already does it that way.
