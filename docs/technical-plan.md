# micache — Technical Plan (v1)

> Implementation-oriented technical plan translating `docs/product-description.md` and `docs/ux-plan.md` into concrete architecture, data contracts, algorithms, providers, platform rules, testing, and delivery phases. Decisions recorded here come from the technical planning interview; items marked **verify against Expo SDK 58 docs** must be checked before coding.

---

## 1. Scope, principles, and locked decisions

### 1.1 Product/architecture principles

- **Local-first, serverless:** local SQLite is the source of truth; S3-compatible object storage is sync/backup; AI/TTS are direct-from-device with user-supplied credentials; no app backend/accounts.
- **Providers live in `src/providers/`:** `src/providers/ai/`, `src/providers/tts/`, `src/providers/s3/`, and future third-party integrations. UI/domain code depends on provider interfaces, not vendor specifics.
- **Entry content is pure; collections are filters; courses own study state.**
- **Phone, Galaxy Z Fold 6+ foldables, and tablets are explicit targets** with width-driven adaptive layouts and state-preserving resizing/folding.
- **Offline-safe:** capture queues, local study, and draft/edit state survive offline, restart, and fold/unfold; no silent data loss.

### 1.2 Locked technical decisions

| Area | Decision |
|---|---|
| Build/platform | Android-first, iOS parity in code; Expo development build from start; Galaxy Z Fold 6+ cover/unfolded + tablets + phones; EAS production builds later. |
| State stack | **Deferred:** custom stack using TanStack DB will be added later. Keep repositories/selectors behind a clean boundary; do not introduce a competing global state library now. Interim UI uses repository hooks + React local state/context; ephemeral session/capture state kept explicit. |
| Database | `expo-sqlite` + hand-written ordered SQL migrations + typed repositories; normalized core tables + JSON sub-documents; WAL + foreign keys; boundary validation (Zod-style). |
| Orientation/layout | Unlock orientation (`default`). Width classes: compact `<600dp`, medium `600–839dp`, expanded `≥840dp`; two-pane only when both panes fit (primary ≥320dp, secondary ≥280dp). |
| Navigation | Expo Router: four primary tabs (Home, Library, Courses, Settings) + global Capture modal + full-screen session modal; compact push navigation; medium/expanded master-detail shells preserving selected route/param. |
| S3 sync | Single conditional-write `manifest.json` + immutable per-record revision objects + content-addressed media; local outbox/`lastSyncedRev`; manual per-record conflicts; tombstones kept in v1. |
| AI architecture | Thin direct-fetch OpenAI-compatible adapter + persisted SQLite job queue + strict schema validation/repair; preprocessing locally; credentials in OS secure storage. |
| S3 client | Thin fetch-based S3 provider with SigV4 signing + `expo-file-system` transfers; conditional `If-Match` manifest writes; provider capability test. |
| FSRS/scheduling | Maintained FSRS wrapper (default retention 0.9); local-time cadence; snapshot sessions; natural finish completes slot; early End keeps session resumable/due; cycle = least-recently-reviewed round-robin. |
| Duplicate detection | Entry-type key field (default first required text field), NFKC/whitespace/Latin-case normalized exact match. |
| Filter semantics | Structured AST: tag all/any/none, field present, value equals/contains, NFKC case-insensitive substring text search; no fuzzy/segmentation v1. |
| Composite prompts/answers | Ordered prompt fields form one composite question (first primary, others supporting, no labels); missing optional prompt fields omitted; eligible if ≥1 prompt + ≥1 answer value; MCQ options are complete answer blocks; at most one `each` field per rule; first playable prompt field auto-plays only; field selection lives in rules. |
| Direction identity | Direction = unordered sets of prompt + answer field IDs; order/non-expanding mode changes preserve progress; adding/removing fields creates a new direction with old progress dormant; `each` uses per-value records; aggregate↔`each` keeps the other set dormant. |
| Collections management | Include rename/duplicate/delete; delete blocked while referenced by a non-ended course; include local in-collection search/sort as view-only preferences. |
| Video scope | Imported/attached media + inline playback; no in-app recording/trimming/transcoding; poster/placeholder thumbnail; ≤100 MB. |
| Audio clips | Non-destructive clip ranges `{ mediaId, startMs, endMs }` referencing content-addressed source recording; no native trim/ffmpeg. |
| Generated caches | TTS audio synced as content-addressed media by default; AI distractor batches session-local; AI capture drafts local until saved/discarded. |
| Stats | Again/wrong = missed; Hard/Good/Easy/correct = passed; accuracy = passed/answered; recent = mean last 10 sessions with answers; trend last 6; weak = active progress with lapses > 0 sorted lapses↓, stability↑, dueAt↑ (top 5); store all summaries/answer logs locally+synced indefinitely v1. |
| Import/export | CSV only in v1 (one entry type per CSV; UTF-8 BOM, RFC 4180, multi-values `;` with `\;` escape; media filename/hash or blank); JSON deferred. |
| Media pipeline | Images normalized max 2048px JPEG q0.85 (alpha PNG preserved), 320px thumbs, crop metadata, AI temp max 1536px q0.8; mono `.m4a` AAC ~64kbps, 5-min transcription chunks, 100MB recording cap; video as-is ≤100MB; `media/<sha256>` immutable; source media kept locally; download cache ~2GB; TTS cache ~200MB evictable. |
| Background execution | Foreground-driven sync/AI queues with automatic resume on open/foreground/connectivity; no headless background fetch/task manager v1; OS-scheduled local reminders only. |
| Notifications | Group same-due-timestamp course reminders into one local notification deep-linking Home/Today; reschedule on changes/foreground/timezone; contextual permission; denial degrades to in-app indicators. |
| Design system | Plain React Native `StyleSheet` + semantic theme tokens + in-repo accessible UI components; system fonts initially (verify Thai); WCAG 2.2 AA-style contrast/touch/dynamic-type/screen-reader/focus/reduced-motion baseline. |
| Testing/CI | `jest-expo` + React Native Testing Library + provider/repository contract tests + GitHub Actions (`npm ci`, `tsc --noEmit`, `expo lint`, `npm test`) + manual device/foldable QA matrix; E2E deferred. |
| Delivery sequence | Local-first phases 0–4 (foundation → collect/organize → study engine → AI/TTS → S3 sync/release polish). |

