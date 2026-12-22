# Wireframe Review — Golden Paths + Pass 2 + Pass 3 + Pass 4

Companion to `docs/wireframes/` (overview page `index.html`) and `docs/ux-plan.md`.

## 1. What was reviewed

The wireframe board is split into pages for navigation. Every content page shows **phone mobile views first**, followed by matching **tablet landscape adaptive views** underneath (tablet portrait fallback is covered on the Accessibility page).

- **Overview** — `index.html`
- **Home & first open** — `home.html`: H0–H10 + TH1–TH3
  - H0 Welcome first open; H1 empty Home after onboarding; H2 populated Home; H3 first-entry contextual hints; H4 entries exist / no collections or courses; H5 all caught up; H6 multiple due courses; H7 resume interrupted session; H8 offline with queued captures; H9 sync conflict/error banner; H10 first-launch routing logic
  - TH1 populated tablet Home; TH2 empty first-landing tablet Home; TH3 tablet conflict/offline banner spanning panes
- **Golden flows**:
  - `flow-1-collect.html` — F1.1–F1.7 + T1, T1b (adds capture target empty/no recent, text duplicate warning, saved-outside notice)
  - `flow-2-photo-inbox.html` — F2.0a–F2.3 + T2, T2b (adds photo capture start, permission denied, processing/offline/failure)
  - `flow-3-quick-revision.html` — F3.1–F3.4 + T6
  - `flow-4-courses-session.html` — F4.1–F4.6 + T4, T5
  - `flow-5-sync-conflicts.html` — F5.1–F5.3 + T7
- **Revision setup** — `revision-setup.html`: R1–R6 + RT1–RT3
  - Multiple rule cards + add/reorder/duplicate/delete; ordered field picker; validation error callouts; empty quick-revise collection; Save-as-course prefilled plan
- **Session states** — `session-states.html`: X1–X7 + XT1–XT4
  - Exit confirmation; time-budget end summary; quick cram early-exit resume/discard; media/long-text flashcard; image/audio MCQ layouts
- **Collections & browsing** — `collections.html`: C1–C13 + T3, T8, CT1, CT2
  - Adds C10 save-current-search prefilled builder, C11 collection search/sort proposal, C12 zero-match warning, C13 media picker/record/replace, CT1 prefilled filter/zero-match tablet, CT2 entry edit media/membership tablet
- **Audio capture** — `audio-capture.html`: A1.1–A1.7 + A1T, A1T2
  - Adds permission prompt/denied, import file, processing/queued, failure/retry, tablet import/processing
- **Courses & boost** — `courses-management.html`: A2.1–A2.8 + A2T, A2T2, A2T3
  - Adds course edit + dirty cancel, pause/resume/end confirmations, end date/session goal pickers, history/weak-items detail, tablet edit/pickers/history
- **Entry types** — `entry-types.html`: A3.1–A3.4 + A3T, A3T2
  - Adds field edit sheet and tablet field editor beside builder
- **Onboarding** — `onboarding.html`: A4.1–A4.6 + A4T, A4T2
  - Adds blank entry type setup, inline AI/S3 connection form with test success/failure, reminder permission prompt, tablet variants
- **Sync & connections** — `settings-connections.html`: A5.1–A5.9 + A5T, A5T2, A5T3
  - Adds S3 form test success, AI form test failure, TTS settings detail, sync unconfigured screen, sync offline/error/conflict-pending states, tablet forms/TTS+sync states
- **Import/export** — `import-export.html`: A6.1–A6.4 + A6T
- **Stress states** — `stress-states.html`: A7.1–A7.7 + A7T
- **Accessibility & tablet portrait** — `accessibility.html`: XA1–XA2 + XAT1–XAT2
  - Large-text Home, screen-reader/focus order session, tablet portrait single-column Home fallback, tablet large-text/focus session
- **Foldable target — Galaxy Z Fold 6+** — `foldable.html`: FD1–FD10
  - Cover display: Home populated, text capture fold/unfold continuity, study session mid-question
  - Unfolded inner display: Home two-pane, photo review side-by-side, library two-pane, rule editor + live preview, centered session, conflict list + diff detail, continuity/half-folded posture state callout

Reviewed against all user stories `UX-01`–`UX-32` and global patterns in `docs/ux-plan.md` §3.

## 2. Story coverage after pass 3

### Directly represented

