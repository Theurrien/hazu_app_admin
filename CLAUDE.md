# CLAUDE.md - Hazu Admin Desktop App

This is the development guide for Claude and other AI assistants working on the Hazu Admin desktop application.

## Person Data — Hard Rule

**Never put real person data from the schools into tracked files.** No e-mail addresses, no
names, no Hazu profile/account IDs of students, teachers, mentors, advisors or guardians —
not in source, not in tests, not in docs, not in commit messages, not in fixtures, not "just
for a moment while debugging".

This app manages data about real people, many of them minors. Anything committed is
effectively permanent: git history survives file deletion, and a repository's visibility can
change. In December 2025 an app export (`hazu_admin.html`) was committed and sat in public
history for seven months, exposing 156 addresses. Its removal required rewriting every commit.

**Instead:**

| Need | Do this |
|---|---|
| A test fixture / example | Invent one at `@example.invalid` (RFC 2606 — can never resolve) |
| A generated report with real data | Write it to `output/` — gitignored, never committed |
| To debug against a real profile | Use the local SQLite DB or a scratch file outside the repo |
| To document a real case | Describe it structurally ("a student whose tag holds a UID"), no identifiers |

**Enforcement** — two automated guards, both backed by
[scripts/check-no-person-data.py](scripts/check-no-person-data.py):

- **git pre-commit hook** ([.githooks/pre-commit](.githooks/pre-commit)) blocks any commit whose
  staged content carries a disallowed address or a `hz-config-userid-<identity>` tag. Enable it
  once per clone: `git config core.hooksPath .githooks`
- **Claude Code PreToolUse hook** ([.claude/settings.json](.claude/settings.json)) blocks the
  `Write`/`Edit` before the data ever reaches disk.

The e-mail check is an **allowlist**: any domain not listed in the script is rejected, so a
school domain nobody anticipated is still caught the first time it appears. `output/` is exempt —
that is what it is for. Audit the whole repo any time with:

```bash
python3 scripts/check-no-person-data.py --all
```

If a guard fires, fix the data — do not weaken the guard.

## Project Overview

Cross-platform Electron + React desktop app for managing the Hazu educational platform. Syncs data locally to SQLite for offline management of persons, rooms, and assignments.

## Quick Commands

```bash
# Install dependencies
npm install

# Development (runs Vite + Electron concurrently)
npm run dev

# Build for production
npm run build

# Start built app
npm start

# Package for distribution
npm run dist
```

## Project Structure

```
hazu-admin/
├── src/
│   ├── main/                    # Electron Main Process (Node.js)
│   │   ├── index.ts            # App entry, window creation
│   │   ├── preload.ts          # IPC bridge (contextBridge)
│   │   ├── database/
│   │   │   ├── index.ts        # SQLite initialization
│   │   │   └── schema.sql      # Database schema
│   │   ├── ipc/
│   │   │   └── index.ts        # All IPC handlers
│   │   └── services/
│   │       ├── hazu-api/       # Hazu API client
│   │       │   ├── api.ts      # HTTP functions
│   │       │   ├── config.ts   # Environment config
│   │       │   ├── create-full.ts # Checked /create with type, privacy, rolesSettings (level-change copy)
│   │       │   ├── helpers.ts  # Utilities
│   │       │   └── interfaces.ts
│   │       ├── sync.service.ts # Hazu → SQLite sync
│   │       ├── formation/              # Missions formation overview — pure cores + tests
│   │       │   ├── parse.ts            #   row normalisation, timeline, catalogue, copies, Suivi
│   │       │   ├── read.ts             #   read orchestration (IO injected), runFormationSync
│   │       │   ├── model.ts            #   one apprentice → StudentModel
│   │       │   ├── aggregate.ts        #   school overview + formation drill-down
│   │       │   └── rows.ts             #   StudentRaw ↔ table rows, keepFailedParts
│   │       ├── formation-sync.service.ts # IO layer: background run, one-transaction write, queries
│   │       ├── correspondence.service.ts # Contrôle — saved links table, sync state (IO layer)
│   │       ├── room-archive.ts         # Room Archive — pure core (archive/restore order, record tags)
│   │       ├── room-archive.service.ts # Room Archive — IO layer, local reconcile
│   │       ├── person-archive.ts       # Person Archive — pure core (archive/restore order, record tags)
│   │       ├── person-archive.service.ts # Person Archive — IO layer, plan, live list, local reconcile
│   │       │
│   │       │   # Group-truth stages. Each splits into a PURE CORE with all IO
│   │       │   # injected (vitest-runnable, no native module) + a thin *.service.ts
│   │       │   # IO layer. Tests live beside the core as *.test.ts.
│   │       ├── level-change.ts         # Outils — level change CFC ↔ AFP, pure core (+ tests)
│   │       ├── level-change.service.ts # Outils — level change, IO layer, local reconcile
│   │       ├── level-change-copy.ts    #   copy of a template-only section + ACL alignment (R12), pure
│   │       ├── level-change-extra.ts   #   descendant count, verified delete, widget text, pure
│   │       ├── level-change-wire.ts    #   API rows → CopyNode / AclRow, student id, pure
│   │       ├── group-membership.ts     # S1 — resolve group members to profiles
│   │       ├── discrepancy.ts          # S2 — groups vs. tags report; owns parseClassTag
│   │       │                           #      and collectUnmatchedClassIds (S7)
│   │       ├── discrepancy.service.ts
│   │       ├── tag-healing.ts          # S3 — add a missing breadcrumb tag
│   │       ├── tag-healing.service.ts
│   │       ├── role-write.ts           # S4 — retry + verify-against-group-truth;
│   │       │                           #      owns isRetryableError / backoffMs
│   │       ├── role-write.service.ts
│   │       ├── orphan-removal.ts       # S6 — revoke an orphan account's access
│   │       ├── orphan-removal.service.ts
│   │       ├── tag-prune.ts            # S7 — delete dead breadcrumb tags (404-only)
│   │       ├── tag-prune.service.ts
│   │       ├── room-tree.ts            # S8 — category → room walk (flat)
│   │       ├── room-completion.ts      # class id + role groups for a new room
│   │       └── room-completion.service.ts
│   │
│   ├── renderer/               # React Frontend (Vite)
│   │   ├── App.tsx            # Main app with routing
│   │   ├── main.tsx           # React entry point
│   │   ├── pages/
│   │   │   ├── Dashboard.tsx
│   │   │   ├── RoomsPage.tsx
│   │   │   ├── PersonsPage.tsx
│   │   │   ├── MatrixPage.tsx
│   │   │   ├── FormationPage.tsx      # Missions tab: school overview → formation drill-down
│   │   │   ├── ArchivePage.tsx        # Archive tab: « Salles | Personnes », archive / restore (complete mode)
│   │   │   ├── ToolsPage.tsx          # Outils tab: helper tools as sections (complete mode); level change CFC ↔ AFP
│   │   │   ├── BulkImportPage.tsx
│   │   │   ├── DiscrepanciesPage.tsx  # Groups-vs-tags report + heal/revoke/prune
│   │   │   └── SettingsPage.tsx
│   │   ├── components/
│   │   │   ├── layout/
│   │   │   │   ├── Sidebar.tsx
│   │   │   │   ├── Header.tsx
│   │   │   │   └── ModeLock.tsx     # Header padlock + unlock prompt
│   │   │   ├── formation/           # Missions tab components
│   │   │   │   ├── SyncHeader.tsx         # « Mettre à jour », progress, en échec list
│   │   │   │   ├── FormationCard.tsx      # one formation on the overview
│   │   │   │   ├── FormationDetailView.tsx # drill-down: semesters, mandates, companies, reports, list
│   │   │   │   ├── ApprenticePanel.tsx    # one apprentice's slots, reports, flags
│   │   │   │   ├── MandateTable.tsx
│   │   │   │   ├── StackedBar.tsx         # bar colours/labels used everywhere in the tab
│   │   │   │   └── sync-logic.ts, detail-logic.ts  # pure display decisions (+ tests)
│   │   │   ├── archive/             # Archive tab: confirm modals (room + PersonArchiveConfirmModal), archive-logic.ts (+ tests)
│   │   │   ├── tools/               # Outils tab: LevelChangeSection.tsx, LevelChangeActions.tsx (copy /
│   │   │   │                        #   delete / widget boxes), DeleteSectionsConfirmModal.tsx,
│   │   │   │                        #   level-change-logic.ts (+ tests)
│   │   │   ├── bulk-import/         # Bulk Import workflow components (uploader, mapping, matching, preview, verify)
│   │   │   │                        #   Verify: VerifyAssignmentsTab, PersonCheckResults (À vérifier,
│   │   │   │                        #   unmatched rows, leaver list), verify-logic.ts (+ tests)
│   │   │   │                        #   controle/: Contrôle workflow — ControleTab, RoomCorrespondencePanel,
│   │   │   │                        #   StudentCorrespondencePanel, SavedCorrespondencesDrawer,
│   │   │   │                        #   ControleResults, FixConfirmModal, controle-logic.ts (+ tests)
│   │   │   ├── MatrixGrid.tsx       # Virtualized person × room assignment grid
│   │   │   ├── MatrixFilters.tsx
│   │   │   ├── CreatePersonModal.tsx
│   │   │   ├── CreateRoomModal.tsx
│   │   │   ├── DeleteConfirmationModal.tsx
│   │   │   ├── RenameRoomModal.tsx
│   │   │   ├── HealConfirmationModal.tsx          # S3 — add missing tags
│   │   │   ├── RevokeAccessConfirmationModal.tsx  # S6 — destructive
│   │   │   ├── PruneTagsConfirmationModal.tsx     # S7 — destructive
│   │   │   └── TaskQueuePanel.tsx   # Task Queue UI (sequential writes)
│   │   ├── hooks/
│   │   │   └── useMatrixData.ts     # Loads + filters/sorts matrix data
│   │   ├── contexts/
│   │   │   ├── AppModeContext.tsx   # CIE-mode flag, persisted to settings
│   │   │   └── TaskQueueContext.tsx # Sequential write queue for bulk operations
│   │   └── styles/
│   │       └── global.css      # Tailwind imports
│   │
│   └── shared/                 # Shared between main & renderer
│       ├── app-mode.ts        # S9 — pure mode decisions (pages/workflows/roles)
│       ├── level-change-types.ts # Outils level change: plan, outcome, candidates, student
│       ├── level-change-decisions.ts # Outils level change: operator decisions, defaults, widget detection
│       ├── archive-types.ts   # Room + person archive outcomes, plans, ArchivableRoom, ArchivedPerson
│       ├── correspondence.ts  # Contrôle: saved links, room / student resolution (pure, + tests)
│       ├── cross-check.ts     # Contrôle: student × room pairs, statuses, fix list (pure, + tests)
│       ├── person-match.ts    # Verify: spreadsheet row ↔ Hazu person matcher, leaver list (pure, + tests)
│       ├── formation-types.ts # Missions formation overview types (Row, StudentRaw, SchoolOverview…)
│       ├── types.ts           # TypeScript interfaces
│       └── ipc-channels.ts    # IPC channel constants
│
├── dist/                       # Build output
├── package.json
├── tsconfig.json              # Renderer TypeScript config
├── tsconfig.main.json         # Main process TypeScript config
├── vite.config.ts             # Vite bundler config
├── tailwind.config.js
└── postcss.config.js
```

## Architecture

### Main Process (Electron)
- Runs in Node.js environment
- Handles SQLite database operations
- Makes HTTP requests to Hazu API
- Communicates with renderer via IPC

### Renderer Process (React)
- Runs in Chromium browser context
- No direct Node.js/filesystem access
- Uses `window.electronAPI` for all backend operations
- Styled with Tailwind CSS

### IPC Communication
All communication between renderer and main uses typed IPC channels:

```typescript
// Renderer calls:
const rooms = await window.electronAPI.getRooms();
const result = await window.electronAPI.runSync();

// Main handles via ipcMain.handle()
```

## Database Schema

### Core Tables
- `rooms` - Classes, companies, cantons, CIE locations
- `persons` - Students, teachers, mentors, advisors, guardians (includes `icon` and `color` columns for profession/level identification)
- `person_room_assignments` - Many-to-many relationships
- `change_log` - Track local modifications for n8n sync
- `settings` - App configuration (API key, environment, etc.)
- `tag_mappings` - Hazu tag → semantic type mappings
- `file_correspondence` - Contrôle's saved links, local only: `(category, file_key)` primary key,
  `category` ∈ `student` / `class` / `enterprise` / `state`, `file_label` (the value as last written,
  for display), `hazu_id` (NULL = ignored on purpose), `decided_at`