### 1.3 Documentation reconciliation needed

Some technical decisions narrow or refine the current product/UX/wireframe docs. Update those docs when convenient (or treat this section as the override until then):

- Import/export is **CSV-only in v1**; JSON export/import is deferred (product/UX/wireframes currently mention CSV/JSON).
- Collection rename/duplicate/delete and in-collection search/sort are now confirmed for v1.
- Video is attachment/playback only; no in-app capture/trim/transcode.
- TTS audio is synced as content-addressed media by default.
- Audio clips are non-destructive ranges referencing the source recording (wireframes mention extracted clips).
- Duplicate key field/filter AST semantics, stats/weak-item definitions, and FSRS/session completion semantics are recorded here.

---

## 2. Platform, build, and repository layout

### 2.1 Runtime/build baseline

- Expo SDK 58 / React Native 0.88 / React 19.3 / TypeScript strict; keep Expo Router typed routes and React Compiler experiment unless a compatibility issue appears.
- **Development build required:** use `expo run:android` / EAS development profile (verify exact SDK 58 docs before install/config). Expo Go is not the target runtime because of native modules and foldable window testing.
- **Android-first** development/testing; keep iOS-compatible APIs and smoke-test iOS simulator/device as features land. EAS production/preview profiles later.
- `app.json` changes to make during Phase 0: `orientation: "default"` (currently `"portrait"`), Android resizeable/adaptive support, plugin configuration for camera/mic/notifications/secure storage as modules are added (verify Expo docs for each module).
- Expected Expo modules (verify exact packages/SDK 58 compatibility before adding):
  - `expo-sqlite`
  - `expo-secure-store`
  - `expo-crypto`
  - `expo-camera`
  - `expo-image-picker`
  - `expo-audio`
  - `expo-file-system`
  - `expo-document-picker`
  - `expo-notifications`
  - `expo-video` + thumbnail extraction (e.g. `expo-video-thumbnails` or equivalent if available)
  - `expo-image` (already installed), `expo-router`, `react-native-safe-area-context`, `react-native-reanimated`
  - Optional if needed: `expo-screen-orientation` (only for specific temporary locks, not default), `expo-haptics`.
- Do not add a separate global state library; keep a TanStack DB integration seam in repositories/query hooks.

### 2.2 Suggested source layout

```
src/
  app/                      Expo Router routes (see §3)
  providers/
    ai/                     client, schemas, prompts, preprocessing, jobs
    s3/                     SigV4 fetch client, manifest/object/media operations
    tts/                    speech synthesis provider + cache keying
  db/
    migrations.ts           ordered SQL migrations
    schema.ts               SQL/schema constants & types
    repositories/           entryTypes, entries, collections, courses, progress,
                            sessions, capture, media, sync, settings
  domain/
    entries/                duplicate normalization, field validation
    collections/            filter AST evaluation, sort/search
    rules/                  rule validation, direction keys, multi-value modes
    srs/                    FSRS wrapper, progress lifecycle
    sessions/               queue generation, snapshot, completion, grading
    courses/                cadence/timezone, reminders, lifecycle
    stats/                  accuracy, trends, weak items
    importExport/           CSV serialize/parse/import mapping
    media/                  normalization, content hashing, clip ranges, cache policy
    sync/                   manifest diff/conflict resolution, outbox
    ids.ts                  UUID generation (expo-crypto)
  hooks/                    useLayoutClass, repository query hooks
  components/ui/            accessible shared primitives
  theme/tokens.ts           semantic colors/typography/spacing/radii/motion
  features/                 screen-specific composition (optional organization)
  test/                     fixtures, fake S3, test DB helpers
```

---

## 3. Navigation, layout classes, and responsive shell

### 3.1 Route map (Expo Router)

```
app/
  _layout.tsx                 providers, root stack, DB init/migrations, theme
  onboarding.tsx              first-launch only (routing flag in local settings)
  (tabs)/
    _layout.tsx               NativeTabs: Home, Library, Courses, Settings
    index.tsx                 Home (Collect-first + Today)
    library/
      index.tsx               Collections hub / All entries
      [collectionId].tsx      Collection detail
    courses/
      index.tsx               Courses list
      [courseId].tsx          Course detail
    settings/
      index.tsx               Settings hub
      connections.tsx         S3/AI connections + test
      tts.tsx                 TTS defaults
  capture/
    index.tsx                 Capture chooser sheet (Text / Photo / Audio)
    text.tsx
    photo.tsx
    audio.tsx
  inbox.tsx
  entry/[id].tsx
  entry-type/[id].tsx
  course/new.tsx
  quick-revise.tsx
  session/[sessionId].tsx     fullScreenModal; tabs/capture hidden
  sync.tsx
  conflicts.tsx
  import.tsx
  export.tsx
```