| Stories | Covered by | Notes |
|---|---|---|
| UX-01, UX-02, UX-03 | H0–H10, TH1–TH3, F1.1, F5.1, A7.6 | First open/routing, empty/populated Home, hints, no collections/courses, all caught up, multiple due, resume, offline, conflict banner |
| UX-04, UX-05, UX-06 | F1.2, F1.3, F1.5–F1.7, T1b, A1.2, C10 | Target picker empty/recent, requirements on text/audio drafts, duplicate warning, saved-outside notice |
| UX-07, UX-08, UX-09 | F2.0a–c, F2.1, F2.2, T2, T2b | Start/permission/processing, all-selected default, linked region refine/loading/retry, photo requirements |
| UX-10, UX-11 | A1.1–A1.7, A1T, A1T2 | Recording, permission, import, processing/queued, failure/retry, transcript drafts, trim sheet |
| UX-12 | F2.3, F2.0c, A7.6, H8 | Ready/queued/failed Inbox cards, offline queue badge/banner |
| UX-13, UX-14, UX-15 | C1–C13, T3, T8, CT1, CT2 | Hub populated/empty/fresh-empty, browse, filtered-empty, filter builder + guards + zero-match + prefill from search, collection actions, search/sort proposal |
| UX-16 | A3.1–A3.4, A3T, A3T2 | Type list, builder, guardrails, field edit sheet with kind lock/TTS/delete |
| UX-17, UX-18 | C7, C7b, C8, C8b, C8c, C13, CT2 | Global search/no results, direct entry edit, duplicate/unsaved/delete dialogs, media picker/record/replace |
| UX-19 | A6.1–A6.4, A6T | Export, mapping, preview, result report, tablet mapping/preview |
| UX-20, UX-21, UX-34 | F4.1–F4.3, T4, A7.5, R1–R6, RT1–RT3, A2.5, A2.7, A2T2 | Rules cards/actions, ordered multi-select prompt/answer field picker with primary/supporting, `each` validation, composite prompt preview, missing-field hint, study plan, end pickers, edit/dirty cancel |
| UX-22, UX-24 | A2.1–A2.8, A2T, A2T2, A2T3 | Courses list/detail/boost/edit, confirmations, end pickers, history/weak items, tablet layouts |
| UX-23 | F3.1, F3.4, R4, R5, RT2 | Remembered rule, early exhaustion, empty collection disabled Start, Save-as-course prefill |
| UX-25, UX-26, UX-27 | F3.2–F3.4, F4.4–F4.6, A2.4, A7.1–A7.4, X1–X7, XT1–XT4, A2.8, A2T3 | Interactions, composite prompt flashcard/MCQ (X6/X7/XT4), complete answer-block options, first-playable autoplay, feedback, summaries, resume, preparing/fallback/timer/undo, exit/time/early summaries, media/long layouts, history |
| UX-28, UX-30 | A5.1–A5.9, A5T, A5T2, A5T3, A5.3, H8/H9 | Sync screen, Settings/Connections, contextual AI setup, S3/AI forms test success/failure, TTS detail, sync unconfigured/offline/error/conflict states |
| UX-29 | F5.2–F5.3, T7, A7.7 | Per-record diff, apply-to-all sheet, many-conflicts state |
| UX-31 | A4.1–A4.6, A4T, A4T2, H0–H1, H10 | Onboarding templates, blank type setup, inline connection test, reminder permission, first landing, routing logic |
| UX-32 | Tablet frames on every page, XA1–XA2, XAT1–XAT2 | Large text, screen-reader/focus, tablet portrait fallback, tablet large text/focus |
| UX-33 | FD1–FD10, `foldable.html` | Galaxy Z Fold 6+ cover/unfolded layouts, fold/unfold continuity, capture/session/conflict state preservation, half-folded fallback |

### Remaining gaps / annotated only

- **Full state matrix:** every surface does not yet have a separate frame for every empty/loading/error/offline/partial state; representative states and annotations cover the main ones.
- **Tablet portrait fallback:** Home portrait fallback is drawn (XAT1); other pages are annotated to fall back to phone hierarchy.
- **Screen-reader/large-text states:** representative Home/session examples are drawn (XA1–XA2, XAT2); other surfaces still annotated only.
- **Exhaustive accessibility focus order:** only session flashcard focus order is drawn in detail.
- **Deep settings/storage details:** cache size/clear details and storage management beyond summary cards are annotated only.

## 3. Findings and refinements

Findings from pass 1/2 remain applied in `docs/ux-plan.md` (launch density, draft requirements, photo canvas collapse, plain-language MCQ feedback, undo affordance, resume prompt, rule preview visibility, conflict diff clarity, tablet adaptation).

### 3.11 Pass 3 findings and additions