### Missions formation tables
Raw-ish facts from the last formation sync; every figure is computed from them at query time, so a
rule change needs no re-sync. See [Missions (formation overview)](#missions-formation-overview).
- `formation_student` - One row per apprentice the sync tried to read: read status / error, `stale`,
  identity tag and resolved `self_uid`, `plan_start_ms`, `failed_parts`, `skipped_subtrees`, and the
  found bits `timeline_found` / `mpe_found` / `mpc_found` / `suivi_company_found` / `suivi_cie_found`
- `formation_copy`, `formation_assessment`, `formation_report`, `formation_plan_retired` - Per
  apprentice: MPE/MPC copies, timeline facts (one per item × linked copy), company and CIE reports,
  retired plan slots
- `formation_catalogue`, `formation_reference` - The MPE/MPC catalogue slots and the
  professions/levels/catalogue-icon maps of the last run
- `formation_sync_status` - Single row (`id = 1`, seeded): status, processed / total / failed, last
  sync, last error

The old `mission_tracking` / `mission_sync_status` tables are dropped by a migration.

### Room Types (identified by tags)
| Tag | Type |
|-----|------|
| `hz-config-room-state` | Canton/State |
| `hz-config-room-class` | School class |
| `hz-config-room-entreprise` | Training company |
| `hz-config-room-cie` | CIE location |

### Person Types (identified by tag prefixes)
| Tag Prefix | Type |
|------------|------|
| `hz-share-student-*` | Student |
| `hz-share-companymentor-*` | Company mentor |
| `hz-share-schoolteacher-*` | School teacher |
| `hz-share-courseteacher-*` | Course teacher |
| `hz-share-stateadvisor-*` | State advisor |
| `hz-share-guardian-*` | Parent/Guardian |

## Key Files to Know

### When modifying IPC communication:
1. `src/shared/ipc-channels.ts` - Add channel constant
2. `src/main/ipc/index.ts` - Add handler
3. `src/main/preload.ts` - Expose to renderer + update types

### When adding new pages:
1. Create `src/renderer/pages/NewPage.tsx`
2. Add route in `src/renderer/App.tsx`
3. Add nav item in `src/renderer/components/layout/Sidebar.tsx`

### When modifying database:
1. Update `src/main/database/schema.sql`
2. Update `src/shared/types.ts` interfaces
3. Add IPC handlers in `src/main/ipc/index.ts`

## Hazu API

The app integrates with the Hazu platform API. Key functions in `src/main/services/hazu-api/api.ts`:

```typescript
sendApiRequestRead(id)           // Read single entity
sendApiRequestList(parentId)     // List children
sendApiRequestCreate(options)    // Create entity
sendApiRequestUpdate(id, options)// Update entity
sendApiRequestGetAclInfo(id)     // Get access control list
sendApiRequestAddGroup(id, group)// Add group access
```

### API Configuration
Stored in SQLite settings table:
- `api_key` - Hazu API key
- `environment` - "swiss" | "io" | "dev"
- `root_hazu_id` - Root Hazu ID to sync from
- `admin_id` - `hz-config-admin` Hazu ID (set by sync; used as `adminId` for `add-users`). **Not** the
  `templateId` of `update-user-roles` — that is `root_hazu_id` (see Step 2 below)
- `template_id` - Profile-templates container ID (set by sync)

### Person Creation

Handled by the `WEBHOOK_CREATE_PERSON` IPC handler in `src/main/ipc/index.ts` (the
channel name is legacy — it calls the Hazu API directly, not a webhook). Requires a
prior sync so `admin_id` and `template_id` exist in settings.

The modal ([CreatePersonModal.tsx](src/renderer/components/CreatePersonModal.tsx)) first
populates itself via two fetch handlers:
- `PROFILE_CATEGORIES_FETCH` — children of `root_hazu_id` tagged `hz-config-profile-*`; each
  category's `id` is also the **`targetId`** (container) for that role.
- `PROFILE_TEMPLATES_FETCH` — children of `template_id` with the exact tag
  `hz-config-profile-{role}`; the chosen template's `id` is the **`sourceId`**.

**Step 1 — create** via `POST /api-v2-admin/add-users` (**plural, batch**):
```jsonc
// request
{ "users": [ { "sourceId", "adminId", "targetId", "firstName", "lastName", "userEmail" } ] }
// response — the id is results[i].profileId. There is NO nested snapshot and NO `key` field.
{ "totalUsers": 1, "successful": 1, "failed": 0,
  "results": [ { "index": 0, "profileId": "…", "firstName": "…", "lastName": "…",
                 "userEmail": "…", "success": true } ],
  "errors": [] }
```
Read the new id from `results[0].profileId`. The response carries no tags/icon/color, so the
local `persons` row is minimal — the next Dashboard sync (`INSERT OR REPLACE` by `id`) enriches it.

**Step 2 — assign rooms** via the S4 reliable role-write path (`reliableUpdateUserRole`, see
[Reliable Role Writes (S4)](#reliable-role-writes-s4)), once per selected room. It still posts to
`POST /api-v2-admin/update-user-roles` with the same payload, now wrapped in retry + verify + local
reconcile:
```jsonc
{ "templateId": rootHazuId, "profileId": <new id>,
  "userTypesInfo": [ { "classId": roomId, "oldUserType": "_", "newUserType": role } ] }
```
`templateId` is the **school template** — the root hazu (`root_hazu_id`), the same value the
create-group / remove-group webhook calls send. It is **not** `admin_id`: until 2026-09-24 the app
sent the `hz-config-admin` id here, and Hazu support confirmed that is the wrong value. The body is
built by `buildUpdateUserRolesPayload` in [role-write.ts](src/main/services/role-write.ts).
Each per-room call is wrapped in its own try/catch, so room-assignment failures stay logged-but-non-fatal (the person is already created).

> Note: `sendApiRequestCreateUser` in `api.ts` targets the older singular `add-user` endpoint
> and is **not** used by this flow — editing it will not affect person creation.

## Common Tasks

### Adding a new database query
```typescript
// 1. In src/main/ipc/index.ts
ipcMain.handle('myChannel', async (_event, param) => {
  return query('SELECT * FROM table WHERE col = ?', [param]);
});

// 2. In src/shared/ipc-channels.ts
MY_CHANNEL: 'myChannel',

// 3. In src/main/preload.ts
myMethod: (param: string) => ipcRenderer.invoke(IPC_CHANNELS.MY_CHANNEL, param),
// Also add to Window interface
```

### Adding a new React component
```tsx
// Use Tailwind for styling
function MyComponent({ title }: { title: string }) {
  return (
    <div className="bg-white rounded-lg shadow p-6">
      <h2 className="text-lg font-semibold">{title}</h2>
    </div>
  );
}
```

## Build Notes

### Native Modules
`better-sqlite3` requires native compilation for Electron. After `npm install`:
```bash
npx @electron/rebuild
```

### TypeScript Configs
- `tsconfig.json` - Renderer (React/Vite)
- `tsconfig.main.json` - Main process (Node.js/CommonJS)

### Tailwind CSS v4
Uses new import syntax:
```css
@import "tailwindcss";
```
With `@tailwindcss/postcss` plugin (not direct tailwindcss).

## Missions (formation overview)

The Missions tab ([FormationPage.tsx](src/renderer/pages/FormationPage.tsx)) is a **read-only,
school-wide overview** of every apprentice's practical mandates — **MPE** (company) and **MPC**
(CIE) — and semester reports. It writes nothing to Hazu. Complete mode only (not one of the CIE-mode
pages): the tab appears only after unlocking the header padlock. Spec: [docs/specs/2026-11-24-missions-redesign-design.md](docs/specs/2026-11-24-missions-redesign-design.md);
data inventory beside it.

### How it is used
1. **Mettre à jour** ([SyncHeader.tsx](src/renderer/components/formation/SyncHeader.tsx)) starts a
   background run and polls its progress; the header then shows the last sync and « n en échec »
   (never-read apprentices plus « données anciennes » ones, listed).
2. **Overview** — one card per formation (titles from the Professions config: CUI, RES, DHI), with
   its levels, apprentice counts, MPE import rate and evaluation rate. A formation with no MPE
   catalogue (RES today) says « pas de catalogue MPE »; a rate with a zero base shows « — ».
3. **Drill-down** ([FormationDetailView.tsx](src/renderer/components/formation/FormationDetailView.tsx))
   — by semester, each catalogue mandate (MPE and MPC), each company, the reports, and the
   apprentice list, filterable; **click an apprentice** → [ApprenticePanel.tsx](src/renderer/components/formation/ApprenticePanel.tsx)
   with every slot, the start date (« estimé » when guessed), reports per semester and the flags.

Bars use one order and palette everywhere ([StackedBar.tsx](src/renderer/components/formation/StackedBar.tsx)):
« évalué par un tiers » `#1baf7a`, « auto-évalué seulement » `#eda100`, « importé, en cours »
`#2a78d6`, « pas encore importé » `#d3d1c7`. The renderer displays the aggregate's own counts and
rates; it never recomputes a rate from a bar.

### Files
- [formation/parse.ts](src/main/services/formation/parse.ts) — row normalisation (`normalizeRow`,
  any API envelope), timeline facts, catalogue slots, study-place children, company/CIE reports,
  plan records, and the study-place / Suivi lookups.
- [formation/read.ts](src/main/services/formation/read.ts) — read orchestration, all IO injected
  (`list`, `acl`, `sleep`): `readReference`, `readStudent`, `runFormationSync`.
- [formation/model.ts](src/main/services/formation/model.ts) — one apprentice → `StudentModel`:
  level, start date, semesters, per-slot status, « en avance » copies, retired slots, report line.
- [formation/aggregate.ts](src/main/services/formation/aggregate.ts) — `aggregateOverview`,
  `aggregateFormation`, the flags, and what a failed part removes from which rate.
- [formation/rows.ts](src/main/services/formation/rows.ts) — `StudentRaw` ↔ table rows,
  `keepFailedParts`, and `planStudentWrite` (the per-apprentice write decision).
- [formation-sync.service.ts](src/main/services/formation-sync.service.ts) — **the only IO layer**:
  starts the run, writes it, answers the queries. Tests for every pure core live beside it as
  `*.test.ts`; renderer display decisions in `components/formation/*-logic.ts`.
- IPC: `FORMATION_SYNC_START`, `FORMATION_SYNC_STATUS`, `FORMATION_OVERVIEW`, `FORMATION_DETAIL`,
  `FORMATION_STUDENT`. Types in [shared/formation-types.ts](src/shared/formation-types.ts), including
  `StudentModel` / `FormationStudent` (the renderer and preload import them from there, never from
  `main/services`).

### Read flow (`runFormationSync`)
1. **Reference, once per run** — the catalogue under `MPE_CATALOGUE_ROOT` (`eIWK3uyTqf910NF6Cg0a`):
   profession folders by `hz-config-template-mpe-{code}`, MPE and MPC masters in one descent,
   archive folders skipped; the Professions/Levels config from the Entreprise category, else
   `hz-config-admin`. **A reference failure rejects the run** — no rate is computable without it.
2. **Each apprentice** (`persons.person_type = 'student'`), 8 at a time: profile children →
   skills timeline (bare `hz-config-skills-timeline-{id}` pointer via `pickIdTag`, else the
   `hz-config-skills` child) → Mandats Entreprise → Mandats CIE → Entreprise - Suivi (company
   reports + plan) → CIE - Suivi (`rap_cie` copies) → the profile ACL, only when the identity tag
   holds an e-mail.
   - Retry 3 attempts with `backoffMs`; transient = 5xx, 408, 429, network/timeout (60 s per read:
     the `timeout: 60_000` of the checked list/ACL calls in
     [hazu-api/api.ts](src/main/services/hazu-api/api.ts)). An empty listing is re-read once; a
     **profile** listing still empty after that re-read fails the read (`ok: false`, « profil vide
     après relecture ») — an empty list is never proof of absence, so the previous rows are kept.
   - **Not found ≠ found-empty.** Each container records whether it was located —
     `timelineFound`, `mpe.found`, `mpc.found`, `suiviCompanyFound`, `suiviCieFound` — and the
     aggregate's `knownOf` reads that bit beside the failed part. A Suivi not found is unknown
     (as the widget's `loadSuiviHazu` → null marks it unavailable), never « all reports missing ».
   - Mandate descent, 4 levels: a tagged hazu is a copy, an untagged hazu is descended, the planning
     overview is skipped by title, a child tagged `hz-config-room-*` (a CIE course filed in a study
     place) is never descended, and a nested folder answering **401/403/404** is skipped and counted
     in `skipped_subtrees` — the apprentice's other copies still count. Any other failure fails the
     part.
   - **A part never fails the apprentice.** It lands in `failedParts` (`timeline`, `mpe`, `mpc`,
     `suivi-company`, `suivi-cie`, `acl`); only a failed profile listing makes the read `ok: false`.
3. **Measured** (`output/formation-sync-timing.txt`, 2026-11-24, 264 apprentices): **~151 s**,
   ~5,500 reads at ~0.49 s each, 0 failed.

### Write: one transaction
The run's results stay in memory; `writeRun` writes them in **one** SQLite transaction when the run
resolves. A run that rejects writes nothing (status `error`, previous data intact). Per apprentice:
- **read failed, previous rows exist** → the rows are kept and marked `stale` with the error
  (« données anciennes »); never read OK → only the `formation_student` row records the failure;
- **read OK but some parts failed** → `keepFailedParts`: each failed part keeps its previous rows
  instead of being replaced by nothing (a transient timeline failure must not erase stored facts).
  Those rows are kept for the next run, **not displayed**: the part is still flagged and shows
  « inconnu », and it enters no rate;
- otherwise → its rows are replaced.

The decision per apprentice is `planStudentWrite` (pure, in rows.ts); `writeRun` only applies it.
A status left at `syncing` by a crash is reset at startup. Every query rebuilds each stored
apprentice's model with today's date, so semesters advance without a re-sync.

### Rules ported from 5-Enterprise
Each port names its source function (`enterprise_dashboard.html`) in a comment. The agreement
target is **5-Enterprise, including for MPC**: the CIE rule is 5-Enterprise's CIE tab (the same
timeline link join as MPE, a non-self author = assessed), **not** the CIE dashboard's code
aggregation — so courses assessed « en bloc » show as not evaluated in the MPC section.
- **Status of a slot** — best of its copies: *tiers* (a linked timeline item by someone else),
  *auto* (linked items, all by the apprentice), *en cours* (copy, no linked item), *manquant*.
  There is **no `moi`**: the admin is never the assessor.
- **Expected to date** — catalogue slots of the profession × level with semester ≤ the current
  semester, minus slots the mentor retired (`hz-plan-skip`); later copies are « en avance ».
- **Start** — the newest `hz-plan-settings` start, else `guessStartDate` (earliest S1 report, MPE
  copy or profile creation → 1 August of that school year). Before the start the current
  semester is 0 and nothing is expected. AFP 4 semesters, CFC 6.
- **Reports** — per semester: published / draft / *missing* once the semester ended / *future*
  before (the widget says « à faire » for both); the last semester is optional. Report counts
  (rates, `reportsDue`, by semester) take **ended semesters only**: a report published early in a
  running semester counts once it ends. Untagged reports
  are counted, never placed. CIE reports: `rap_cie`, sent = `hz-config-report-sent`.
- **Identity rule** — « self » means the timeline author equals the apprentice's account id.
  `hz-config-userid-{value}` holds a UID on some profiles and an e-mail on others: a UID is used as
  is, an e-mail is resolved through the profile's own ACL (`description` → `authorId`).
  **Unresolved → identity unknown**: the apprentice is left out of evaluation rates and flagged,
  never treated as « not self », which would turn self-assessments into « évalué par un tiers ».
- **Unknown is not zero** — a failed or not-found part takes the apprentice out of that part's rates
  and adds a flag (« … illisible » / « … introuvable »; a timeline not found keeps its statuses, as
  in the widget, but leaves evaluation rates); an apprentice of another level than AFP/CFC is « autre niveau »; one whose
  formation does not resolve is « à classer ». Nobody silently disappears from the counts.

**Cross-checked 2026-11-24** (`output/formation-crosscheck.md`): the widget's own functions,
extracted verbatim, on the same live listings as the app for four apprentices (CUI CFC, CUI AFP,
DHI CFC, one with a plan) — catalogue, every slot status, start date and report per semester
agree, apart from the documented differences above. Three port differences found by reading the
code were fixed (timeline items only; study-place title « contains »; Suivi only a `fa-info` hazu).

### Development runs use a scratch userData copy
**Never start the app against the real user DB** (`~/Library/Application Support/hazu-admin`).
On 2026-11-24 one `npm start` during this work ran the formation migration there and dropped the
old mission tables (derived cache, re-fetchable — but not ours to drop). Copy the userData folder
to the scratchpad and start Electron with `--user-data-dir` pointing at the copy; live reads are
fine, read-only, with that copy's key. The same holds for the Archive tab, which also writes to Hazu.

### Prerequisites
- Run the main sync first (Dashboard > Sync): the apprentice list, icons/colours, companies and
  classes all come from `persons`, `rooms` and `person_room_assignments`.

## Room Archive

The Archive tab ([ArchivePage.tsx](src/renderer/pages/ArchivePage.tsx)) takes a finished room
(class, CIE course, company, canton) out of the places that list it — its category folder in Hazu,
the app's sync, Matrix, Missions, Discrepancies, and the widgets that find a person's rooms from
the `hz-config-class-{id}-{role}` tags — **without destroying anything**, so it can be restored
exactly. It is **complete mode only** (the tab appears after unlocking the padlock; registered in
[app-mode.ts](src/shared/app-mode.ts), like Missions). Spec:
[docs/specs/2026-11-24-room-archive-design.md](docs/specs/2026-11-24-room-archive-design.md); the
live probes behind it: [docs/archive-move-probe-findings.md](docs/archive-move-probe-findings.md).

### Layout in Hazu
```
admin Hazu (hz-config-admin)
├── sharing container                  ← live role groups only
└── Archive                            tag hz-config-archive, privacy private
    └── {room title}                   one folder per room, privacy unlisted
        │   tags: hz-config-archive-room, -class-{classId}, -from-{originalParentId},
        │         -type-{class|cie|enterprise|state}, -at-{ms}
        ├── {the room}                 same id, children, tags, ACL
        └── Groupes de partage         tag hz-config-archive-groups, privacy private
            └── the room's role groups same ids, ACLs (= membership) unchanged
```
The record lives in the folder's tags, so the archive is self-describing: no local table, and
another machine running the app sees the same archive. The Archive Hazu is created on the first
archive. A move (`PUT /moveElement`) keeps ids, children and tags and changes **no ACL**.

### Access is never changed
Decided 2026-11-24: archiving removes nobody's access. The Archive is `private` and the room folder
`unlisted`, so the room leaves every list (check 0.1: it stays reachable only from a member's own
favourites, and nobody can climb to other archived rooms) — but a member who has the room's id or a
favourite can still open it. This is not a locked archive. The per-person/group access-removal
recipe in the probe findings was dropped (it needs propagate calls on every child) and is kept only
as reference. The room's own privacy is left as it was.

### Archive order — and why moves come before tag removal
Every step reads the live state first and skips what is already done, so a stopped run is finished
by starting it again. Order: read room and groups live → Archive Hazu → room folder (record tags
written **before anything moves**) → « Groupes de partage » → **move the role groups** → **move the
room** → **remove `hz-config-class-{classId}-{role}`** from every holder (checked removal, verified
by re-reading the profile). Moves precede the tags on purpose: a run that stops after the moves
leaves an archived room whose tags still show in some widgets, finished by re-running; the reverse
would leave a live room missing from widgets. The room must still sit under the category it was
synced under (else « la salle a été déplacée depuis la dernière synchronisation »).

A room is **blocked** (listed, no Archive action) when it has no `class_id` (« identifiant de
classe manquant » — groups, tags and the folder are all found by it; a sync or room completion
fills it) or when it is a category folder (« dossier de catégorie »).

### Restore order
The folder is read live from the Archive tab and must itself sit in the Archive Hazu with a
complete record (the **containment check**: tags alone prove nothing). The **origin-category
check**: the recorded origin parent must still exist and be a known category — otherwise the
restore stops, never guessing a category. Then: room back to its origin → groups back to the
sharing container → add the class tag (S3 add-only) for every current member of each group,
resolved to profiles as the sync does (members with no local profile are counted, not guessed) →
remove the then-empty « Groupes de partage » and the room folder, only after a live listing shows
them empty. **When a restore is partial the folders are kept**: their tags are the only record of
class id and origin, so a re-run can finish. Orphan tags (a profile holding the tag without being
a group member) are **not restored** — groups are the truth, the tag only mirrors them.

### Success rule
**The live read decides, not the status code** (as S4/S6/S7). An archive is done when a live read
shows the room and every role group inside the folder and no holder profile still carries the tag;
a restore, when the room is back under its origin, the groups are back in the sharing container and
every resolved member has the tag. Anything short of that is `success:false`, naming what is left
(`remaining`); a failure status that the live state contradicts is not a failure. Transient errors
(5xx / network / timeout) retry with `backoffMs`. This holds for moves too: after a transient move
failure the node is read **before** any resend (a move that landed is never repeated), and after a
final or non-retryable failure (4xx, `isSuccess:false`) it is read once more — a move whose status
failed but whose live read shows it under the target counts as done.

**A room's class tag has two forms**: `hz-config-class-{id}` and, on some live rooms,
`hz-config-class-{id}-` (see room-tree.ts). Restore and the Archive list find the room with
`isRoomOfClass`, which accepts exactly those two whole tags — never a role tag such as
`hz-config-class-{id}-student`, nor another id that merely starts the same. The categories an
archive or restore accepts as origin are the live children of root carrying an
`hz-config-room-*` tag (the same tags the sync uses to recognise a category), so the admin Hazu and
profile containers are never taken for one.

### Local reconcile
After the run, in its own try/catch (a local failure cannot flip an API success): the confirmed
archive strips every `hz-config-class-{classId}-{role}` tag from `persons.tags` of **every person not
listed in `remaining`** — not only the tags this run removed, because a re-run whose profiles were
already clean removes nothing in Hazu while the local copy may still be stale. The `rooms` row, its `person_room_assignments` and
`membership_issues` are deleted and `distribution_groups.room_id` set to NULL **only on full
success** — a partial archive keeps the room row so a retry can find it. Restore patches the added
tags into `persons.tags`; the room returns to the app on the next sync. Matrix and Missions update
without a re-sync after an archive.

### Files
- [room-archive.ts](src/main/services/room-archive.ts) — **pure core**, all IO injected (`read`,
  `list`, `create`, `move`, `addTags`, `removeTags`, `remove`, `sleep`): record tags, `groupsOfClass`,
  `holderTagsToRemove`, `isRoomOfClass`, `runArchive`, `runRestore`. Tests in `room-archive.test.ts`.
- [room-archive.service.ts](src/main/services/room-archive.service.ts) — **thin IO layer**: the real
  calls, settings (`user_id`, `admin_id`, `sharing_container_id`), `archiveRoom`, `restoreRoom`,
  plans and live archive listing, the reconcile above.
- [hazu-api/api.ts](src/main/services/hazu-api/api.ts) — `sendApiRequestMoveChecked`,
  `sendApiRequestReadChecked`, `sendApiRequestCreateChecked`, `sendApiRequestRemoveChecked`
  (the originals swallow errors).
- [shared/archive-types.ts](src/shared/archive-types.ts) — outcomes, plans, `ArchivableRoom`.
- IPC `ARCHIVE_LIST_ROOMS`, `ARCHIVE_LIST_ARCHIVED`, `ARCHIVE_PLAN`, `ARCHIVE_EXECUTE`,
  `ARCHIVE_RESTORE_PLAN`, `ARCHIVE_RESTORE_EXECUTE`; each action is one Task Queue task
  (`archiveRoom` / `restoreRoom`, in [TaskQueueContext.tsx](src/renderer/contexts/TaskQueueContext.tsx)).
- [ArchivePage.tsx](src/renderer/pages/ArchivePage.tsx) and `components/archive/` — live rooms and
  archived lists with type filters, the two confirmation modals (counts; a warning for company or
  canton rooms with members).

### Known consequences
- A stored **path** link to an archived room breaks while it is archived; links by id keep working.
- Archiving a **company** whose apprentices are still in training removes its tag from their
  profiles, so 5-Enterprise no longer finds their enterprise (the modal warns; the app does not
  block it).
- The role groups leave the sharing container, so the sync no longer sees them; an archived room
  receives no role writes.
- Persons whose only rooms are archived stay as they are.
- Like Missions, **develop and test against a scratch userData copy**, never the real DB (see
  [Development runs use a scratch userData copy](#development-runs-use-a-scratch-userdata-copy)):
  archive and restore write to the live Hazu.

## Person Archive

The Archive tab's second section, **Personnes** ([ArchivePage.tsx](src/renderer/pages/ArchivePage.tsx),
« Salles | Personnes »), takes a person who has left (any of the six types) out of every room and
moves the profile into the Archive Hazu — **without deleting anything**, so the profile can be put
back. The same action is offered for students in Bulk Import → Verify, from the leaver list (see
[Bulk Import](#bulk-import)). It is **complete mode only**. Spec:
[docs/specs/2026-11-25-person-archive-design.md](docs/specs/2026-11-25-person-archive-design.md);
the live probes behind it: [docs/person-archive-probe-findings.md](docs/person-archive-probe-findings.md).

### Layout in Hazu
```
admin Hazu (hz-config-admin)
└── Archive                            existing (room archive), hz-config-archive, private
    └── Personnes                      tag hz-config-archive-persons, privacy private, created on first use
        └── {person's name}            one folder per person, privacy unlisted
            │   tags: hz-config-archive-person, -profile-{profileId}, -from-{originalParentId}, -at-{ms}
            └── {the profile}          same id, children, tags, ACL, privacy — untouched
```
The record lives in the folder's tags, as for rooms: no local table, and another machine running
the app sees the same archive. The profile itself is not modified.

### What the live probe measured
A move keeps the id, the 13 children, tags, privacy and all ACL entries; only `parentId` and `link`
change, and moving back restores the link exactly. `update-user-roles` to `_` removed the group
membership, the room-item entry **and** the class tag, all gone on the first read 3 s later — so the
archive needs no separate removal of the room-item grant (S4's verified write covers it). A role
add took ~21 s and a removal ~23 s on the test profile (roughly 22 s per room), which is why a batch
is slow. **Not measured by the probe:** what the account itself sees (can it open its profile, can
it climb to « Personnes ») — that is part of the maintainer's acceptance run.

### Archive order — and why rooms come before the move
Every step reads live state first and skips what is done, so a stopped run is finished by starting
it again. Order: read the profile live (it must sit under a live person category — a child of root
tagged `hz-config-profile-*` — or already be inside its own folder in « Personnes », which counts as
done) → **remove every room** → remove leftover class tags → Archive Hazu → « Personnes » → the
person's folder (record tags written **before anything moves**; a folder found by its record is
reused only when its recorded origin is the profile's current parent, else « dossier d'archive
existant avec une autre origine », nothing moved) → **move the profile**.

Rooms first, move last, on purpose: a run that stops after the move would leave an archived profile
still sitting in live role groups. The reverse — rooms removed, profile not moved — is a harmless
half-state a re-run finishes.

- **Which rooms.** The person's rows in `person_room_assignments` (group truth of the last sync)
  **plus** every live local room **and role** named by a `hz-config-class-{id}-{role}` tag on the
  profile as just read (a membership the last sync missed usually still shows as a tag). The list
  is keyed by room **and** role: a second role in an assigned room, named only by a tag, gets its
  own removal — keyed by room alone, its tag would be deleted as a leftover with the membership
  still live. Reading ~835 group ACLs live per person is too slow, so the list comes from the last
  sync and the confirmation modal shows its date and **warns when the sync is older than 24 h**.
- **An incomplete sync blocks.** The sync empties `person_room_assignments` first and refills it
  last, so during a sync, or after one that failed or was quit, the list is partial. `clearOldData`
  sets `last_sync_at` to `'0'` before anything is wiped; only a successful end writes the real time.
  `archivePerson` refuses (« synchronisation incomplète — synchronisez d'abord », nothing written)
  while a sync runs or when `last_sync_at` is not a positive number, and the plan's `syncIncomplete`
  makes the modal block with the confirm button disabled. A sync that finished but could not read
  some role-group ACLs is incomplete too: the membership step writes the count to the
  `sync_skipped_groups` setting (reset to `'0'` with `last_sync_at`; only failed reads count, groups
  without a room are never read), and the refusal reads « dernière synchronisation incomplète
  (n groupe(s) illisible(s)) — synchronisez d'abord ». A `last_sync_at` more than 5 min in the future
  is invalid. The decision is `syncState` in the pure core. The 24 h staleness only **warns**; it
  never refuses.
- **No sync during an archive.** `archivePerson`, `archiveRoom` and `restoreRoom` hold the counter
  in [archive-lock.ts](src/main/services/archive-lock.ts) (taken synchronously, before the sync
  check); `runFullSync` refuses to start while it is held (« archivage en cours — réessayez
  ensuite »). The sync state is checked again right before the local reconcile, which is skipped
  (one log line) when a sync is running or incomplete; the API outcome stands.
- **Each room** goes through `reliableUpdateUserRole(personId, roomId, role, '_', { reconcileOnlyWhenVerified: true })`
  (S4: retry, verify against group truth). All rooms are attempted; if **any** is not confirmed the
  run stops there — nothing is created or moved, `success:false`, `remaining` names the rooms.
- **Leftover tags.** Class tags of **live** local rooms still on the profile are removed through
  `sendApiRequestRemoveTagsChecked` and verified by re-reading the profile. Tags of archived or
  unknown rooms are left alone.

### A room removal counts only when S4 verified it
`removalConfirmed` (pure core, tested) treats `success && verified` as the removal; a 2xx that group truth could not confirm
(blank identity, role group not synced, every ACL read failing) is **not** a confirmed removal, and
the profile does not move. Removing someone from a room and then archiving them on an unverified 2xx
would be the exact false success this app avoids.

For the same reason an unverified removal must **leave the local assignment row in place**: the
room list comes from `person_room_assignments`, so deleting the row on an unverified 2xx would drop
that room from the next attempt's list. `reliableUpdateUserRole` therefore takes an optional
`{ reconcileOnlyWhenVerified: true }`: the local reconcile then runs only when `verified`, not after
a bare 2xx. Existing callers (Matrix, Bulk Import Assignment, person creation) do not pass it and
are unchanged.

### Restore order
The folder is read live and must sit in « Personnes » (found under the Archive root) with a complete
record (the **containment check**: tags alone prove nothing). The profile must be the folder's child
or already back at its origin. The **origin check**: the recorded origin must still exist and be a
live person category — otherwise the restore stops, never guessing a category. Then: profile back to
its origin (verified move) → the folder is removed, only after a live listing shows it empty. If the
move is not confirmed the folder is kept — its tags are the only record of the origin.

**Rooms are not restored** (decided by the maintainer, 2026-11-25): the person returns to the app
on the next sync with no rooms and is re-assigned by hand in Matrix. The modal says so.

### Success rule
**The live read decides, not the status code** (as S4/S6/S7 and the room archive). An archive is
done when every room removal was confirmed by S4 and a live read shows the profile inside its
folder under « Personnes »; a restore, when the profile is back under its origin and the folder is
gone. Anything short of that is `success:false`, naming what is left (`remaining`). Transient
errors retry with `backoffMs`; the moves are the room archive's verified move (read before any
resend, read again after a final failure — a move whose status failed but whose live read shows it
under the target counts as done).

### Local reconcile
After the run, in its own try/catch (a local failure cannot flip an API success), **on full success
only**: one transaction deletes the person's `person_room_assignments`, `formation_*` rows
(`formation_student`, `_copy`, `_assessment`, `_report`, `_plan_retired`), their `membership_issues`
rows (by `uid` or `email` matching the stored identity) and the `persons` row, so Matrix,
Discrepancies and Missions update without a sync. The formation cleanup runs for any person type; it
only has rows for students. Restore changes nothing locally.

### Files
- [person-archive.ts](src/main/services/person-archive.ts) — **pure core**, all IO injected
  (`PersonArchiveDeps` = the room archive's `ArchiveDeps` plus `removeRole`): record tags,
  `archivedPersonEntry`, `syncState`, `removalConfirmed`, `runPersonArchive`, `runPersonRestore`. It reuses `withRetry`, `readUntil`,
  `moveVerified`, `createOnce` from [room-archive.ts](src/main/services/room-archive.ts) (exported
  for this, not copied). Tests in `person-archive.test.ts`.
- [person-archive.service.ts](src/main/services/person-archive.service.ts) — **thin IO layer**:
  `planPersonArchive` (local only: rooms from the last sync, `last_sync_at`, stale and incomplete flags),
  `listArchivedPersons` (live), `archivePerson`, `restorePerson`, the reconcile above. Logs carry
  profile ids only, never a name or an address.
- [shared/archive-types.ts](src/shared/archive-types.ts) — `PersonArchiveOutcome`,
  `PersonRestoreOutcome`, `ArchivedPerson`, `PersonArchivePlan`.
- IPC `ARCHIVE_PERSON_PLAN`, `ARCHIVE_PERSON_LIST_ARCHIVED`, `ARCHIVE_PERSON_EXECUTE`,
  `ARCHIVE_PERSON_RESTORE_EXECUTE`; each action is one Task Queue task (`archivePerson` /
  `restorePerson`, in [TaskQueueContext.tsx](src/renderer/contexts/TaskQueueContext.tsx)), both in
  `ALL_TASK_TYPES` of [app-mode.ts](src/shared/app-mode.ts) and not in the CIE list.
- [ArchivePage.tsx](src/renderer/pages/ArchivePage.tsx) (Personnes section: live search — empty
  search with no type chosen lists nobody — and the archived list read live) and
  [PersonArchiveConfirmModal.tsx](src/renderer/components/archive/PersonArchiveConfirmModal.tsx)
  (name, role, the rooms that will be left, the « rooms are not restored » sentence, the stale-sync
  warning, the blocking incomplete-sync message, a long-run warning above 20 removals; one modal for
  one person or a batch).

### Known consequences
- The **Hazu account is not disabled or deleted**: the person can still sign in and open their own
  profile; they just see no room. Archiving removes room access, it does not close an account.
- Memberships in the groups of **archived rooms** are left alone (those groups sit in the Archive
  and are not synced).
- What a mentor, teacher or advisor **wrote** (assessments, reports) stays where it is and keeps
  counting in Missions.
- The room list comes from the **last sync plus the profile's class tags**; a membership neither
  shows is missed. Sync first; an incomplete sync blocks, and the modal warns when the sync is older
  than 24 h.
- **Restoring an archived room** brings its role groups back live, members included — also members
  whose profiles have since been archived. The next sync shows them as `unknown` rows on
  Discrepancies (a group member with no local profile).
- A stored **path** link to an archived profile breaks while it is archived; links by id keep working.
- Slow by nature: roughly 22 s per room removal measured on the test profile, and one task after
  another (no parallel role writes — the slow server job is exactly what S4 avoids re-triggering).
  A stopped batch is finished by running it again.
- Like Missions and the room archive, **develop and test against a scratch userData copy**, never the
  real DB: archive and restore write to the live Hazu.

## Outils — level change

The Outils tab ([ToolsPage.tsx](src/renderer/pages/ToolsPage.tsx)) collects small helper tools, one
section each; the first is **Changement de niveau**: an apprentice who switches between **CFC and
AFP** (same formation) gets the other level's profile sections, and the profile colour — the level
marker the app reads — changes with them. **Complete mode only** (registered in
[app-mode.ts](src/shared/app-mode.ts) as page `tools`, task `levelChange`; not in the CIE lists).
Spec: [docs/specs/2026-11-26-level-change-design.md](docs/specs/2026-11-26-level-change-design.md).
Further helpers from the Maintenance project are meant to be added here as sections, when needed.

### Templates
The student templates are the children of the `template_id` setting tagged
`hz-config-profile-student`. Formation = icon, level = colour (CFC `#1A237E`, AFP `#9AD9EA`), the
same maps Missions reads. Each formation × level has several templates; the **target** is the
`v3` one (title holds `v3` as a word, `/\bv3\b/i`), preselected in a dropdown listing every match.
If none or several match, nothing is preselected. The **source** is the current level's `v3` of the
same formation, chosen by the same rule; the source level's other versions are read too, for the
removal set. A failed or empty listing of the profile or of any template **aborts before any
write** — an empty list is never proof of absence.

### Only the level delta is applied
Never « make the profile equal the template »: the profile may carry its own tags and edited
descriptions. Sections are matched as direct children on title + icon + colour (case-insensitive,
HTML stripped). Per matched section:
- **Tags.** A tag's *family* is the tag minus its trailing 20-character id. A template tag whose id
  differs between the levels is **swapped** (source removed, target added) when the profile
  carries the source's tag; when it carries no tag of that family at all (e.g. a run whose removal
  landed but whose addition did not), the target tag is added. Unpaired source tags are removed only when they sit on the **source v3**
  and not on the target; a target tag whose family has no source counterpart is added only when the
  profile holds no tag of that family. **A tag that is not on the template is never touched** — this
  keeps the per-student `hz-config-carnet-{id}` intact (the target's carnet id is never added beside
  it).
- **Description.** Replaced only when source and target differ **and** the profile's equals a
  current-level template version (HTML whitespace normalised). Otherwise it was edited for this
  student: reported « modifiée à la main — non changée » and left alone.
- Sections found on one side only are listed in the preview and left alone unless the operator
  ticks a copy or a delete (see [Operator decisions](#operator-decisions-copy-delete-widget-uncertain-items));
  a section in profile and target with no counterpart in the source v3 (`noSourceCounterpart`,
  « Sections sans équivalent dans le modèle actuel — non changées »). Title, description, tags and
  icon of the profile itself stay as they are. A section only « modifiée à la main » writes nothing,
  and does not enable « Appliquer » (`hasApplicableChange`).

### Guards
Only a **local `persons` student row** is accepted; a node sitting in the templates folder (parent =
`template_id`) is refused (`TEMPLATE_REFUSAL`, `isTemplateNode`). The tag cannot decide this: every
student profile is a copy of a template and carries `hz-config-profile-student` too. The **live** profile colour decides the current level (a difference from the
local colour is shown in the preview); neither CFC nor AFP refuses, nothing written. A live colour
already at the target level is a finishing run.

### Order and success rule
Section writes (tags — **add before remove**, so a swap stopped half-way leaves both tags and the
next plan only removes — then description; transient 5xx / network / timeout retried with `backoffMs`,
4xx fails fast) → **verify by re-listing** the profile's children (3 reads, 750 ms apart) →
**colour last** → verify. **The live read decides, not the status code**: a write whose status
failed but whose change shows counts as done, a 2xx that does not show does not. If the sections
are not confirmed the colour is **not written** and `remaining` says so; otherwise `remaining`
names what is left (including an unconfirmed colour). A stopped run leaves the old level showing;
**re-running finishes it** — every step reads live first and skips what is done. A failed task
re-enables « Appliquer » (the task's `onError`) with « Échec — voir la file des tâches, puis refaire
l'aperçu. ».

### Lock and local reconcile
`executeLevelChange` holds [archive-lock.ts](src/main/services/archive-lock.ts)
(`withArchiveLock`) and is refused while a sync runs (« synchronisation en cours — réessayez
ensuite »); a sync cannot start during it. On **full success only**, in its own try/catch (skipped
while a sync runs), `persons.color` is updated so Missions, Matrix and Persons show the new level
without a sync. Nothing else changes locally.

### Operator decisions (copy, delete, widget, uncertain items)
The level delta above is applied on its own. What the app cannot know is left to the operator, in
the preview, and **only uncertain items have a box**:
- **Tags** — a template tag whose family is absent on the profile (the add is a guess): box, ticked.
  A target-only tag with no id stays certain, no box.
- **Descriptions** — « modifiée à la main »: box, **unticked**, « remplacer quand même ».
- **Copier** — a template-only section (profile has no counterpart): ticked by default.
- **Supprimer** — a profile-only section: **unticked**; **ticking the box** opens a confirmation
  (« irréversible ») with the count of what goes with it, read in the preview with the strict listing:
  « au moins N » when the count is partial, « contenu inconnu » when the section's own listing failed
  or was **still empty after one re-read** (an empty listing is never shown as an exact « 0 »).
  Cancelling leaves the box unticked; « Appliquer » does not ask again.
- **Widget** — ticked when needed. Detected by `student_app.html` in the profile description
  (`isWidgetPresent`); an empty description takes the template's, otherwise it is appended.

**Decisions are positive lists** keyed by section key (+ tag / id), in
[level-change-decisions.ts](src/shared/level-change-decisions.ts) (`defaultDecisions`). The run
**re-plans live** and applies only what is both listed and still in the plan. An item the preview
never showed, or one left unticked, reads « non coché ou non vu à l'aperçu — ignoré » (positive lists
cannot tell the two apart); a decision whose object no longer exists, « décision sans objet —
ignorée », named by the section's display title when the live plan still knows its key. These
lines and the notes reach the operator: after the task settles, success or not, the Outils section
shows the result (« Reste à faire », « Ignoré », « Notes ») until the next pick or preview, and the
Task Queue line carries the counts. A **failed** run of the student still on screen is reported right
under « Aperçu / Appliquer » (« Changement non terminé — {élève} »), where the operator is looking; a
group-role line names the role to set (« mettre editor (actuellement reader) ») and carries the hint that
a retry cannot fix it. When copies are proposed, the preview checks whether the student's account is on
the profile's access list (`plan.studentFound`); if not it warns « Élève introuvable dans l'accès du
profil — … », and the run's access lines name that reason (nothing is changed on a copy without the
student, R12). The reason is precise (`StudentUnknown`): e-mail absent from the access list (« ajoutez
l'élève au profil »), on several accounts, access list unreadable (« refaites l'aperçu »), or no identity
tag — only the first advises adding the student. Both reports have « Ouvrir le profil dans
Hazu » (environment-aware link, `utils/hazu-url.ts`, shared with the Task Queue). While the task is queued every box is locked (the task holds a
snapshot of the decisions).
A delete happens only if the node, re-read at execute, is **still a direct child of the profile, its
key (title | icon | colour) still the one the operator ticked, and still profile-only** (else
« section modifiée depuis l'aperçu » or the matching refusal). Only the key is compared: content
added inside the section after the preview is deleted with it and is not recounted. Success needs
the node gone from the profile's listing **and** a 404 on its read (`removeConfirmed`). **Refusals** before any write:
decisions missing or malformed; copies ticked while no role groups are synced (« groupes de rôle
inconnus — synchronisez d'abord »).

**Run order**: section writes → verify → (only if confirmed) copies with ACL alignment, deletes and
widget, each independent of the others → **colour last, only when everything is confirmed**.

**Copy** (`copySection`): tags, `rolesSettings`, privacy and type are kept; layout, interaction and
module are not (as the Maintenance copy). No blind resend after a timeout: the profile is re-listed
(up to 3×) and a node that landed is adopted. A partial copy, or a privacy/type mismatch, is
**removed** (« copie incomplète — supprimée, à refaire »); a duplicate is swept (« doublon de la copie
supprimé », a note, not a failure).

**Access on a copied node** (`planAclFix` / `accessState` in level-change-copy.ts, ruling R12). An
item's ACL lists **one row per group member** — `authorId` = the member's account, `groupId` = the
granting group ([archive-move-probe-findings.md](docs/archive-move-probe-findings.md) « Groups »,
[hazu-access-model-findings.md](docs/hazu-access-model-findings.md)). So a role group (`groupId` in
`distribution_groups`) is handled **as a whole, by its `groupId`**, on each copied node separately:
- no `hz-share-{role}-{aclRole}` tag for its role → **detached** from that node:
  `DELETE /api-v2-hazus/{nodeId}/groups {groupIdentifier}` (`sendApiRequestDetachGroupChecked`,
  60 s timeout, rethrows), **one call per distinct group, never a `DELETE /acl` per member** (that
  could take a member's other access on the node with it). The detach acts on that node only — its
  children are copied nodes of their own and get their own decision;
- a share tag whose `aclRole` differs from the group's rows → **nothing written** (no known endpoint
  sets a group's role on an item); reported « rôle du groupe {role} à ajuster à la main sur
  « {node} » », colour withheld — a hand fix in Hazu;
- a share tag that matches → untouched.

The student is only ever **granted or raised directly** (`PUT /acl`, `setRole`), never lowered or
removed: the `hz-invite-self-{role}` tag raises the student to that role, and when every row of the
student on the node comes from a group about to be detached, the student is first granted
`max(reader, invite role)` directly — **before** the detach, and no group is detached until a later ACL read shows that grant (a 2xx alone is not enough: a lagging grant plus a detach would leave the student without access). Student unresolved (`studentId` null) →
**no detach at all** on that node, access unconfirmed. The **read-back** compares with the ACL read
before the first write: no row of a detached group remains, the student holds at least the required
role, and **every other row** (not the student's, not a detached group's — owner groups, persons,
matching role groups) is unchanged (`authorId`+`groupId`+`role`); any difference → unconfirmed. A
role-group row without a principal is never taken as settled. Rows are classified by `groupId`,
**not `isGroup`** (the S6 trap again). The student's id is the `hz-config-userid` UID, or an e-mail
resolved through the profile ACL (`description` → `authorId`), also without the `isGroup` filter.

**Empty role groups.** A group with no members leaves no entry in an item's ACL (rows are per member),
so no ACL read — old `/acl` or `GET /api-v2-permissions/acl` — shows it, yet it stays attached and a
member joining later gets access (measured 2026-11-26: school/course teacher groups of a test company
had no members). Hazu has no GET for an item's attached groups. So, on every copied node, before the
access check, the run takes the role groups of the student's rooms (last sync's assignments plus the
rooms named by the profile's class tags, `studentRoomGroups`) that have **no** entry on the node: no
share tag for the role → detached (« groupe … sans membres détaché — non vérifiable »); named by a share
tag → not touched, its role cannot be read (« rôle non vérifiable, à contrôler dans Hazu (editor
attendu) »). « Empty » is proven, never assumed from one read of a fresh copy whose inherited rows may
lag: the group is absent from 3 reads 750 ms apart **and** its own ACL (its members) does not hold the
student; without the student's account nothing is detached (as R12). A done detach is a **note**
(nothing can be read back); a failed detach or an unreadable ACL is a **problem** (colour withheld). Setting an empty group's role
needs the call behind Hazu's « Hazu référencé » role dropdown, not known yet.

**Known limitation:** a copy kept with unconfirmed access is named in `remaining`
(« … à corriger à la main (une nouvelle exécution ne le refait pas) »). A re-run does not re-check
it, and will then write the colour.

**Unverified until the live run:** the `/create` id field and copy fidelity (`rolesSettings`, privacy,
type); that the group detach on a freshly created node removes exactly that group's rows and
nothing else (the read-back would flag anything else as unconfirmed); `PUT /acl` raising a student
who also holds a group-derived row. The acceptance run reads a copied node's ACL before and after,
for a person who is in two groups.

### Non-goals
No class or role move (the result says: move the student in Matrix by hand), no copy of layout,
interaction or module, no formation change (CUI ↔ RES ↔ DHI — the icon stays). Copy and delete
exist only as the operator's explicit, previewed choice (above).

### Files
- [level-change.ts](src/main/services/level-change.ts) — **pure core**, all IO injected
  (`LevelChangeDeps` = `read`, `list`, `updateDescription`, `updateColor`, `addTags`, `removeTags`,
  `sleep` plus the copy deps below and `remove`): template choice (`pickV3`), section matching, tag
  diff, plan (`buildPlan`: sections, `templateOnlyItems`, `profileOnlyItems`, widget),
  `applyDecisions` / `selectActions`, `runActions` (copies, deletes, widget), `runLevelChange`
  (dry run = the plan, with descendant counts). Tests in `level-change.test.ts`.
- [level-change.service.ts](src/main/services/level-change.service.ts) — **thin IO layer**:
  `listLevelChangeStudents` (local), `levelChangeCandidates`, `planLevelChange`,
  `executeLevelChange`, the reconcile above. Logs carry profile ids only.
- [level-change-copy.ts](src/main/services/level-change-copy.ts) — pure: `copySection` (deps
  `readFull`, `listFull` (strict), `create`, `remove`, `acl`, `setRole`, `detachGroup`, `sleep`),
  `planAclFix`, `baselineOf`, `accessState`, `aclMatches`, `inviteRole`, `shareRoles`,
  `groupRoleProblem`, `PARTIAL_COPY_PROBLEM`. Tests beside it.
- [level-change-extra.ts](src/main/services/level-change-extra.ts) — pure: `countDescendants`,
  `removeConfirmed`, `deleteSection`, `widgetDescription`. Tests beside it.
- [level-change-wire.ts](src/main/services/level-change-wire.ts) — API response → typed rows
  (`toCopyNode`, `toAclRows`, `studentIdFromAcl`), `copiesRefusal`. Tests beside it.
- [hazu-api/api.ts](src/main/services/hazu-api/api.ts) — `sendApiRequestUpdateChecked` (the
  original update swallows errors), `sendApiRequestDetachGroupChecked` (the original
  `sendApiRequestRemoveGroup` swallows errors), `sendApiRequestSetAclRoleChecked`,
  `sendApiRequestListStrictChecked`; [hazu-api/create-full.ts](src/main/services/hazu-api/create-full.ts)
  — the checked create used by the copy.
- [shared/level-change-types.ts](src/shared/level-change-types.ts) — plan, outcome, candidates;
  [shared/level-change-decisions.ts](src/shared/level-change-decisions.ts) — decisions, defaults,
  widget detection.
- IPC `LEVEL_CHANGE_STUDENTS`, `LEVEL_CHANGE_CANDIDATES`, `LEVEL_CHANGE_PLAN`,
  `LEVEL_CHANGE_EXECUTE`; the apply is one Task Queue task (`levelChange`, in
  [TaskQueueContext.tsx](src/renderer/contexts/TaskQueueContext.tsx)).
- [LevelChangeSection.tsx](src/renderer/components/tools/LevelChangeSection.tsx) and
  `level-change-logic.ts` (+ test) — student search (two letters minimum; not-eligible students
  greyed with the reason), target level and template dropdown, « Aperçu », « Appliquer », and the
  last run's result (`resultView`); uncertain adds appear only with their box (`certainAdds`).
  `LevelChangeActions.tsx` holds the copy / delete / widget boxes, `DeleteSectionsConfirmModal.tsx`
  the delete confirmation (count / « au moins N » / « contenu inconnu »).
- Like Missions and the archives, **develop and test against a scratch userData copy**, never the
  real DB: the change writes to the live Hazu.

## Matrix

The Matrix tab ([MatrixPage.tsx](src/renderer/pages/MatrixPage.tsx)) is a spreadsheet-style grid
for viewing and editing **person × room** assignments directly — persons are rows, rooms are
columns, and every cell is a role dropdown.

### How it works
- **Data** — [useMatrixData.ts](src/renderer/hooks/useMatrixData.ts) loads `getPersons()`,
  `getRooms()`, and `getAllAssignments()` from local SQLite and builds a `personId-roomId → role`
  lookup. No dedicated IPC — it reuses existing read channels.
- **Grid** — [MatrixGrid.tsx](src/renderer/components/MatrixGrid.tsx) is **virtualized** (only
  visible rows/columns rendered, plus a buffer), so it scales to large datasets. The person column
  and room headers stay pinned while cells scroll both directions.
- **Edit a cell** — pick a role from the dropdown (`-`, Student, Mentor, Teacher, Course T.,
  Advisor, Guardian). The change is applied **optimistically** to local state, then enqueued as a
  `roleUpdate` task — the **same** Task Queue + `updateUserRole` → `WEBHOOK_UPDATE_USER_ROLE` →
  S4 reliable role-write path the Bulk Import Assignment tab uses (retry + verify against group-ACL
  truth + local reconcile; see [Reliable Role Writes (S4)](#reliable-role-writes-s4)). On failure —
  including a write the server accepted but group truth does **not** confirm — the cell **reverts**
  via the task's `onError`.
- **Filter/search** — [MatrixFilters.tsx](src/renderer/components/MatrixFilters.tsx) toggles person
  and room types (empty selection = show all) and free-text searches both axes. Rows/columns sort by
  type then alphabetically; searching one axis "smart-sorts" the other so the top match's assigned
  rows/columns float to the front.
- **Delete / rename from headers** — room headers carry rename + delete icons (faint until hovered); hovering a
  person row reveals delete. These open confirmation modals
  ([DeleteConfirmationModal.tsx](src/renderer/components/DeleteConfirmationModal.tsx),
  [RenameRoomModal.tsx](src/renderer/components/RenameRoomModal.tsx)) and call `deleteRoom` /
  `deletePerson` / `renameRoom` (`WEBHOOK_DELETE_ROOM` / `WEBHOOK_DELETE_PERSON` / `WEBHOOK_RENAME_ROOM`),
  then `refetch()` the grid. Unlike cell edits, these run **immediately** — not through the queue.

### Matrix vs. Bulk Import Assignment
Both write through the same `roleUpdate` task → `WEBHOOK_UPDATE_USER_ROLE` → S4 reliable role-write
helper (`reliableUpdateUserRole`; see [Reliable Role Writes (S4)](#reliable-role-writes-s4)). Matrix
is for **manual, one-cell-at-a-time** edits with live optimistic feedback; the Bulk Import
**Assignment** tab is for **batch** assignment from a spreadsheet. Deleting/renaming rooms and
deleting persons is Matrix-only (in CIE mode: room rename/delete only, gated per column — see
[CIE Mode (S9)](#cie-mode-s9)).

### Prerequisites
- Run the main sync first (Dashboard > Sync) — the grid renders entirely from local SQLite.

## Bulk Import

The Bulk Import tab ([BulkImportPage.tsx](src/renderer/pages/BulkImportPage.tsx)) pushes spreadsheet data (CSV/Excel) **into** Hazu. One shared file upload feeds five sub-workflow tabs:

| Tab | Purpose | Writes |
|-----|---------|--------|
| **Room Creation** | Create rooms from one column of values, each with a template | Creates rooms |
| **Person** | Create persons (students, teachers…), optionally assigning rooms at creation (grouped) | Creates persons |
| **Assignment** | Assign **existing** persons to **existing** rooms with a role | Updates roles |
| **Verify** | Diff of the spreadsheet vs. Hazu's synced state (match by e-mail or name), leaver list | Nothing itself; « Archiver la sélection » queues `archivePerson` (complete mode only) |
| **Contrôle** | Student × class / company / canton check of the file against Hazu, with saved correspondences and the leaver list (complete mode only) | `roleUpdate` add / remove via the Task Queue; `archivePerson` from the leaver list |

### Task Queue (all writes go through it)
Writes are never called directly — each workflow **enqueues** tasks into the Task Queue
([TaskQueueContext.tsx](src/renderer/contexts/TaskQueueContext.tsx), rendered by
[TaskQueuePanel.tsx](src/renderer/components/TaskQueuePanel.tsx)). Tasks run **one at a time,
sequentially**, each tracked `queued → processing → success/error` with individual retry. Bulk
Import queues `createRoom`, `createPerson`, `roleUpdate`; the Discrepancies page queues `healTag`
(S3) and `revokeOrphanAccess` (S6) — Verify's leaver list queues `archivePerson`, and the Archive tab queues `archiveRoom` / `restoreRoom` /
`archivePerson` / `restorePerson` — the full `TaskType` union is eleven: `roleUpdate`, `createRoom`,
`createPerson`, `healTag`, `revokeOrphanAccess`, `pruneDeadTags`, `archiveRoom`, `restoreRoom`,
`archivePerson`, `restorePerson`, `levelChange` (the Outils tab). The footer buttons only
queue tasks; nothing hits the API until the queue processes them. Modals (create room/person) call
the API directly and push a completed `addNotification` into the same panel.

### Assignment workflow (assigns existing persons to existing rooms — creates nothing)
1. **Map columns** — tag one column as **Email** (`assignEmail`) and one as **Room** (`assignRoom`) in the data preview.
2. **Pick a role** — from synced user types (`getUserTypes()`): student, companymentor, schoolteacher, courseteacher, stateadvisor. Applies to the batch; overridable per row in the preview.
3. **Person Matching** ([PersonMatchingPanel.tsx](src/renderer/components/bulk-import/PersonMatchingPanel.tsx)) — unique emails auto-matched to local persons by **exact, case-insensitive email**; unmatched resolved manually (already-used persons filtered out to prevent double-assignment).
4. **Room Matching** ([RoomMatchingPanel.tsx](src/renderer/components/bulk-import/RoomMatchingPanel.tsx)) — unique room strings auto-matched to local rooms by **exact, case-insensitive title**; unmatched resolved manually. Exact-only (no fuzzy matching — that is Verify-only).
5. **Preview** ([AssignmentPreviewPanel.tsx](src/renderer/components/bulk-import/AssignmentPreviewPanel.tsx)) — resolved rows deduped by `personId:roomId`; rows already present in local `person_room_assignments` are flagged and **auto-excluded**. Toggle rows in/out; override role per row.
6. **Execute** — enqueues one `roleUpdate` task per included row.

Each `roleUpdate` → `updateUserRole(personId, roomId, oldRole, newRole)` → `WEBHOOK_UPDATE_USER_ROLE`
handler → the **S4 reliable role-write path** (`reliableUpdateUserRole`; see
[Reliable Role Writes (S4)](#reliable-role-writes-s4)). It still posts to
`POST /api-v2-admin/update-user-roles` (same endpoint Person Creation uses; `templateId` = `root_hazu_id`, the school template),
now wrapped in retry + verify-against-group-ACL-truth. On a **confirmed** write it reconciles local
`person_room_assignments` **from truth** (`INSERT OR REPLACE`, or `DELETE` when the role resolves to
`_`), so no full re-sync is needed; a write the server accepted but truth contradicts returns
`success:false` (the task shows an error, and in Matrix the cell reverts).

### Verify workflow (read-only diff, plus the leaver list)
[VerifyAssignmentsTab.tsx](src/renderer/components/bulk-import/VerifyAssignmentsTab.tsx) matches the
spreadsheet against synced persons and assignments. Columns: e-mail, full name **or** first + last
name, and an **optional** room column. At least one of e-mail or a name is required; with a room
column the assignment diff runs (*missing in Hazu*, *extra in Hazu*, *unmatched rooms*), without it
only the person check. Room names are matched via strict/normal/loose fuzzy modes
([fuzzyMatch.ts](src/renderer/utils/fuzzyMatch.ts)). Good to run before and after an Assignment batch.

**Person matching** is the pure matcher [person-match.ts](src/shared/person-match.ts) (tests beside
it); the Assignment tab's person matching stays exact-e-mail. Names are compared on the profile
title (`display_name` — `first_name`/`last_name` are that title split at the first space and are not
reliable), lower-cased, accents stripped, hyphens/apostrophes/punctuation as spaces, as a **sorted
set of words**, so order does not matter. A row has one of three outcomes:
- **matched** — its e-mail hits one person and the name agrees (equal or near) or is absent, or
  there is no e-mail hit and the name equals exactly one person's;
- **à vérifier** — the e-mail hits one person and the name another, or a name that is neither equal
  nor near that person's (conflict: a copy-down error must not silently match the e-mail's owner and
  list the named student as a leaver; that person first, then equal- and near-name persons as
  candidates); the name equals
  several persons' (ambiguous); or a **near** name: one side's words all contained in the other (a
  middle or double name, the smaller side at least two words), or one differing word pair of 5+
  letters at edit distance ≤ 2. The matcher never guesses: when in doubt it says « à vérifier »;
- **unknown** — nothing.

This matching exists because `persons.email` is the `hz-config-userid-*` tag, which holds an e-mail
on some profiles and an account UID on others, so e-mail alone can fail on a valid student.

**Result sections** ([PersonCheckResults.tsx](src/renderer/components/bulk-import/PersonCheckResults.tsx),
pure decisions in [verify-logic.ts](src/renderer/components/bulk-import/verify-logic.ts)):
- « À vérifier » — each row is confirmed (same person), or rejected (none of these), and can be undone;
- « Lignes sans correspondance » — unknown rows, each of which can be **attached by hand** to a
  Hazu person (name search, 2 letters minimum, persons already claimed excluded);
- « Élèves dans Hazu, absents du fichier » — the **leavers**: Hazu students claimed by no matched,
  confirmed or hand-attached row and not the candidate of a still-undecided « à vérifier » row.
  Rejecting a candidate releases that student onto the list. **Students only** (other roles are
  matched if in the file, never listed as leavers), and only when a **name column** is mapped — an
  e-mail alone could list a valid student whose identity tag holds a UID. A **class filter** above
  the list (school classes of the last sync, « sans classe », « toutes les classes ») **starts
  empty**, and the list and the archive button stay empty until something is chosen, so a partial
  file can never propose the whole school. The header reads « n élèves absents du fichier sur m dans
  les classes choisies »; matching itself always runs against every Hazu student. Two warnings sit
  under it: rows of the file with no e-mail and no name are not compared, and rows without a
  correspondance (« check that a missing student is not one of them »); a third notes rows still à vérifier.
- **« Archiver la sélection »** — tick leavers, then one confirmation (how many students, the total
  of room removals, that it is slow, the stale-sync warning) enqueues one `archivePerson` task per
  student (see [Person Archive](#person-archive)). Shown in **complete mode only** (Verify is not a
  CIE-mode workflow anyway). When the Task Queue drains, persons and assignments are reloaded and
  the lists recomputed.
- **Everything resets when the file changes** — column mappings, results, decisions, ticks, the
  class filter, pending plans — and a plan or reload that finishes after the file changed is discarded.

### Contrôle (complete mode only)

The **Contrôle** tab ([ControleTab.tsx](src/renderer/components/bulk-import/controle/ControleTab.tsx))
treats the school's spreadsheet (one row per student) as the reference and Hazu as its copy: it lists
what is **missing** in Hazu and what Hazu has **in excess**, per student and per class, company and
canton, and fixes the ticked lines through the Task Queue. Verify stays as it is. Workflow
`'controle'` in `ALL_WORKFLOWS` of [app-mode.ts](src/shared/app-mode.ts), **not** in `CIE_WORKFLOWS`.
Spec: [docs/specs/2026-11-26-controle-design.md](docs/specs/2026-11-26-controle-design.md). It reads
local SQLite only (sync first); roles other than `student` are neither checked nor fixed; no person is
created, and a room only on the operator's « Créer dans Hazu » (below); no CIE column, and CIE rooms
are never candidates for the class column.

**Three steps.**
1. **Colonnes** — map identity (e-mail and/or first + last name or full name) and at least one of
   class, company, canton (mapping keys `ctlFirstName`, `ctlLastName`, `ctlFullName`, `ctlEmail`,
   `ctlClass`, `ctlCompany`, `ctlCanton`). A column cannot be mapped twice: the mapping dropdown
   greys out a mapping already used. No identity, a first name without a last name (or the reverse,
   even beside an e-mail — the full name replaces both), or no room column disables « Continuer »
   with the reason (`columnsReady`).
2. **Correspondances** — one panel per category (students, classes, companies, cantons) with an
   « n à résoudre » counter; « Contrôler » opens when every counter is 0 (an « ignoré » value counts
   as resolved).
   **« Créer dans Hazu »** sits beside « Confirmer » / « Ignorer » on an open room value (class,
   company, canton), when the type's category folder (child of root of that type, as Room Creation's
   `findTargetId` — `creationTargetId`) is known and no room already carries the value's exact title
   (twins). The inline form takes the name (the file's value, editable; refused when empty or equal,
   `roomKey`-wise, to a local room of the type — `createNameProblem`) and a template of the type (read
   once with `fetchTemplates`; one template is preselected). « Créer » queues one `createRoom` task —
   the existing create handler, which stores the room locally and completes its class id and role
   groups — and the value reads « création en cours » and cannot be queued again. On success the
   rooms are re-read and the value is **saved** as linked to the new room id; on failure it reads
   « création en échec — voir la file » and is open again. A creation that succeeded but whose re-read or link save failed reads « salle créée, lien non enregistré » and is **never offered again** (the room exists). « Créer » is refused while the sync is incomplete (`CONTROLE_SYNC_STATE`): the exact-name check runs on local rooms, which may then be partial. A creation whose webhook timed out after
   the room landed shows as a failure while the room exists; it appears at the next sync — check
   before creating it again.
3. **Résultats** — the check, filters, ticks, « Corriger la sélection », and the leaver list.

**Saved correspondences** (`file_correspondence`, local only, never written to Hazu; the sync and the
archives never touch it). A link is keyed by `(category, file_key)`: rooms by the value trimmed,
spaces collapsed and lower-cased, accents kept (`roomKey`); students by `email:{e-mail}` when the row
has one, else `name:{nameKey}` — lookup tries the e-mail key, then the name key. The same text in two
categories is two independent links. Confirming a choice saves it, « Ignorer » saves it with no Hazu
id. Rooms: saved link → exact title match on exactly one room of the column's type (used, **not saved**,
so it follows a rename) → otherwise open, with the best fuzzy suggestion preselected; two rooms of that
type with the same title stay open and the dropdown shows their parent folders. Students: saved
link, else `matchRows` ([person-match.ts](src/shared/person-match.ts)); matched rows are used, not
saved; « à vérifier » and unknown rows are resolved by hand and the decision is saved. The
« Correspondances enregistrées » drawer lists every saved link per category with « Modifier » and
« Supprimer ».
- **Stale, never ignored.** A saved link whose room is no longer in local `rooms` (or whose person is
  no longer a local student) is « lien périmé » and goes back to open — treating it as ignored would
  hide a leaver. Two saved links on one key that disagree are a conflict, treated as stale.
- **Collisions.** A saved student link is applied only when the row does not contradict it: if the
  row's e-mail exactly hits **another** person, or the link was found by name and both sides carry a
  different real address, the row goes to « à vérifier » (saved person and the e-mail's person as
  candidates). A name key shared by two or more file rows is never used, for lookup or save, whether
  the rows have an e-mail or not (it cannot tell them apart): a row with an e-mail still uses its
  `email:` key, a row without one gets no saved link and its decision is not saved; a name match
  shared by such rows is « à vérifier ».
- **« Ignoré » is re-decided when the matcher finds someone.** A saved student « ignoré » holds only
  while `matchRows` finds nobody for the row; when it now matches a person or has candidates, the row
  goes to « à vérifier » (conflict) with them — an ignored row names nobody, so keeping it would list
  that student as a leaver. A row still « à vérifier » keeps its candidates off the leaver list.
- **Changing the file** resets mappings, results and ticks (`resetForNewFile`) — never the saved links.

**The check** ([cross-check.ts](src/shared/cross-check.ts), `crossCheck`). Per student row whose
student is resolved, per mapped category, with the group truth of the last sync
(`person_room_assignments`) as the Hazu side:
- cell empty → not checked for that category; value resolved to room R → **OK** when the student holds
  `student` in R, **Manquant** (fix: add) when he holds nothing there, **autre rôle** (reported, not
  fixed) when he holds another role; every other room of the same type where he holds `student` →
  **En trop** (fix: remove);
- **No removal on a guess.** A value that is « ignoré », or names a room of another type, is **non
  vérifiable**, and then **no « En trop » is proposed for that category of that student** — the right
  room is unknown, so no other room can be called wrong. A row whose student is ignored, unresolved,
  or no longer a local student at reload is not checked.
- « En trop » is proposed for every category, always unticked (a student may legitimately be in
  several classes); for company and canton the line also carries « Hazu : n entreprises / n cantons »
  when he holds more than one. Two rows resolving to one student are both checked, excess is computed
  against the union of their rooms, and the student is flagged « deux lignes du fichier ».

**Fixes go through the Task Queue and S4.** Nothing is ticked by default; « Cocher les manquants »
ticks the visible « Manquant » lines, there is **no** shortcut for removals. A tick is keyed by line
and status (`tickId`), so a line whose status changes loses it. « Corriger la sélection » opens one
confirmation (counts, the **removal lines listed by name**, a company warning « 5-Enterprise ne
trouvera plus l'entreprise de l'élève », and S4's slowness of ~22 s per write); confirming enqueues
one `roleUpdate` per line through `addRoleUpdateTask` — add `'_' → 'student'`, remove
`'student' → '_'` — i.e. [Reliable Role Writes (S4)](#reliable-role-writes-s4), success decided by
group truth. A line shows its task's state and is locked while queued or running; when the queue
drains, persons and assignments are reloaded and the check recomputed (links kept). A failed line
stays with « échec — voir la file ».

**Sync-state gate.** The archive's `syncState` ([person-archive.ts](src/main/services/person-archive.ts))
decides, through `CONTROLE_SYNC_STATE`: a sync running, failed, quit, or with unreadable groups
(`sync_skipped_groups > 0`) **blocks step 3** (« synchronisation incomplète — synchronisez
d'abord »), because partial group truth would produce false « Manquant » / « En trop ». Older than
24 h only warns above the results.

**Only what the operator saw is fixed or archived.** Selection is taken from the **visible** lines
(`selectedLines`): a ticked line hidden by a filter is never enqueued, and changing a filter never
fixes hidden lines. At « Confirmer » the modal's lines are **re-derived** from the current check
(`confirmCheck`, after a fresh sync-state read): every shown line must still exist with the same
status, boxed and unlocked, and the sync complete — otherwise nothing is enqueued, the still-valid
lines are shown again with « La liste a changé — vérifiez à nouveau. », and an incomplete sync closes
the modal. A double click enqueues once. The leaver archive confirmation does the same
(`plansToEnqueue`: persons still on the list and not already queued; none on an incomplete sync).

**Leavers.** Verify's leaver list (`findLeavers`, the class filter that starts empty, « Archiver la
sélection » → `archivePerson`, see [Person Archive](#person-archive)) is the last section, fed by the
resolved students (`leaverMatches`: an ignored row names nobody).

**Files.**
- [correspondence.ts](src/shared/correspondence.ts) — **pure**: `roomKey`, `studentKeys`,
  `resolveRoomValues`, `resolveStudents`, `isResolved`. Tests beside it.
- [cross-check.ts](src/shared/cross-check.ts) — **pure**: `crossCheck`, `fixesFor`. Tests beside it.
- [correspondence.service.ts](src/main/services/correspondence.service.ts) — **thin IO layer**: list /
  save (one transaction; an invalid category rejects the batch) / delete, `controleSyncState`. Logs
  never carry file values (they may be names).
- [controle/](src/renderer/components/bulk-import/controle/) — `ControleTab`, `RoomCorrespondencePanel`,
  `StudentCorrespondencePanel`, `SavedCorrespondencesDrawer`, `ControleResults`, `FixConfirmModal`,
  and `controle-logic.ts` (+ test): column readiness, rows, saved-link decisions, visible lines,
  ticks, `confirmCheck`.
- IPC `CORRESPONDENCE_LIST`, `CORRESPONDENCE_SAVE` (upsert), `CORRESPONDENCE_DELETE`,
  `CONTROLE_SYNC_STATE`.

### Prerequisites
- Run the main sync first (Dashboard > Sync). Persons, rooms, roles, and `admin_id` all come from
  local SQLite — Assignment/Verify only match against already-synced data.

### Working with results without a re-sync
Every write updates local SQLite itself, so a batch's results are usable straight away:

- **The page reloads after each batch.** When the Task Queue drains, `BulkImportPage` re-reads
  what the finished tasks could have changed: rooms after `createRoom`, persons after
  `createPerson`, existing assignments after `roleUpdate`/`createPerson`. Rooms and persons
  created in one tab can be matched in the Assignment tab right away. Only those lists are
  reloaded, because reloading persons or rooms clears the manual matches.
- **A new room is completed at creation.** After the create-group webhook returns,
  `completeAndStoreNewRoom` ([room-completion.service.ts](src/main/services/room-completion.service.ts),
  pure core [room-completion.ts](src/main/services/room-completion.ts)) sets the room's
  `class_id` (from the webhook snapshot's tags, or one read of the room) and writes its role
  groups to `distribution_groups`. It lists the sharing container (its id is stashed as
  `sharing_container_id` by the sync) up to 3 times, 1 s apart, until one group per synced role
  is found. Without those groups, S4 could not verify an assignment to the new room and fell
  back to trusting the status code. It never fails the creation: a gap is logged as
  `[room-completion] room=… classId=… groups=n/5 note=…` and the next sync fills it.
  `parseShareTag` lives in room-completion.ts and is shared with the sync.
- **Not yet covered:** a person created between syncs keeps a minimal `persons` row (no tags,
  icon, or colour) until the next sync.

## Reliable Role Writes (S4)

Role assign/remove writes — Matrix cell edits, Bulk Import **Assignment**, and person-creation room
assignment — all go through one hardened helper so a write is **never falsely reported as
succeeding**. It keeps the designated `POST /api-v2-admin/update-user-roles` endpoint (no ACL/group
bypass) but wraps it in **retry → verify-against-group-ACL-truth → reconcile-local**.

### Files
- [role-write.ts](src/main/services/role-write.ts) — **pure core**, all IO injected (no DB/HTTP
  imports; unit-tested without the native module): `isRetryableError`, `backoffMs`,
  `evaluateVerification` (the assign/remove/change decision table), and the `runReliableRoleWrite`
  orchestrator. Tests in [role-write.test.ts](src/main/services/role-write.test.ts).
- [role-write.service.ts](src/main/services/role-write.service.ts) — **thin IO layer**:
  `reliableUpdateUserRole(personId, roomId, oldRole, newRole)` gathers `root_hazu_id`, the person's
  `email`, and the role-group ids from SQLite, builds the real deps (axios POST +
  `sendApiRequestGetAclInfo` membership reads + `sleep`), runs the orchestrator, then reconciles
  local `person_room_assignments`.

### Flow (all IO injected into the pure core)
1. **Write, retrying only transient failures** — POST `update-user-roles`; retry on 5xx / network /
   timeout with exponential backoff (`500 * 2^n`, up to 3 attempts). A 4xx fails fast. **After a
   timeout/network failure, group truth is read before resending**, and a write that already landed
   is not resent: Hazu support confirmed a role change whose server-side permission update outlasts
   the 120 s client timeout (for a student already in many classes), and a blind resend re-triggers
   that heavy job. A 5xx resends without the check; the final verify still catches one that landed.
2. **Verify against group truth** — re-read the role-GROUP ACL (up to 3 reads, 750 ms apart, to ride
   out cache lag) and match the person against ACL entries by email (`description`) **or account id
   (`authorId`)**, skipping `isGroup` entries (`isIdentityInAcl`). The authorId path matters because
   `persons.email` sometimes holds the account UID rather than an email (a Hazu data quirk) — when it
   does, it equals the ACL entry's `authorId`, not its `description`. If the local identity is neither
   a valid email nor a matched account id, verification is treated as **cannot-verify** (trust the 2xx)
   rather than a false negative. Groups are truth; profile tags are not consulted here.
   A **failed ACL read is transient** and retried within the same 3-read budget; only a permanent
   gap (no local identity, role group not synced, account id not on the profile ACL) ends the loop
   at once. Before 2026-09-24 one failed read was swallowed into "cannot verify" and ended the loop,
   logged only as `verifyRan=false` with no reason.
   Verification also runs after a **failed** write, for the reason in the success rule below — a
   4xx is the one exception (rejected at the boundary; a read there could only ever confirm
   pre-existing state and would mask a malformed request).
3. **Reconcile local from truth** — write local `person_room_assignments` to match what the ACL
   actually shows (`INSERT OR REPLACE`, or `DELETE` when the role resolves to `_`) after a 2xx, or
   after a failed write that truth nonetheless **confirms**. The reconcile runs in its own try/catch
   so a local-DB failure can't flip a real API success. A failure truth does *not* confirm leaves
   local state untouched.

### Success rule
**Group truth outranks the status code, in both directions.** Where truth could be read,
`success = verified`; where it could not, `success = postOk`. Concretely:

- a 2xx that group truth **contradicts** → `success:false` (the caller shows an error; in Matrix the
  cell reverts);
- a **transport failure (5xx / network / timeout) that truth confirms** → `success:true`, and local
  state reconciles to truth. This is not defensive coding: measured against this endpoint, two
  profiles returned HTTP 500 on all four add attempts while the member actually landed in the group,
  and 15 of 22 non-responses in the full sweep had in fact been applied. **A failure status carries
  no information about whether the write committed** — only the group ACL does. Without this, Matrix
  reverts a cell whose change actually took effect.
- a write that **cannot be verified** (blank email, role-group not synced locally, account id not
  on the profile ACL, or every ACL read in the loop failing) → falls back to the status code: a 2xx is trusted and reconciled optimistically to the
  intended role; a failure stands as a failure.

Each write logs one concise `[role-write] … success=… postOk=… verifyRan=… verified=… attempts=…`
line to the main-process console — a write that landed despite a transport failure reads as
`success=true postOk=false verified=true`. When truth could not be read, the line says why:
`verifySkipped=unverifiable(<reason>)` for a permanent gap, or `verifySkipped=read-error(<message>)`
when every ACL read in the loop failed. The IPC handler contract is unchanged
(`{ success, error? }`), so the renderer's Task Queue needs no change; the behavior changes are that
an unconfirmed write now correctly reports failure instead of a silent success, and a confirmed
write now correctly reports success instead of a false failure. (The old fire-and-forget `ASSIGNMENTS_EXECUTE`
handler + its `executeAssignments` preload method were removed — they had no renderer callers.)

## Orphan Access Removal (S6)

The Discrepancies page ([DiscrepanciesPage.tsx](src/renderer/pages/DiscrepanciesPage.tsx)) reports
where profile tags and group-ACL truth disagree, computed read-only from the last sync
(`membership_issues`, populated during sync). One row type, **`unknown`** — a group member with an
account id but no local Hazu profile at all, an **orphan** — gets a per-row **`Revoke access`**
button. The rationale: an account with no profile doesn't need room access, so removing it is safe.
This is the one **destructive** write path in the app; every other Discrepancies action (`healTag`,
S3) only adds a tag.

### Access lives in two places
An orphan's access is not just the role-group membership. For roughly two-thirds of measured
orphan grants, Hazu also carries a **direct entry on the room item itself** — and critically,
**that direct grant is recorded with `isGroup: true`**. Revocation therefore removes and verifies
both places: the role group and, when present, the direct room-item ACL entry. Removing only the
group would make the discrepancy row disappear while the room access stayed live — worse than
doing nothing, because the report would go quiet.

### The `isGroup` trap — do not reuse `isIdentityInAcl` here
[role-write.ts](src/main/services/role-write.ts)'s `isIdentityInAcl` **skips entries where
`isGroup` is true** — correct for S4's role-group verification, where a group is never itself a
member of the group. But an orphan's direct room-item grant *is* stored with `isGroup: true`, so
running it through `isIdentityInAcl` would report "absent" for access that is still live, turning a
failed revocation into a false success. [orphan-removal.ts](src/main/services/orphan-removal.ts)
therefore has its own predicate, **`findAccountOnAcl`** (and its boolean wrapper `isAccountOnAcl`),
which matches by account id **without** the `isGroup` skip. If you ever find yourself reaching for
`isIdentityInAcl` to check a room-item ACL, stop — that is this trap.

### Files
- [orphan-removal.ts](src/main/services/orphan-removal.ts) — **pure core**, all IO injected:
  `findAccountOnAcl` / `isAccountOnAcl` (the `isGroup`-safe predicate above), `evaluateRemoval` (the
  both-ACLs-absent decision), and the `runOrphanRemoval` orchestrator. Reuses `isRetryableError` /
  `backoffMs` from role-write.ts. Tests in
  [orphan-removal.test.ts](src/main/services/orphan-removal.test.ts).
- [orphan-removal.service.ts](src/main/services/orphan-removal.service.ts) — **thin IO layer**:
  `planOrphanRemoval(accountId, groupId, roomId)` reads both ACLs live and returns the grants found,
  **throwing** if either ACL can't be read (an unreadable ACL is never treated as an absent grant);
  `revokeOrphanAccess(accountId, groupId, roomId)` re-plans internally, runs the core with real
  deps (`sendApiRequestRemoveUserChecked` + `sendApiRequestGetAclInfo` reads + `sleep`), then
  reconciles `membership_issues` in its own try/catch.
- `src/main/ipc/index.ts` — `ORPHAN_ACCESS_PLAN` (read-only) and `ORPHAN_ACCESS_REVOKE` (write)
  handlers, both `(accountId, groupId, roomId)`.
- [TaskQueueContext.tsx](src/renderer/contexts/TaskQueueContext.tsx) — `revokeOrphanAccess` task
  type, alongside `roleUpdate` / `createRoom` / `createPerson` / `healTag`.
- [RevokeAccessConfirmationModal.tsx](src/renderer/components/RevokeAccessConfirmationModal.tsx) —
  lists every grant about to be removed (role group, and the room item when present, with its
  `aclRole`) and states plainly that this is destructive.
- [DiscrepanciesPage.tsx](src/renderer/pages/DiscrepanciesPage.tsx) — the `Revoke access` button
  (only on `unknown` rows carrying both `uid` and `groupId`); click calls the plan channel and opens
  the modal; confirming enqueues one `revokeOrphanAccess` task; `refetch()` once it settles.

### Flow
1. **Plan** — read the group ACL and the room ACL live; emit one grant per place the account
   actually appears. Throws if either ACL can't be read, so the modal never under-promises what
   will be removed.
2. **Execute, retrying only transient failures** — re-plan internally from the confirmed ids
   (the IPC call only carries `accountId`/`groupId`/`roomId`, not the grant list the modal showed;
   re-planning can only shrink the delete set, never grow it), then `DELETE /acl` per grant via
   `sendApiRequestRemoveUserChecked`, retrying 5xx/network/timeout with backoff. A 4xx fails fast.
3. **Verify against both ACLs regardless of the plan** — re-read the role-group and room-item ACLs
   (up to 3 reads, 750 ms apart, to ride out cache lag) with `isAccountOnAcl`. Unlike S4, this still
   runs after a non-retryable 4xx — a 404 from `DELETE /acl` plausibly means "already absent," and
   the read answers that directly rather than short-circuiting on the status code.
4. **Reconcile local from truth** — on a confirmed removal, delete the matching `membership_issues`
   row, in its own try/catch so a local-DB failure can't flip a real API success. Any survival
   leaves local state untouched.

### Success rule
**Truth outranks the status code, in both directions, and a partial removal is always a failure.**
Success requires an ACL read confirming the account is absent from **both** the role group and the
room item:

- a delete that returns 2xx but truth still shows the account on either ACL → `success:false`,
  naming which one survived;
- a delete that fails (5xx/network/timeout/4xx) but truth confirms the account is gone from both →
  `success:true`, reconciled locally — the same "don't trust the status code" lesson as S4;
- one grant gone and the other still present → always `success:false`, never reported as done;
- truth unreadable (an ACL read error) → falls back to the delete status codes.

Each write logs one line to the main-process console:
`[orphan-removal] account=… room=… group=…: success=… deleteOk=… verifyRan=… verified=…
surviving=[…] attempts=…`.

## Dead-Tag Pruning (S7)

The Discrepancies page also reports **unmatched class ids** — breadcrumb tags of the form
`hz-config-class-<classId>-<role>` on real profiles that name a class id no local room maps to.
Most of these are dead: the room was deleted in Hazu, but nobody cleaned up the breadcrumbs it
left on every assigned person's profile. A **`Check & prune missing rooms`** button probes each
unmatched id live and, on confirmation, permanently deletes the corresponding tags. Unlike S3's
`healTag`, which only adds a tag, this is destructive — the second destructive write path in the
app, after S6.

### The 404-only rule
Only a literal HTTP 404 on the class id's `read` call authorises deleting its tags. A bad key
turns every id whose room still **exists** into a 401; treating a 401 as "deleted" would arm the
prune against exactly those live rooms. So `classifyReadResult` in
[tag-prune.ts](src/main/services/tag-prune.ts) maps anything that isn't a success and isn't a
404 — 401, 403, 500, a timeout, a dropped connection — to `unreadable`, and `unreadable` is
always a skip, never a delete.

**Measured 2026-08-17, and not what the design originally assumed.** A bad key does *not* fail
every read. `GET /read` answers **404 for an unknown id regardless of the key**, and 401 only for
an id that exists; an empty key gives 500. The rule is therefore both narrower and more necessary
than "a broken key breaks everything": a credentials failure cannot manufacture a 404, but it can
strip the protection off every live room in the set, and only the 401→`unreadable` mapping keeps
those tags safe.

The practical consequence is for whoever tests this next. Breaking the API key and re-running the
button proves nothing on its own — today's fifteen unmatched ids are all genuinely dead, so they
answer 404 either way and the modal looks identical whether the rule works or not. To exercise the
rule you need an unmatched id that is **alive**: delete one live room's row from the local `rooms`
table (a sync restores it), and confirm the button counts it while the modal skips it — "Still
exists" with a good key, "Could not read" with a broken one, and the delete total unchanged in
both. Verified that way on 2026-08-17.

### `planTagPrune` does not throw on a failed read — unlike S6
S6's `planOrphanRemoval` throws when an ACL can't be read, because its plan enumerates what will
be *destroyed*: an unreadable ACL there could make the modal under-promise what removal will do.
S7's plan is the opposite shape. An unreadable class id only ever **removes** work from the
delete set — it can never add to it — so one flaky read must not block pruning every other
confirmed-dead id. `planTagPrune` therefore reports a failed read as a skip and keeps going. Do
not "fix" this asymmetry into S6's shape; it follows from what each plan is proving.

### Deletions are grouped by class id, not flattened
A person's plan entry carries `items: Array<{ classId, tags }>`, one entry per class id, rather
than two parallel `classIds`/`tags` arrays. The re-probe (below) must be able to confirm one of a
person's class ids as still-404 while the read for another comes back alive or unreadable, dropping
only that id's tags while still deleting the rest. Flat parallel arrays cannot express "drop this
one id's tags and keep the others" — a `PruneItem[]` grouped by id can.

### The re-probe is the authorisation, not the plan
The plan the operator confirms in the modal licenses nothing by itself. `runTagPrune` re-probes
each class id in its own task's payload before deleting anything, and only a fresh 404 confirms a
tag for deletion. Re-planning can only shrink a delete set between the modal and execution, never
grow it — exactly the S6 discipline (re-plan from confirmed ids, not from what the modal showed).

### Truth outranks the status code, in both directions
Same rule as S4 and S6. After the delete call, `runTagPrune` re-reads the person's profile tags
(up to 3 reads, 750 ms apart, riding out cache lag) and lets that read decide, not the delete's
HTTP status: a 2xx delete whose tags survive the read is not a success, and a delete that failed
transiently but whose tags are confirmed gone by the read is. Truth unreadable falls back to the
delete status code. A run that re-probes to zero confirmed ids is not a failure — it deletes
nothing, succeeds, and says so (see the Task Queue label handling in
[TaskQueuePanel.tsx](src/renderer/components/TaskQueuePanel.tsx)).

### Files
- [tag-prune.ts](src/main/services/tag-prune.ts) — **pure core**, all IO injected: `classifyReadResult`
  (the 404-only rule), `buildPrunePlan`, `probeClassIds`, and the `runTagPrune` orchestrator. Tests
  in [tag-prune.test.ts](src/main/services/tag-prune.test.ts).
- [tag-prune.service.ts](src/main/services/tag-prune.service.ts) — **thin IO layer**:
  `planTagPrune()` and `pruneDeadTags(personId, items)`, wiring real reads/deletes/sleep and
  reconciling local `persons.tags` from the confirmed-deleted set.
- `collectUnmatchedClassIds` in [discrepancy.ts](src/main/services/discrepancy.ts) — the single
  definition of "needs probing": every class id referenced by a breadcrumb tag that maps to no
  local room, grouped by id with its holders and their tags.
- `sendApiRequestRemoveTagsChecked` in [hazu-api/api.ts](src/main/services/hazu-api/api.ts) — the
  checked tag-removal call `runTagPrune` deletes through.
- `src/main/ipc/index.ts` — `TAG_PRUNE_PLAN` (read-only, rethrows so a failed plan reaches the
  page's error banner rather than opening an empty modal) and `TAG_PRUNE_EXECUTE` (write, returns
  its failure so the Task Queue can render and retry it).
- [TaskQueueContext.tsx](src/renderer/contexts/TaskQueueContext.tsx) — `pruneDeadTags` task type,
  alongside `roleUpdate` / `createRoom` / `createPerson` / `healTag` / `revokeOrphanAccess`.
- [PruneTagsConfirmationModal.tsx](src/renderer/components/PruneTagsConfirmationModal.tsx) —
  shows the tag/person/room counts to delete and the skipped ids with their reason, before
  confirming enqueues one `pruneDeadTags` task per person.
- [DiscrepanciesPage.tsx](src/renderer/pages/DiscrepanciesPage.tsx) — the
  `Check & prune missing rooms` button; click probes live and opens the modal; confirming enqueues
  the tasks; `refetch()` once they settle.

### Success rule
Same shape as S4 and S6: where the profile-tag read could confirm the outcome, that read decides;
where it could not, the delete's status code decides.

- a 404-confirmed id whose tags survive the follow-up read → not deleted, `success:false`, naming
  which tags remain;
- a delete that fails transiently but the follow-up read confirms the tags are gone →
  `success:true`, reconciled locally;
- an id that re-probes as `alive` or `unreadable` is dropped from the delete set before the call
  is even made — reported as skipped, not as failed;
- every id in a task skipped → `success:true`, zero tags deleted, reported as such rather than as
  an unqualified success (see the Important-#1 fix in the Task Queue panel).

## Room Tree Sync (S8)

`syncRooms` (in [sync.service.ts](src/main/services/sync.service.ts)) reads **category → room,
and stops**: it lists root, then each room category (Cantons, École professionnelle, Entreprise
formatrice, Cours interentreprises), and keeps the class-tagged children. Nothing below that
level is opened — not the inside of a class, and not the folders that sit *beside* the classes.

### Why flat (changed 2026-11-24)
S8 originally walked to depth 4 to pick up CIE courses filed in year folders (`CIE 2024`,
`CIE 2025`). That walk cost ~77 `listChildren` calls per sync, ~70 of them on folders that hold
no managed room: *Calendrier scolaire* beside the classes (and every holiday entry inside it,
each a 401), *Professions*/*Levels* beside the enterprises, and the CIE year folders. The decision
is that **the CIE archive is out of scope**: only this year's courses, which sit directly under
the CIE category, are managed. The walk now makes ~5 calls.

Consequences of dropping the archive:
- The ~31 archived CIE courses no longer appear in Matrix/Rooms, and their distribution groups
  end up with `room_id = NULL`, so their memberships are not read.
- Profiles still carry breadcrumb tags for those archived classes, so they show up as
  **unmatched class ids** on the Discrepancies page. *Check & prune missing rooms* is safe
  against them: the rooms still exist, so the probe answers 200 and they are skipped as
  "Still exists" (the S7 404-only rule).

### Files
- [room-tree.ts](src/main/services/room-tree.ts) — **pure core**, no DB/HTTP/Electron import:
  tag classification (`classifyNode`, `identifyRoomType`, `extractClassId`), the depth-capped
  `walkRoomTree` (`DEFAULT_MAX_DEPTH = 2`), and `summarizeWalkNotes`, which groups log lines by
  parent. The child-lister is injected. The walker itself stays generic (tests drive it at
  depth 4); the flat behaviour is only the default.
- [room-tree.test.ts](src/main/services/room-tree.test.ts) — classification, walk depth /
  truncation / read failures / cycles, and the flat default.

### Invariants that still hold
- **Never descends into a room.** A class-tagged node's children are course content.
- **A failed root listing throws.** `clearOldData()` has already emptied `rooms`, so swallowing
  it would wipe every room. A failed *category* listing is recorded in `readFailures` instead
  (and logged as a warning).
- **A room at depth 1** (directly under root) is recorded in `unexpectedRooms` and dropped:
  `parent_id = rootId` would collide with the category predicate
  [CreateRoomModal.tsx:86](src/renderer/components/CreateRoomModal.tsx) relies on.
- **Every room's `parent_id` is a category**, now that the walk is flat. The CIE-mode delete
  gate (`canDeleteRoom`, S9) therefore offers delete on every CIE course shown.

Folders beside the rooms land in `truncatedAt` and are logged as one **informational** line
(`N non-room folder(s) beside the rooms not opened (by design)`), not a warning.

## Group Membership Reads

`syncGroupMemberships` reads one ACL per role group (~835 groups at the 2026-11-24 count), and
it dominates sync time: each `/acl` read takes ~0.35 s, so the old sequential loop alone was
~4–5 minutes. `computeGroupAssignments` in
[group-membership.ts](src/main/services/group-membership.ts) now reads **8 at a time**
(`DEFAULT_ACL_CONCURRENCY`; measured: 10 in parallel gave ~0.09 s/read effective, no errors)
and assembles results in group order, so the output is identical to a sequential run.
A transient failure (5xx / network / timeout) is retried up to 3 times with `backoffMs`
backoff before the group is skipped and logged. This matters because a skipped group silently
drops its assignments and shows them as false discrepancies. A 4xx is not retried.

## CIE Mode (S9)

The app runs in one of two modes, stored in the `app_mode` setting: **`complete`** (all nine
pages) and **`cie`** (Dashboard, Matrix, Bulk Import only, scoped to CIE rooms and to students
and course teachers). `cie` is the default — `parseAppMode` treats anything that is not exactly
the string `complete` as `cie`, so a missing or corrupted setting reduces the surface rather than
opening it. A padlock in the header toggles between them; unlocking asks for `admin_password`.

### It is a guardrail, not a boundary

The app has no per-user authorization. One API key from Settings authenticates every call
([config.ts](src/main/services/hazu-api/config.ts)) and carries full platform rights, and it lives
in local SQLite on the machine running the app. CIE mode changes what someone does **by accident**,
not what they can do. Never describe it as restricting anyone's rights.

Narrowing `root_hazu_id` to the CIE subtree is not an alternative: rooms and persons are walked
from different branches of the same root (`syncRooms` vs. `syncPersonsFromContainers` in
[sync.service.ts](src/main/services/sync.service.ts)), so a CIE-only root yields courses with no
students.

### The lock's gate ships with a default value — change it before handing off a machine

`admin_password` is seeded with a default value present in this repository (in
[schema.sql](src/main/database/schema.sql) and a migration in
[index.ts](src/main/database/index.ts)) and there is no UI to change it. Until someone changes it
in the local SQLite `settings` table, "unlocking asks for the admin password" is checking against
a value anyone with this repo can read — not a real check. This is separate from the
guardrail-not-a-boundary point above: even taken as a guardrail against mis-clicks, it does not
work until the default is replaced on the machine being handed off.

### Every mode decision lives in one pure module

[app-mode.ts](src/shared/app-mode.ts) — no IO, no React, tested in
[app-mode.test.ts](src/shared/app-mode.test.ts) — owns `visiblePages`, `visibleWorkflows`,
`allowedPersonTypes`, `allowedRoomTypes`, and `parseAppMode`. **Add a new page, workflow, or role
there, not at the call sites**, or the two modes drift: a tab shown in one and forgotten in the
other. `AppModeContext` is the only thing that touches the setting, through the existing
`getSetting`/`setSetting` IPC.

### Subtraction, with one exception: room rename and delete

Every renderer change is subtraction — fewer nav items, fewer tabs, frozen filter sets, shorter
dropdowns. The main process, the IPC layer, the Task Queue, and the S4/S6/S7 write paths are
untouched. Hiding person delete needs no change to
[MatrixGrid.tsx](src/renderer/components/MatrixGrid.tsx): its handlers are optional props whose
affordances render only when passed, so `MatrixPage` withholds `onDeletePerson`.

**Rename and delete of rooms came back in CIE mode on 2026-11-03**, so a course teacher can fix a
typo in a course title and undo rooms created by mistake. They are gated per column by
`canRenameRoom` / `canDeleteRoom` in [app-mode.ts](src/shared/app-mode.ts), passed to
`MatrixGrid` as predicates:

- **Never on a category folder.** The CIE folder is itself a `cie` row, so it is a Matrix column;
  deleting it would remove the whole CIE Hazu. A category is a row whose `parent_id` is
  `root_hazu_id` (`categoryIdsOf`) — the same predicate `CreateRoomModal` uses. If the root id is
  unknown, no categories are known and CIE mode offers neither action.
- **Rename** — any course.
- **Delete** — only a course whose parent *is* a category, i.e. this year's flat courses
  (including one created moments ago and not yet synced). Courses filed into a year folder are
  the archive, and their parent is that folder, which has no row of its own.

The test does **not** use `class_id`: a new room normally gets its class id at creation
(room-completion), but not when Hazu's lookup fails, and a `class_id` test would then hide delete
on exactly the rooms it exists for. Complete mode is unchanged — both actions on every column.

The **Dashboard stays visible** in CIE mode. Matrix and Bulk Import render entirely from local
SQLite, and the Dashboard's Sync button is the app's only trigger — hiding it would have meant
*adding* a Sync control to the header, which is the wrong shape for this work.

### New CIE courses land flat, and that is correct

Room Creation in CIE mode locks the type to `cie` and leaves `findTargetId` alone, so courses land
directly in the CIE Hazu under root. Filing them into a year folder is deliberate housekeeping done
at the end of the school year. The live tree invites the opposite conclusion — this year's courses
sit flat while earlier years sit tidily in folders — but a creation path that wrote into a year
folder would be writing into the archive. See
[the S9 spec](docs/specs/2026-09-04-s9-cie-mode-design.md).

## Windows Delivery (S10)

CIE mode (S9) hides the Settings page, which left the shipped build with no way for its
target user — a course teacher on Windows, not technically advanced — to configure an API
key at all. S10 is the delivery path for that build: **one generic installer**, a first-run
setup gate that asks for the two values instead of baking them in, and auto-update so a
revoked key or a bug fix never requires walking someone through a manual reinstall.

**No artifact ever carries a secret.** The installer is the same file for every user, every
key, and every root — which is what makes publishing and auto-updating it safe rather than
carefully-safe. An earlier draft baked credentials into the build at build time; it was
replaced because a baked artifact cannot be published, cannot be revoked without rebuilding,
and strands a user whose database is lost. See the "Superseded design" section of
[the S10 spec](docs/specs/2026-09-22-s10-windows-delivery-design.md) before re-deriving it.

### Files

- [config-probe.ts](src/shared/config-probe.ts) — **pure core**, no IO: `classifyProbeResult`
  (the 401/404 taxonomy below) and `runConfigProbe`, the orchestrator the gate calls. Lives in
  `shared/` rather than `main/services/` because the renderer renders these outcomes directly —
  the same reason `app-mode.ts` (S9) lives there. Tested in
  [config-probe.test.ts](src/shared/config-probe.test.ts).
- [config-probe.service.ts](src/main/services/config-probe.service.ts) — **thin IO layer**:
  `validateApiConfig` builds the real HTTP call and hands it to the pure core.
- [SetupGate.tsx](src/renderer/components/SetupGate.tsx) — the first-run screen: two fields, a
  Connect button, and — only after a confirmed 200 — a "Load data now" button that runs the
  first sync before handing off to the normal shell.
- `src/main/ipc/index.ts` — the `API_VALIDATE_CONFIG` handler (read-only).
- [main/index.ts](src/main/index.ts) — the macOS-only `titleBarStyle` guard (below) and
  `initAutoUpdater`.
- `build` block of [package.json](package.json) — the NSIS installer configuration, the
  `artifactName`, and the `publish` target.
- [docs/handover/runbook.md](docs/handover/runbook.md) — issuing a key, revoking one, shipping a
  version, and the macOS-rebuild trap that follows a Windows build.
- [docs/handover/first-start.md](docs/handover/first-start.md) — the one-page sheet handed to the
  person receiving the app.

### The probe exists because nothing else in the app validates a key

Before S10, `isConfigured()` only checked that two strings were non-empty, and there was no 401
handling anywhere in the codebase — a mistyped key produced an app that looked configured and
failed on every call, with no Settings page to fix it from in CIE mode. The setup gate's Connect
button must therefore verify **before** saving, not after: saving first and failing later would
just move the dead end, not remove it.

### The 401/404 split, and why it needs its own read

`GET /read` answers **404 for an unknown id regardless of the key**, and **401 only for an id
that exists** (the same S7 measurement CLAUDE.md's Dead-Tag Pruning section cites). That
asymmetry is what lets `classifyProbeResult` tell the user **which of the two fields** to fix,
rather than a single "it didn't work" that sends them to the phone:

| Response | Meaning | Field blamed |
|---|---|---|
| 200 | both values good | none |
| 401 / 403 | the root id resolved; the key was rejected | `apiKey` |
| 404 | the root id was not found | `rootHazuId` |
| 500 | the key sent was empty | `apiKey` |
| network error | unreachable | none |

Do not collapse 401 and 404 into one error — that is the whole value of this design.

**`sendApiRequestRead` could not be reused for this.** It takes only an `id`; it reads the key
from module-level `currentConfig` via `getApiKey()`
([config.ts](src/main/services/hazu-api/config.ts)). Probing a *candidate* key through it would
mean calling `setApiConfig` first — which, on a failed probe, would leave a previously working
configuration overwritten by the bad one before the user ever sees an error. `validateApiConfig`
therefore takes its credentials as plain arguments and never touches `currentConfig` or
`settings`; a failed probe cannot damage a configuration that was already working. It also
re-derives the same auth-header rule `sendApiRequestRead` uses
(`token.length <= 20 ? { token } : { "x-api-key": token }` in
[api.ts](src/main/services/hazu-api/api.ts)) rather than restating it by hand, so a valid key of
either shape still probes correctly.

### The gate's reachability rule — the one deliberate hole in the CIE surface

S9's shape is subtraction only: CIE mode withholds the Settings page, and with it the ability to
change the API key. The setup gate hands that ability back, which is intentional — a revocable
per-user key is not workable without some way back in — but it is bounded on purpose:

- reachable when the app is unconfigured (`api_key` or `root_hazu_id` empty), in **either**
  mode, before the normal shell;
- reachable from a failed sync, via a **Check connection** action that reopens it, pre-filled;
- **never** a browsable page, never in the navigation, never reachable while a working
  configuration is already in place.

Get this wrong and a CIE-mode user can overwrite a good key with a bad one with no Settings page
to undo it from.

### The title bar is macOS-only, and that is deliberate

`src/main/index.ts` used to set `titleBarStyle: 'hiddenInset'` and `trafficLightPosition`
unconditionally — both exist only to inset the macOS traffic lights, and the renderer draws no
window controls of its own (only drag regions in `Header.tsx`, `Sidebar.tsx`, and
`global.css`). A non-default `titleBarStyle` hides the title bar on Windows too, which would
have shipped a window with no close, minimise, or maximise button, recoverable only via Alt+F4
or the taskbar — not by the person this build is for. Both options are now conditioned on
`process.platform === 'darwin'`; Windows gets its standard title bar
(checked in the Windows acceptance run below).

### Auto-update, and why it needs neither a token nor a signature

`electron-updater` with `provider: github`, checking on launch, downloading in the background,
and installing on quit — guarded by `app.isPackaged` so it neither runs nor throws in
development. `Theurrien/hazu_app_admin` is a **public** repository, which is what makes this
tokenless: there is no credential to leak from a public GitHub Actions log or a shared machine.
electron-builder already emits a `.blockmap` beside the installer, so updates transfer far less
than the full artifact. Windows signature verification is skipped because the app is unsigned
and no `publisherName` is configured — deliberately: an OV certificate does not clear
SmartScreen without a hardware token, and only the more expensive EV tier does, for a handful of
users. Because the updater fetches and launches the installer itself rather than the file
arriving through a browser download, SmartScreen does not reappear on any update after the
first install.

### Verified on Windows

The 8-step acceptance run in [the S10 spec](docs/specs/2026-09-22-s10-windows-delivery-design.md)
passed on a real Windows laptop on 2026-09-22 (v1.0.1): install, the setup gate in CIE mode, the
401 and 404 messages naming the right field, persistence across relaunch, key deactivation and
recovery, and one real self-update. Auto-update was confirmed again on Windows on 2026-11-25
(1.0.6 → 1.0.8). The updater still cannot be tested from macOS — the thing under test *is* the
Windows install path — so after any change to the updater, the `build`/`publish` block or the
installer, run the acceptance run again on Windows before calling it working.

## Testing the App

1. Run `npm run build`
2. Run `npm start`
3. Go to Settings → Enter API key and Root Hazu ID
4. Click "Sync Now" on Dashboard
5. View synced data in Rooms/Persons pages
6. Open the Matrix tab → edit an assignment cell (optimistic update; runs through the reliable role-write path — verified against group truth, reverts if the change isn't confirmed)
7. Missions → Mettre à jour → open a formation → open an apprentice
7b. **Acceptance (Urs):** pick three apprentices (one per formation). Open each in the app's
    apprentice panel and in the live 5-Enterprise synthesis page (Entreprise and CIE tabs) and
    compare every MPE and MPC slot status, the start date and the report per semester. Expected
    differences: no « Évalué par moi » in the app; the app shows only slots due to date (later ones
    as « en avance »); « à faire » in 5-Enterprise is `future` or `missing` in the app; retired slots
    leave the app's count
7c. Archive → archive the test class « Cui Test 2 » → check the Archive folder in Hazu (room and
    « Groupes de partage » inside a per-room folder, record tags) → Restaurer → compare parent, link,
    tags and children with before. Use a scratch userData copy, as in the Missions section.
7d. Archive → Personnes → archive the test student (scratch userData copy; confirm the modal shows
    the rooms and the sync date) → check Hazu: the profile sits in a per-person folder under
    Archive → Personnes (record tags on the folder), the student is in no role group, holds no class
    tag → Restaurer → profile back under its category, folder gone → Dashboard sync → the student is
    back, with no rooms.
7e. Outils → Changement de niveau (**scratch userData copy**, never the real DB): pick the test
    student in AFP, target CFC (then the other way) → Aperçu → check the boxes: copy « Boîte de
    guidance » and « Learning FSRS » ticked, delete « Navigation » unticked (tick it: the
    confirmation shows the count first), widget ticked → Appliquer → compare the profile's sections
    with the CFC v3 template (tags, descriptions, the student's own carnet tag intact, colour).
    Then read the **copied sections' ACL** before and after, for a person who is in two groups:
    the student is admin on « Learning FSRS », a role group without a share tag is detached (no row
    with its `groupId`), the person in two groups keeps the other group's row, owner groups are
    intact; a group at the wrong share role is reported « à ajuster à la main », not changed. After
    Appliquer, read the result shown in Outils (« Ignoré », « Notes »). Check that
    « copie incomplète » does not appear, and look at the copied sections' view. Missions shows the
    new level. Check that the Mandats descriptions read back equal to the template — if Hazu
    rewrites the HTML on save, the run reports « description non confirmée »: report it. Do one
    deliberate stop-and-re-run (cut the network after the first section, retry the task) and check
    it finishes the change. The unverified points listed under « Operator decisions » are what this
    run settles.
8. Go to Bulk Import → upload a CSV → try Room/Person/Assignment/Verify (writes run through the Task Queue panel).
   Verify: with a file missing one student, map a name column, choose the class → that student is
   listed as a leaver; misspell a name in the file → the row lands in « À vérifier », not on the
   leaver list; no class chosen → the list stays empty.
8b. Bulk Import → Contrôle (**scratch userData copy**, never the real DB: the fixes write to the live
   Hazu). Use an invented test file (`@example.invalid` addresses, invented names) with the test
   student. Map the columns → resolve one renamed class by hand → « Contrôler »; reload the tab with
   the same file → that class reads « enregistré ». Queue one « Manquant » fix on the test student
   and check the task succeeds and the line disappears. Also check: an « En trop » removal is listed
   **by name** in the confirmation; changing a filter never fixes hidden lines; a sync older than
   24 h warns, an incomplete one blocks step 3.
9. Go to Discrepancies → try "Heal all missing-tags" on a `missing-tag` row, then "Revoke access" on an `unknown` row (confirm the modal lists every grant, then verify against group truth — reverts to an error if not confirmed)
9b. On the same page, click "Check & prune missing rooms" (probes every unmatched class id live);
   confirm the modal, which lists the tags/persons/rooms to delete and any skipped ids with their
   reason; each confirmed person becomes one `pruneDeadTags` task, re-probed against Hazu before
   deletion and verified against a fresh profile read after
10. Click the padlock in the header to leave CIE mode (admin password), and again to return.
    Locked, confirm three nav items, CIE-only Matrix columns, a three-entry role dropdown, rename
    on course headers but not on the CIE folder, delete only on this year's flat courses, no person
    delete, and two Bulk Import tabs.

## Future Development

### Phase 2: Full UI
- Room detail pages with assigned persons
- Person detail pages with room assignments
- Search and filtering

### Phase 3: Change Tracking
- Local modifications logged to `change_log`
- Review pending changes before sync
- n8n webhook integration for pushing changes

> Excel/CSV import (persons, rooms, assignments) with validation preview is **implemented** —
> see the [Bulk Import](#bulk-import) section above.