- Global `+ Capture` action on primary tabs opens `/capture` modal; sessions/camera/AI processing hide capture.
- Compact navigation pushes detail routes normally. Medium/expanded library/courses/collections use a master-detail shell; selection is reflected in the route/param so deep links and fold/unfold preserve the selected item.
- `micache://` deep links and typed routes enabled; session full-screen modal hides tabs/capture; exit confirmation preserves answered progress.
- Verify Expo Router SDK 58 master-detail/layout options before implementing; fallback is a layout component rendering list + detail state within a route while keeping route params as source of truth for deep links.

### 3.2 Window classes and foldables

```ts
// src/hooks/useLayoutClass.ts
export type LayoutClass = 'compact' | 'medium' | 'expanded';
export function getLayoutClass(width: number): LayoutClass {
  if (width < 600) return 'compact';
  if (width < 840) return 'medium';
  return 'expanded';
}
```

- `useWindowDimensions()` + safe-area insets; no device-model branching.
- **Compact:** single-column phone/cover hierarchy; capture first, Today below; session centered.
- **Medium:** unfolded Z Fold / portrait tablet; two-pane only when primary ≥320dp and secondary ≥280dp after padding/gap; otherwise single-column with wider max-width. Study session stays centered (max ~560–620dp).
- **Expanded:** tablet landscape two-pane + wider max-width.
- **Continuity:** fold/unfold, rotation, multi-window resize are window-size changes. Preserve route/back stack, scroll, form values/focus, open sheet/dialog, capture selections/processing state, and session state (question, reveal/answer, timer, undo, answered progress). Do not reload. Sheets adapt/reposition or become centered dialogs.
- Half-folded/Flex Mode = constrained responsive window in v1; dedicated dual-half layouts deferred.
- Android configuration changes should not recreate the React root/state (verify Expo/Android config behavior); keep navigation and stores outside remounted subtrees; test on Z Fold 6+ cover/unfolded or resizable emulator.
- `orientation: "default"`; phone landscape is responsive but not a separate design pass.

---

## 4. Local data layer

### 4.1 SQLite setup

- `expo-sqlite`; open app database in document directory; WAL mode; `PRAGMA foreign_keys = ON`; transactions for multi-table mutations.
- Migration runner: ordered array of SQL migrations, tracked in `schema_migrations(version INTEGER PRIMARY KEY, applied_at INTEGER)`. Migrations are append-only; never edit shipped migrations.
- All IDs are UUIDs (`expo-crypto` randomUUID or equivalent) stored as TEXT. Timestamps are integer epoch milliseconds.
- Every syncable record carries `created_at`, `updated_at`, `rev` (integer, incremented on every local write), and `deleted` (0/1 tombstone). Repositories write an outbox entry in the same transaction as the record mutation.
- External JSON (AI responses, sync records, import rows, persisted rule/filter configs) is validated with a schema library (e.g. Zod) at boundaries; invalid data is rejected with clear errors.

### 4.2 Core tables (v1 draft)