- **Home/first-open is now explicit:** `home.html` defines the first-open welcome/routing, empty Home after onboarding, canonical populated Home, contextual first-entry hints, no-collections/courses state, all-caught-up, multiple-due compression, resume prompt, offline/conflict states, and tablet versions. Onboarding is first-launch only; later opens go straight to Home.
- **Home naming:** wireframes use **Home (Collect-first)** for the launch surface (screen copy “Collect” remains the primary job). UX plan S1 can be referenced as Home/Launch.
- **Capture edge states drawn:** photo/audio permission denied, import, processing/queued/failure, text duplicate warning and saved-outside notice, capture target empty state.
- **Revision/session edge states drawn:** Rules step multi-card actions, field picker, validation callouts, quick-revise empty/prefill, session exit confirmation, time-budget/early-exit summaries, media/long-text layouts, media picker/record/replace.
- **Courses depth drawn:** edit/dirty cancel, pause/end confirmations, end-date/session-goal pickers, course history/weak items.
- **Connections/settings depth drawn:** S3/AI config forms with test success/failure, TTS settings, sync unconfigured/offline/error/conflict states.
- **Accessibility/tablet portrait drawn:** large-text Home, focus/screen-reader session example, tablet portrait single-column Home fallback, tablet large-text/focus session.
- **Proposals still needing UX plan confirmation:** collection rename/duplicate/delete management (C9a/C9b), collection detail search/sort (C11), and any changes to import/export scope (JSON media bundle mention annotated only). If accepted, add them to `docs/ux-plan.md` stories/surfaces.

### 3.12 Pass 4 — Foldable target (Galaxy Z Fold 6+ / UX-33)

- **Added explicit foldable target:** Galaxy Z Fold 6 and later book-style foldables, cover display + unfolded inner display; layout driven by available width.
- **Wireframes added (`foldable.html`):** cover Home (FD1), text capture continuity (FD2), cover session mid-question (FD3); unfolded Home two-pane (FD4), photo review side-by-side (FD5), library two-pane (FD6), rule editor + preview (FD7), centered session (FD8), conflict list + diff (FD9), continuity/half-folded posture state callout (FD10).
- **Planning docs updated:** `docs/product-description.md` §1.2/§4.12/US-9.1 and `docs/ux-plan.md` design target, §3.7 foldable/window-size continuity, UX-33, surface notes for S1–S5/S7/S8/S14/S16/S18, inventory row FOLD.
- **Key rule:** fold/unfold, rotation, and multi-window resizing are window-size changes, not navigation; preserve screen/back stack, scroll, form/draft values, open sheets/dialogs, capture selections/processing, and session state (question, reveal/answer, timer, undo, answered progress) with no reload or lost edits.
- **Posture scope:** v1 treats half-folded/Flex Mode as a constrained responsive window; dedicated dual-half Flex Mode layouts (camera/study split) are deferred and listed in product/UX deferred sections.
- **Capture interruption:** fold/lifecycle interruption during camera/audio capture must preserve captured media/draft or show clear recovery; never silently lose media.
- **Remaining foldable polish:** add foldable cover variants for other pages if exhaustive; test matrix on physical Galaxy Z Fold 6+ (or resizable emulator) includes fold/unfold mid-capture, mid-rule-edit, open sheet/dialog, large text, rotation, multi-window.

### 3.13 Pass 5 — Composite prompts and multi-field answers (UX-34)

- **Added:** R6/RT3 composite prompt rule editor + preview (Thai script primary + Thai phonetic supporting); R2/RT1 updated field picker with Primary/Supporting labels and reorder; R3 validation adds “Multiple `each` fields not allowed” and missing optional field hint; X6 composite prompt flashcard, X7 composite prompt + multi-answer MCQ option blocks, XT4 tablet composite prompt/MCQ; flow-4 F4.4/F4.5/T5 updated to show Thai script + phonetic prompt hierarchy.
- **Planning docs updated:** product description §4.3 (composite prompts/answers, missing values, direction identity, single-`each` rule, first-playable autoplay, MCQ answer blocks), UX plan (UX-34, UX-20/23/25/26, S14–S16), technical plan (§5.4b + decision table), design system (§9.1 composite prompt/answer rendering rules).
- **Locked semantics:** ordered prompt fields form one composite question (first primary, later supporting, no labels); missing optional prompt fields omitted; eligibility ≥1 prompt + ≥1 answer value; MCQ options complete answer blocks (dedupe/shuffle, same answer config); at most one `each` field per rule; auto-play only first playable prompt field; field selection lives in rules; direction identity = unordered prompt/answer field ID sets with dormant progress on field-set changes and aggregate↔`each` switching.

## 4. Remaining recommended additions (optional polish)

1. Full state matrix per surface (empty/loading/error/offline/partial) if generating exhaustive implementation-ready screens.
2. Tablet portrait fallback examples for Library/Capture/Session beyond Home.
3. Accessibility large-text/focus examples for Entry edit and Collection hub.
4. Connection detail forms for TTS voice selection/advanced model fields if needed.

## 5. Overall assessment

- The wireframe set now covers Home & first-open explicitly, all five golden flows, all previously missing surfaces from pass 2, pass-3 edge/setup/session/accessibility states, pass-5 composite prompt/multi-field answer states, and a dedicated Galaxy Z Fold 6+ foldable target (cover + unfolded + continuity). Every page has phone mobile views followed by matching tablet views underneath.
- Highest remaining UX risks: collection management/search/sort scope (needs product confirmation), exhaustive state/accessibility matrices, foldable continuity testing on physical device/resizable emulator, and launch density verified across tablet/portrait/foldable widths.