```sql
-- sync metadata
CREATE TABLE schema_migrations (version INTEGER PRIMARY KEY, applied_at INTEGER NOT NULL);
CREATE TABLE sync_state (key TEXT PRIMARY KEY, value TEXT NOT NULL);
-- keys: manifest_etag, manifest_rev, last_sync_at, last_error, device_id

CREATE TABLE sync_outbox (
  entity TEXT NOT NULL,          -- entry | entry_type | collection | course | progress | ...
  entity_id TEXT NOT NULL,
  rev INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  deleted INTEGER NOT NULL DEFAULT 0,
  PRIMARY KEY (entity, entity_id)
);

-- entry types & fields
CREATE TABLE entry_types (
  id TEXT PRIMARY KEY, name TEXT NOT NULL,
  created_at INTEGER NOT NULL, updated_at INTEGER NOT NULL,
  rev INTEGER NOT NULL DEFAULT 1, deleted INTEGER NOT NULL DEFAULT 0
);
CREATE TABLE entry_type_fields (
  id TEXT PRIMARY KEY, entry_type_id TEXT NOT NULL REFERENCES entry_types(id) ON DELETE CASCADE,
  label TEXT NOT NULL, kind TEXT NOT NULL,        -- text|longText|audio|image|video
  required INTEGER NOT NULL DEFAULT 0,
  speakable INTEGER NOT NULL DEFAULT 0, language TEXT, voice TEXT,
  is_key INTEGER NOT NULL DEFAULT 0,              -- duplicate key field
  position INTEGER NOT NULL
);

-- entries + normalized values for filtering/search
CREATE TABLE entries (
  id TEXT PRIMARY KEY, entry_type_id TEXT NOT NULL REFERENCES entry_types(id),
  created_at INTEGER NOT NULL, updated_at INTEGER NOT NULL,
  rev INTEGER NOT NULL DEFAULT 1, deleted INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX idx_entries_type ON entries(entry_type_id);

CREATE TABLE entry_values (
  entry_id TEXT NOT NULL REFERENCES entries(id) ON DELETE CASCADE,
  field_id TEXT NOT NULL, value_index INTEGER NOT NULL,
  kind TEXT NOT NULL,
  text_value TEXT,             -- normalized/searchable text for text/longText
  media_id TEXT,               -- sha256 for audio/image/video
  crop_json TEXT,              -- normalized x/y/w/h for image crops
  start_ms INTEGER, end_ms INTEGER, duration_ms INTEGER, -- audio/video metadata
  PRIMARY KEY (entry_id, field_id, value_index)
);
CREATE INDEX idx_values_field_text ON entry_values(field_id, text_value);
CREATE INDEX idx_values_media ON entry_values(media_id);

CREATE TABLE tags (name TEXT PRIMARY KEY); -- normalized display key
CREATE TABLE entry_tags (
  entry_id TEXT NOT NULL REFERENCES entries(id) ON DELETE CASCADE,
  tag TEXT NOT NULL REFERENCES tags(name),
  PRIMARY KEY (entry_id, tag)
);
CREATE INDEX idx_entry_tags_tag ON entry_tags(tag);

-- collections (saved filters)
CREATE TABLE collections (
  id TEXT PRIMARY KEY, name TEXT NOT NULL, entry_type_id TEXT NOT NULL,
  filter_json TEXT NOT NULL,
  created_at INTEGER NOT NULL, updated_at INTEGER NOT NULL,
  rev INTEGER NOT NULL DEFAULT 1, deleted INTEGER NOT NULL DEFAULT 0
);

-- courses + progress/history
CREATE TABLE courses (
  id TEXT PRIMARY KEY, name TEXT NOT NULL, collection_id TEXT,
  config_json TEXT NOT NULL,     -- extraFilter, rules, strategy, cadence, time budget, end
  paused INTEGER NOT NULL DEFAULT 0, ended_at INTEGER,
  created_at INTEGER NOT NULL, updated_at INTEGER NOT NULL,
  rev INTEGER NOT NULL DEFAULT 1, deleted INTEGER NOT NULL DEFAULT 0
);
CREATE TABLE progress_records (
  course_id TEXT NOT NULL, entry_id TEXT NOT NULL,
  direction_key TEXT NOT NULL, value_index INTEGER, -- null unless each
  stability REAL, difficulty REAL, due_at INTEGER,
  reps INTEGER NOT NULL DEFAULT 0, lapses INTEGER NOT NULL DEFAULT 0,
  last_reviewed_at INTEGER, updated_at INTEGER NOT NULL,
  rev INTEGER NOT NULL DEFAULT 1, deleted INTEGER NOT NULL DEFAULT 0,
  PRIMARY KEY (course_id, entry_id, direction_key, COALESCE(value_index, -1))
);
CREATE TABLE session_history (
  id TEXT PRIMARY KEY, course_id TEXT, kind TEXT NOT NULL, -- course|quick|boost
  started_at INTEGER NOT NULL, completed_at INTEGER,
  accuracy REAL, answered INTEGER NOT NULL DEFAULT 0,
  time_ms INTEGER, missed_json TEXT, summary_json TEXT,
  updated_at INTEGER NOT NULL, rev INTEGER NOT NULL DEFAULT 1, deleted INTEGER NOT NULL DEFAULT 0
);
CREATE TABLE answer_logs (
  id TEXT PRIMARY KEY, session_id TEXT NOT NULL, course_id TEXT,
  entry_id TEXT, direction_key TEXT, value_index INTEGER,
  modality TEXT NOT NULL, grade TEXT, correct INTEGER,
  answered_at INTEGER NOT NULL, updated_at INTEGER NOT NULL,
  rev INTEGER NOT NULL DEFAULT 1, deleted INTEGER NOT NULL DEFAULT 0
);

-- capture jobs/drafts + media + settings
CREATE TABLE capture_jobs (
  id TEXT PRIMARY KEY, kind TEXT NOT NULL,       -- photo|audio
  state TEXT NOT NULL,                           -- queued|processing|ready|failed
  media_id TEXT, target_json TEXT, result_json TEXT, error TEXT,
  attempts INTEGER NOT NULL DEFAULT 0,
  created_at INTEGER NOT NULL, updated_at INTEGER NOT NULL,
  rev INTEGER NOT NULL DEFAULT 1, deleted INTEGER NOT NULL DEFAULT 0
);
CREATE TABLE capture_drafts (
  id TEXT PRIMARY KEY, job_id TEXT, entry_type_id TEXT,
  values_json TEXT NOT NULL, tags_json TEXT, selected INTEGER NOT NULL DEFAULT 1,
  status TEXT NOT NULL, created_at INTEGER NOT NULL, updated_at INTEGER NOT NULL,
  rev INTEGER NOT NULL DEFAULT 1, deleted INTEGER NOT NULL DEFAULT 0
);
CREATE TABLE media (
  hash TEXT PRIMARY KEY, mime TEXT NOT NULL, kind TEXT NOT NULL,
  size_bytes INTEGER, width INTEGER, height INTEGER, duration_ms INTEGER,
  source TEXT,                                    -- local|capture|tts|import
  created_at INTEGER NOT NULL, updated_at INTEGER NOT NULL,
  rev INTEGER NOT NULL DEFAULT 1, deleted INTEGER NOT NULL DEFAULT 0
);
CREATE TABLE settings (key TEXT PRIMARY KEY, value_json TEXT NOT NULL, updated_at INTEGER NOT NULL);
CREATE TABLE sync_conflicts (
  id TEXT PRIMARY KEY, entity TEXT NOT NULL, entity_id TEXT NOT NULL,
  local_json TEXT, remote_json TEXT, detected_at INTEGER NOT NULL,
  resolved INTEGER NOT NULL DEFAULT 0, resolution TEXT
);
```

- Sync records serialize entities (entry types with fields, entries with values/tags, collections, courses config, progress, history/answer logs, media metadata, drafts/jobs as needed) from these tables; local SQL normalization does not dictate S3 record JSON shape.
- Repositories expose typed CRUD/queries; every write updates `rev`/`updated_at` and `sync_outbox` transactionally.
- Interim reactivity: repository change-event/version counters + hooks; **future TanStack DB integration** will sit behind repository/query hooks (do not leak SQLite row shapes into UI components).

---

## 5. Domain rules and algorithms

### 5.1 Entry types, fields, schema guardrails

- Stable field IDs; labels editable; kinds `text|longText|audio|image|video`; required/speakable/language/voice/is_key/position.
- Schema guardrails as product spec: optional fields anytime; required field blocked when type has entries; promote optional→required only when every entry has ≥1 value; field removal warns/deletes values and blocks or updates rules referencing it; kind change blocked when values exist; no entry-type versioning.
- Starter templates defined as seed builders (language vocabulary, sentence, Q&A, image-only, blank) — exact labels/kinds in a constants module; template application creates a new type.

### 5.2 Duplicate detection

- Entry type has one optional key field (`is_key`), defaulting to first required `text`/`longText` field.
- Normalize with Unicode NFKC, trim/collapse whitespace, lowercase Latin; do not strip Thai diacritics.
- Compare normalized values exactly against all values of that key field in entries of the same type (excluding self, excluding deleted).
- Warning shows matching entries; Open existing / Add anyway / Cancel; never blocks save.

### 5.3 Collection filter AST and management

- Stored as `{ all: Condition[] }` or similar structured AST; v1 conditions:
  - `tagAll`, `tagAny`, `tagNone`
  - `fieldPresent`
  - `fieldValueEquals`
  - `fieldContains`
  - `textSearch`
- Evaluation: entry type fixed; tags compared normalized; field presence = ≥1 value; equals = normalized exact; contains/textSearch = NFKC case-insensitive substring over text/longText values and tags. No fuzzy/tokenized/Thai segmentation v1.
- Evaluate in SQLite/JS over candidate entries; indexes on type/tags/field text support typical personal library sizes; optimize with FTS only if needed later.
- Collections are saved filters only (no manual membership; explicit-ID condition deferred).
- Collection management: rename safe; duplicate copies filter only; delete blocked if a non-ended course references it; deleting removes only saved filter, never entries. In-collection search/sort are local view-only preferences (not saved in filter); sort options Recent/Edited, Alphabetical by key field, Entry type order.

### 5.4 FSRS, progress, and grading

- Wrap maintained FSRS implementation (e.g. `ts-fsrs` — verify version/API/RN compatibility in Phase 0 spike) in `src/domain/srs/`.
- Default parameters/desired retention `0.9`; flashcard grades map `Again/Hard/Good/Easy`; MCQ correct → Good, wrong → Again; quick cram writes no SRS state.
- Progress record key: `courseId × entryId × directionKey` (+ `valueIndex` when rule mode is `each`). Store stability, difficulty, dueAt, reps, lapses, lastReviewedAt, updatedAt/rev.
- Removing a rule/direction hides but does not delete progress records; if re-added, existing state resumes. Ending a course keeps history/stats; course deletion (if added later) removes its progress/history.

### 5.4b Composite prompts, multi-field answers, and direction identity

- **Rule field lists:** each rule stores ordered `prompt: [{fieldId, multi}]` and `answer: [{fieldId, multi}]`. Field selection/reordering is configured inside the rule (course rules saved; quick study reuses builder/remembered rule; no separate per-session field override).
- **Composite prompt rendering:** all prompt fields with values render together as one question in configured order. The first prompt field is **primary** (large/prominent styling); subsequent prompt fields are **supporting** (smaller/muted). No field labels in session. Rendering by field kind: text/longText wraps, speakable text includes TTS button, audio includes play/replay range control, image/video includes media preview/player. Rule-builder preview uses the exact same renderer.
- **Missing field values:** if a prompt field has no values, omit it (no placeholder). Eligibility requires **at least one prompt field with a value and at least one answer field with a value**; skip question/entry if either side has no values. Optional UI hint may note when many entries lack a selected optional prompt field.
- **Composite answers:** answer fields render in order (first primary, later supporting) on flashcard backs. In multiple choice, each option is the **complete rendered answer block** for an entry (short fields may share a line like `น้ำ — water / liquid`; long/media fields wrap/thumbnail/play buttons; media/long options single-column). Distractors are complete answer blocks from other entries of the same type using the same answer field config/multi modes; dedupe rendered blocks, exclude correct entry, shuffle options. AI distractor batch schema operates on these answer blocks.
- **`each` with multiple fields:** validation allows **at most one field using `each` per rule** (clear error if >1). That field expands into one question per value while other prompt/answer fields render normally/supporting. Progress record uses single `valueIndex` for the expanding field. Multiple-`each` cross-product expansion deferred.
- **Playback:** auto-play at most **one** prompt field per card — the first playable prompt field in configured order that has a value (audio field with recorded clip → range playback; speakable text → TTS; recorded audio preferred where relevant). Other prompt fields and all answer-side media/TTS controls are manual with visible play/replay controls.
- **Direction identity:** `directionKey` = canonical encoding of the unordered sets of prompt field IDs and answer field IDs (e.g. `sorted(promptFieldIds).join('+') + '->' + sorted(answerFieldIds).join('+')`). Prompt/answer order and switching among `combine/first/random` (non-expanding modes) preserve progress for that direction. Adding/removing any prompt/answer field creates a new direction; old progress records remain dormant and resume if the same field set returns. Rule name/quota/modality/new-item cap/distractors do not affect direction. For `each`, records add the `valueIndex` dimension; switching between aggregate modes and `each` keeps the other set dormant without migration (switching back restores it).
- **Eligibility/selection:** session generation and preview skip entries with no usable prompt or answer values under the rule; composite prompt fields do not multiply progress records unless `each` is used.

### 5.5 Courses, cadence, session generation

- **Cadence/timezone:** evaluate in device local timezone. Slot becomes due at reminder time if configured, otherwise local-day start (00:00). Missed slots do not stack. Reminder/timezone changes recompute future slots without rewriting history.
- **Session snapshot:** at session start, generate and persist the queue snapshot (items, rules, modality, multi-value modes, distractor batch, time budget). Edits/deletions mid-session do not mutate the active queue; deleted entries are skipped. Rule edits apply next session.
- **Generation algorithm (SRS default):**
  1. For each rule, compute eligible due progress records for its direction (and value index if `each`) in the course's filtered collection; eligibility requires at least one prompt field value and one answer field value (missing optional prompt fields are omitted); order due items deterministically (e.g. dueAt asc, stable ID tie-break).
  2. Fill quota with due reviews first.
  3. Fill remaining quota with unseen entries matching collection/filter up to the rule's new-item cap (default 5), stable selection (e.g. collection order/createdAt, random option only if explicitly selected).
  4. If insufficient items, session is shorter (no in-session repeats). Due reviews beyond quota remain due.
  5. Interleave rules in rule order or round-robin (define one: rule-order blocks are simplest; interleaving by rule round-robin if desired — pick rule-order for predictability and test it).
- **Completion:** scheduled slot completes when session reaches natural summary (all queued items answered, or time budget expires after current question, including shortened sessions due to insufficient items/new caps). Explicit **End session** keeps answered progress and leaves session resumable/due (resume prompt), not complete.
- **Cycle/random strategy:** round-robin/least-recently-reviewed ordering with stable tie-break, respecting quotas; new-item cap still limits first-time entries. Deterministic seed hook for tests.
- **Time budget:** end cleanly after current question when timer reaches 0; no new questions; summary notes reason.
- **Boosts:** due items only, no new items, write answers back to course SRS, never touch scheduled slot or new-item slots.

### 5.6 Stats and history

- Per-answer outcome: flashcard `Again` = missed; `Hard/Good/Easy` = passed; MCQ wrong = missed; correct = passed.
- Session accuracy = passed / answered (no answers → 0/—).
- Recent accuracy = mean of per-session accuracy over last 10 completed sessions with ≥1 answer; trend bars = last 6 sessions.
- Weak items = active course progress records with `lapses > 0` sorted by `lapses DESC, stability ASC, dueAt ASC`, top 5, tappable to entry detail.
- Store all session summaries and per-answer logs locally + synced; retain indefinitely v1; future clear-history/pruning.

### 5.7 CSV import/export (v1 only)

- **Export scope:** one entry type per CSV; UTF-8 with BOM; RFC 4180 quoting; columns `entry_type`, `tags`, then one column per field label (if duplicate labels exist, disambiguate deterministically; consider enforcing unique labels or appending field ID).
- Multi-values separated by `;`; literal `;`/`\` escaped as `\;` / `\\`; media cells store filename/hash reference or blank; no binary bytes embedded. No credentials/settings/courses/progress.
- **Import:** choose file → choose/create entry type → map columns to fields (required mapping validated) → preview valid/skipped/duplicate rows (per-row skip/import-anyway where applicable) → confirm → result report. Import creates new local IDs; does not mutate existing entries; preview/validation local. Cancel leaves library unchanged.
- JSON import/export deferred post-v1.

### 5.8 Media and non-destructive audio clips

- Media blobs live at app document `media/<sha256>.<ext>`; content-addressed, immutable; DB `media` table stores mime/kind/size/dimensions/duration/source. Sync blob path `media/<sha256>` (no extension required or metadata in record).
- Images: normalize to JPEG max edge 2048px q0.85; preserve PNG if alpha needed; 320px thumbnail local cache (regenerable, not synced); crops stored as normalized `x/y/w/h` metadata referencing source media; AI uploads use separate temp copy max edge 1536px q0.8, deleted after use.
- Audio: mono `.m4a` AAC ~64kbps; long files chunked ~5 minutes for transcription; recording cap ~100MB (warn/block). Clips are non-destructive ranges `{ mediaId, startMs, endMs }`; playback seeks range/loop preview; trim/split/merge update ranges; source recording kept/synced once.
- Video: imported/picked original as-is (no transcode/trim) ≤100MB; poster thumbnail generated via system/video thumbnail API or placeholder fallback; inline playback.
- Cache/eviction: source media referenced by entries stays local (not auto-evicted); remote media download LRU cap ~2GB; TTS synced cache evictable cap ~200MB; thumbnails regenerable. Clearing local TTS cache does not delete synced blobs (next play fetches or regenerates).

### 5.9 AI and TTS provider contracts

- All third-party integrations in `src/providers/`:
  - `src/providers/ai/`: `client.ts` (direct `fetch` to OpenAI-compatible base URL + auth + timeout/retry/error mapping), `schemas.ts`, `prompts/`, `preprocessing.ts`, `jobs.ts` (queue helpers).
  - `src/providers/tts/`: synthesis call + cache-key computation.
  - `src/providers/s3/`: S3 client (see §5.10).
- **AI tasks/schemas (draft, strict JSON + Zod validation):**
  - `PhotoExtraction`: detected regions (normalized boxes), OCR text, suggested entries mapped to entry type fields, optional crop/full-photo choice.
  - `AudioDrafts`: timestamped transcript segments → suggested entries with start/end ranges and text fields.
  - `DistractorBatch`: per-question distractor sets for selected session items (operating on complete answer blocks rendered from the rule's answer fields/multi modes); fallback library random on failure.
  - `TtsRequest`: text, language, voice, model; cache key `hash(text|language|voice|providerModel)`.
- Prompt context is minimal: relevant media/crop/audio clip, entry type field names/kinds/descriptions, collection description/topic, selected session items for distractors; never whole library. Validate/repair malformed JSON once, then fail explicitly with Retry/Fallback.
- Persisted `capture_jobs` queue states `queued → processing → ready | failed` with attempts/error; auto-resume on app open/foreground/connectivity; cancel/retry; drafts saved locally until user confirms. AI distractor batches are prepared once at session start and stored in the session snapshot/cache locally; discarded at session end; never called mid-question.
- Preprocessing locally: images resize/compress before upload; audio compress/chunk; timeouts/retries/backoff per task; redact secrets from logs; API keys in `expo-secure-store`, never synced/exported/logged.
- TTS cache audio is content-addressed media and synced by default (key includes voice/model/provider); clearing local cache doesn't delete S3 copy.

### 5.10 S3 sync protocol

Object layout under configured prefix (e.g. `micache/`):

```
manifest.json
records/entry_types/<id>/<rev>.json
records/entries/<id>/<rev>.json
records/collections/<id>/<rev>.json
records/courses/<id>/<rev>.json
records/progress/<courseId>/<recordKey>/<rev>.json
records/sessions/<id>/<rev>.json
records/answer_logs/<id>/<rev>.json
records/capture_drafts/<id>/<rev>.json
records/media/<hash>/<rev>.json
media/<sha256>
```

- **Manifest schema (conceptual):** `{ schemaVersion, manifestRev, updatedAt, records: [{ entity, id, rev, updatedAt, deleted, key }] }`; record index small metadata; manifest is the only shared mutable object.
- **Local sync tables:** `sync_state` (manifestETag/rev, lastSyncAt, deviceId), `sync_outbox` (dirty records/pending media), `sync_conflicts`.
- **Sync loop:**
  1. Fetch remote manifest with ETag; compare to local last manifest rev.
  2. Pull changed record objects (remote rev/updatedAt differs from lastSyncedRev); for each, if local dirty and remote `rev != lastSyncedRev` → conflict (store local+remote, mark pending); if local clean → apply remote in transaction and update `lastSyncedRev`; if local dirty and remote unchanged → keep local dirty.
  3. Push: upload pending media blobs (`media/<sha256>`) first; upload immutable new record revision objects for dirty non-conflicted records; update local lastSyncedRev.
  4. Conditionally PUT new manifest with `If-Match` old ETag; on 412 re-fetch manifest and retry loop. Conflict detection does not rely on clocks; `updatedAt` is display/tie-break only.
  5. Conflicts stay pending (local dirty not overwritten) until user resolves Keep local/Keep remote/Keep both; resolution writes resolved new revision(s) and updates manifest. Keep both creates new UUID record for duplicable content (entry/entry type/collection/course config); progress/state records offer local/remote only.
- **Initial sync:** download remote manifest/records; merge local unsynced records as new dirty records; same-ID collisions enter conflict flow; media downloads on demand; decide Home empty/populated after sync.
- **Tombstones:** deleted records remain in manifest/index (small metadata) v1; pruning/compaction deferred.
- **Triggers:** app foreground/open + debounced after local edits + manual Sync now; no headless background sync v1. Provider capability test verifies conditional PUT (`If-Match`) and read/write; error states mapped (auth/network/conflict/capability).
- **Media sync:** content-addressed blobs uploaded once; downloaded on demand; local cache/eviction rules in §5.8; TTS cache included.

---

## 6. UI design system, accessibility, notifications

### 6.1 Design system

- Plain React Native `StyleSheet`; `src/theme/tokens.ts` semantic light/dark tokens: background/surface/text/muted/border/primary/success/warning/danger/focus, spacing, radii, typography scale, motion durations.
- `src/components/ui/` primitives: Button, IconButton, Chip/Tag, Card, Banner, Sheet/Dialog, Input, Stepper, SegmentedControl, ListRow, EmptyState, Toast, etc. Use `@expo/ui`/native pickers where they fit SDK 58; custom components otherwise.
- System fonts initially; verify Thai script rendering across Android/iOS/foldables; add bundled Thai-capable font via `expo-font` only if needed.
- Accessibility baseline: WCAG 2.2 AA-style contrast (≥4.5:1 text, ≥3:1 UI), 44×44pt touch targets, dynamic type/large text, screen-reader roles/labels/live regions, visible focus rings, color-independent status icons/text, reduced motion via `AccessibilityInfo`; test TalkBack/VoiceOver.

### 6.2 Local notifications

- `expo-notifications` local scheduling; grouped one notification per due timestamp (multiple courses same time → summary listing names, deep-link Home/Today); distinct reminder times separate.
- Reschedule/cancel on course create/edit/pause/resume/end, completion, timezone/date change, foreground; contextual permission prompt; denial degrades to in-app indicators.
- Only OS-scheduled reminders; no headless background fetch/AI/sync v1.

---

## 7. Testing, tooling, and CI

- `jest-expo` + React Native Testing Library; pure TS domain/provider tests under Jest.
- Unit test areas: filter AST, duplicate normalization, FSRS wrapper/session generation, cadence/timezone/completion, CSV parse/serialize, sync conflict/diff, AI schema validation/repair, media policy.
- Repository tests with temporary SQLite/in-memory DB; provider contract tests with mocked `fetch`; fake in-memory S3 provider for sync loop tests (including 412 retry/conflict/keep-both/tombstones/media).
- Component/hook tests: capture validation/duplicate/outside notice, rule builder validation, session grading/undo/exit, conflict review, onboarding.
- CI (GitHub Actions): `npm ci`, `npx tsc --noEmit`, `npx expo lint`, `npm test` on pushes/PRs. No E2E gate for first slice; Maestro later after core flows stabilize.
- Manual QA matrix: Android/iOS phones, Galaxy Z Fold 6+ cover/unfolded (or resizable emulator), tablets, large text, rotation, multi-window, offline/queued/conflict recovery, permission denials, S3 provider test.

---

## 8. Security and privacy

- API keys and S3 credentials in OS secure storage (`expo-secure-store`), never synced/exported/logged; settings UI shows masked values; no secrets in error reports.
- S3 bucket guidance: private bucket, TLS, server-side encryption, least-privilege credentials (list/get/put under prefix); test connection validates read/write/conditional PUT capability.
- AI calls direct from device with minimal necessary context; no whole-library upload; preprocessing/compression reduces payloads; user can operate fully without AI/S3.
- Local database unencrypted v1 (client-side E2E encryption deferred; sync payload envelopes kept encryption-ready); sensitive media/credentials remain device-local except explicitly synced content.

---

## 9. Implementation phases and first vertical slice

### Phase 0 — Foundation
- Expo development build setup; `app.json` orientation `default`; install/verify required Expo modules per SDK 58 docs; `src/providers/` skeleton (`ai`, `s3`, `tts`).
- SQLite migration runner + core schema/repositories; UUIDs/timestamps/rev/outbox; Zod boundary validation.
- Theme tokens + UI primitives; Expo Router route shell (tabs/capture/session/onboarding routes) + `useLayoutClass`; test/CI setup + canonical fixtures.
- **Spikes:** S3 SigV4/fetch/conditional PUT against provider; FSRS library compatibility; audio range playback; notifications scheduling; file-system media transfer; Expo Router master-detail options.
- **Exit:** app boots in dev build, migrations run, route shell navigates, CI green.

### Phase 1 — Local collect & organize (first usable slice)
- Onboarding templates/blank type; entry type manager/builder + guardrails; entries CRUD + direct edit + multi-value fields/tags/media picker.
- Collections hub/detail/filter builder/search/sort/management with live preview; text capture + duplicate warning + saved-outside notice; entry types; CSV export/import (v1).
- Settings local shell; responsive/foldable layouts for these screens; Home populated/empty states + Today empty/hints.
- **Exit:** user can capture text entries, organize with filters, edit entries, export/import CSV on a phone/tablet/foldable; tests/CI green.

### Phase 2 — Study engine
- FSRS wrapper/progress lifecycle; rule builder/validation; quick revision; session player (flashcard/MC, media/long layouts, undo, exit/time-budget/early summaries, resume); summaries/history/stats/weak items.
- Courses list/detail/boost/cadence/notifications/cycle strategy; course-scoped progress; foldable/tablet centered session layouts.
- **Exit:** local study loop works end-to-end offline with SRS, courses, summaries, reminders.

### Phase 3 — AI capture & TTS
- AI provider adapter/schemas/job queue/preprocessing/retry/fallback; photo capture start/permissions/processing/regions/draft review; audio record/import/permissions/transcription/drafts/non-destructive trim; Capture Inbox/offline queue.
- AI distractor batches; TTS settings/playback/cache + synced TTS media; contextual setup/failure states; secure storage.
- **Exit:** capture enrichment and TTS work with a configured provider; offline queues resume; fallbacks tested with mocks/real provider.

### Phase 4 — S3 sync & release polish
- S3 provider (SigV4 fetch + file transfers), manifest/record/media sync, outbox/conflicts/keep-both/apply-all, sync screen/states, initial sync, foreground triggers.
- Full accessibility/large text/foldable cover+unfolded/tablet portrait QA; S3 provider compatibility; release/EAS build config; performance/cost/storage budgets check.
- **Exit:** multi-device sync/conflict flow works on real bucket/devices; release candidate checklist passes.

### Open verification items (resolve in Phase 0 spikes, not blocking planning)
- Expo SDK 58 exact APIs/config plugins for SQLite, secure store, camera, image picker, audio, file system, document picker, notifications, video/thumbnails.
- `ts-fsrs` (or equivalent) compatibility with RN/TS strict and desired parameters.
- `aws4fetch`/SigV4 + `expo-file-system` upload/download/conditional PUT behavior against chosen S3-compatible provider (AWS S3/R2/MinIO).
- Non-destructive audio range playback/seek precision and waveform generation approach with `expo-audio`/native modules.
- Expo Router SDK 58 master-detail/two-pane layout capabilities and Android configuration-change state preservation on foldables.
- Confirm CSV export field-label disambiguation when duplicate labels exist (or enforce unique field labels in entry types).
