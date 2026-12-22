# micache — UX & Interaction Plan (v1)

> Goal-oriented UX plan for generating wireframes. It translates the settled product plan (`docs/product-description.md`) into user goals, user stories, screen/surface requirements, flows, and required states. It deliberately does **not** lock pixel layouts, exact tab-bar composition, or visual styling — those are wireframe/design decisions that must satisfy this document.

---

## 1. Purpose and how to use this document

- **Audience:** whoever produces UI wireframes, interaction designs, or implementation tickets.
- **Use:** for each surface, wireframes should demonstrate the stated goal, required information, primary actions, and key states. User stories define what users must be able to accomplish; acceptance criteria define minimum behavior.
- **Design target:** three explicit device classes. **Phone portrait** is canonical. **Folding phones (Samsung Galaxy Z Fold 6 and later)** use the compact phone hierarchy on the cover display and, when unfolded, the adaptive inner-display layout: two-pane layouts where they reduce navigation or scrolling (Home Collect + Today, photo canvas beside drafts, collections hub + selected collection, rule editor beside live preview, conflict list beside diff) with focused study content centered at a comfortable max-width; fold/unfold is a window-size change that preserves state. **Tablet landscape** uses the same adaptive two-pane/centered rules; portrait tablets fall back to the single-column phone hierarchy with wider max-width. Foldable cover display is treated as the narrowest compact target. Web remains functional only and is not a wireframe target in v1.
- **Out of scope here:** brand/visual design, exact iconography, animation details, and final responsive measurements.
- **Companion artifact:** split wireframe pages start at `docs/wireframes/index.html`, including `foldable.html` for Galaxy Z Fold 6+ cover/unfolded states, with coverage/review notes in `docs/wireframes/review.md`.

### 1.1 Experience goals (priority order)

1. **Make collecting entries effortless from the moment the app opens.** Capture and collection tools are immediately available; collecting is the primary job of the launch surface.
2. **Keep the daily study loop visible and one tap away.** Due sessions, quick revision/boost, and progress are secondary on launch but never hidden.
3. **Make collections understandable and immediate.** Because collections are live filters, the UI must show where an entry will go, why it does or doesn't match, and how to manage filters without surprising the user.
4. **Make studying focused and deliberate.** Sessions are full-screen, calm, resumable, and give clear feedback; no network wait mid-session.
5. **Keep optional infrastructure non-blocking and transparent.** AI, TTS, and S3 sync are optional; setup is contextual; offline/failure states have manual fallbacks.
6. **Protect user data and attention.** AI drafts require confirmation; sync conflicts are explicit; destructive actions confirm; sync/reminders are calm.

### 1.2 Experience principles

- **Collect first, study second.** Launch emphasizes direct Text / Photo / Audio capture plus collection tools; Today/due study appears as a secondary section, not a competing hero.
- **One primary job per surface.** Every screen has a clear dominant action and clear exit paths.
- **Dynamic collections must explain themselves.** Show target entry type, live counts, filter summary, and inline requirements; never silently surprise with membership.
- **AI assists, the user confirms.** AI never saves directly into the library; processing is asynchronous with progress, retry, cancel, and fallback.
- **Progressive disclosure for complexity.** The rule builder uses guided steps with real previews; advanced settings live behind focused editors and sensible defaults.
- **Never dead-end.** Missing AI, missing S3 credentials, offline mode, small collections, and insufficient MCQ distractors all degrade to a clear manual/fallback path.
- **Deliberate study.** Explicit reveal/feedback, progress and time orientation, undo, exit confirmation, and resumable sessions.
- **Trust and clarity.** Field schema guardrail messages, duplicate warnings, unsaved-change guards, sync conflict review, and secure-secret handling must be visible and understandable.
- **Accessible by default.** Sufficient touch targets, contrast in light/dark themes, screen-reader labels, large text handling, and not relying on color alone for feedback (correct/incorrect, selection, status).
- **Fold/unfold is a resize, not navigation.** Cover/unfolded foldable transitions, rotation, and multi-window resizing preserve the current screen, scroll, edits, open sheets/dialogs, capture selections, and session state without reload or lost work.

---

## 2. Navigation and surface map (goal-level)

The exact navigation chrome (tabs, FAB, header actions) is a wireframe/design choice. It must satisfy these requirements:

### 2.1 Must be reachable

- **Home / Collect (launch):** primary destination on open. Must expose capture actions (Text, Photo, Audio), a visible target collection/entry-type selector, collection tools (open collections, new/edit collection), and a secondary Today/due study section. First launch routing: onboarding incomplete → onboarding; complete with 0 entries → empty Home; complete with entries → populated Home; onboarding is not repeated on later opens.
- **Collections/Library hub:** browse collections, all entries, search; create/edit/add entries; entry type management; start Quick Revision or New course from a collection.
- **Entry detail/edit:** accessible from collections, search, All entries, capture review.
- **Courses:** list, course detail, course creation/edit builder.
- **Quick Revision setup:** from collection context; Quick boost from course context/Today due cards.
- **Session player and summary:** full-screen focus; capture/navigation hidden during a session.
- **Capture Inbox:** accessible from launch/collection tools with pending count badge; processing of deferred/queued drafts.
- **Sync & conflict review:** status visible (ambient) on launch/collection tools and in Settings; conflict review opens when needed.
- **Settings/Connections:** S3 sync, AI provider, TTS defaults, language/theme, import/export, entry type management shortcut, app info.
- **Onboarding/first-run:** entry type starter selection + optional connections; skippable.

### 2.2 Priority and persistence rules

- Capture access must be visible from the launch surface without scrolling past due-study content.
- Collection tools (open/manage collections, create/edit filter) must be immediately accessible from launch.
- A due session / quick boost should require at most one tap from the launch Today section or course card.
- Settings and infrastructure setup are secondary; connection issues/conflicts surface as banners/status badges rather than blocking core collection/study.
- While in a session, full-screen focus hides navigation and capture; exit confirms and keeps answered progress.
- Pending capture Inbox count and sync health must be glanceable from launch.

---

## 3. Global interaction patterns and required states

These patterns apply across surfaces; wireframes should show representative states where relevant.

### 3.1 Feedback layers

- **Inline validation:** field-level, shown next to the field; form save/continue disabled with clear reason where required fields are missing.
- **Persistent banners:** offline/queued captures, sync errors, unresolved conflicts, pending AI setup, failed background jobs. Banners offer the relevant action (Retry, Review, Open Settings) and are dismissible only when safe.
- **Transient confirmations:** snackbars/toasts such as "Saved to library", with Undo where practical (e.g. discard draft, delete entry).
- **Dialogs/sheets:** reserved for destructive confirmation (delete field/entry, discard unsaved changes), conflict resolution choices, and focused task setups (capture target, quick revise setup). Never use a dialog for passive errors.
- **Progress:** AI processing shows item-level or job-level progress with cancel; local operations are instant and do not show fake spinners.

### 3.2 Offline and background queue behavior

- Core surfaces clearly indicate offline mode without disabling local features.
- Photo/audio captures made offline are saved locally and appear in the Capture Inbox with states: `Queued`, `Processing`, `Ready to review`, `Failed` (Retry/Cancel).
- Sync status shows `Offline`, `Synced`, `Syncing`, `Needs attention`, or `Error`; changes remain local until sync resumes.
- AI calls are never attempted during revision sessions; only batch preparation at session start may call network.

### 3.3 Empty, loading, and error states

Every list/surface must define:
- **Empty state:** explanation of the surface's job + next action(s), using supportive copy and not just "Nothing here".
- **Loading state:** skeleton/spinner for remote/AI content only; local lists appear immediately.
- **Error state:** what failed, whether data is safe, and Retry / Fallback / Open Settings actions.
- **Offline state:** what still works and what is queued.
- **Partial state:** e.g. some drafts processed, some failed; some conflicts resolved, others pending; some distractors AI-prepared and fallback applied.

### 3.4 Destructive and unsaved-change actions

- Leaving an edited entry with unsaved changes prompts Save / Discard / Cancel.
- Deleting an entry, removing a field from an entry type, discarding a draft, ending a course, clearing cache/import overwrite require confirmation that states consequences (e.g. "5 values will be deleted; 2 rules reference this field").
- Ending a session keeps answered progress; there is no silent loss of grades.
- Pausing a course confirms history/progress are kept and reminders stop until resume.

### 3.5 Content and media presentation

- Long text wraps cleanly; long field values expand rather than truncate critically in entry detail.
- Thai/other scripts render in an appropriate font; media have play/pause/scrub and duration where relevant; images support zoom/crop view; TTS buttons indicate playing state.
- Correct/incorrect feedback uses icon/text as well as color.
- Copy uses plain language: "Saved to library; not in Thai food yet" rather than filter jargon without explanation.

### 3.6 AI availability and failure UX

- When AI is not configured, AI-dependent actions show a brief setup prompt with **Configure** and **Continue without AI / Keep locally** options; manual paths remain available.
- Draft review displays which fields were AI-suggested vs user-edited only if useful; all fields remain editable.
- Failed AI jobs show per-job error with Retry; where applicable fallback is explicit (e.g. library distractors instead of AI batch; manual fields instead of OCR).
- API keys are entered via masked secure fields and never displayed after save; sync status/setup never shows keys.

### 3.7 Foldable phones & window-size continuity (Galaxy Z Fold 6+)

- **Target device class:** Samsung Galaxy Z Fold 6 and later book-style foldables (cover display + unfolded inner display), plus similar foldables where feasible. Layout responds to available window width, not device model.
- **Cover display:** compact phone-class width (~360dp-class); single-column phone hierarchy and capture-first order; test narrowest width and large text for no horizontal overflow, clipped controls, or truncated critical labels.
- **Unfolded inner display:** adaptive layout; use two-pane where both panes remain usable (Home Collect + Today, photo canvas + drafts, collections hub + detail, rule editor + preview, conflict list + diff) and centered max-width for study sessions; fall back to single-column phone hierarchy when constrained.
- **Continuity:** folding/unfolding, rotation, or multi-window resizing is a window-size change, not navigation. Preserve screen/back stack, scroll position, form/draft values, open sheet/dialog (repositioned/expanded), capture selections/processing state, and session state (current question, reveal/answer, timer, undo, answered progress). No reload or lost edits.
- **Keyboard/IME:** resizing keeps the focused field visible; forms scroll; sheets adapt or become centered dialogs when height/width changes.
- **Capture interruption:** if camera/audio recording is interrupted by fold/lifecycle, keep captured media/draft or show clear recovery; never silently lose recording or draft.
- **Postures:** half-folded/Flex Mode uses the same responsive fallback in v1 (constrained window, controls reachable); dedicated dual-half Flex Mode layouts are deferred.

---

## 4. User stories

Stories use the format *"As a user, I want …, so I can …"* plus acceptance criteria. IDs are for wireframe/traceability.

### Epic A — Launch, collection-first home, Today

**UX-01 — Collect immediately from launch**
As a user, I want to see and start Text, Photo, and Audio capture and open/manage collections directly from the launch screen, so I can add an entry before the thought slips away.
- Launch exposes Text, Photo, and Audio capture as first-class actions without scrolling past study content.
- Collection tools (open collections, create/edit a filter) are immediately reachable from launch.
- A visible target collection/entry-type selector shows where the next capture will go and can be changed before starting or within capture.
- Collection/capture controls visually take priority over the daily study section.

**UX-02 — See due study without competing with collection**
As a user, I want a compact Today/due section on launch, so I can start studying in one tap after I finish collecting.
- Launch shows a compact Today/due section: one primary due-course card with name, time estimate, one-tap Start, and Quick boost; additional due courses are summarized with a count/link (e.g. "+N more due") rather than stacked full cards. If no courses exist, a light prompt offers Quick revise / New course; when nothing is due, show a compact next-due/empty message.
- The Today section is secondary to capture/collection and does not push capture below the fold; capture actions, target selector, and collection tools remain above it.
- Tapping Start begins the scheduled session directly; tapping a card body opens course detail. At most one due course card is expanded to protect launch density.

**UX-03 — Glanceable sync and inbox health**
As a user, I want to see pending capture drafts and sync status at a glance from the collect area, so I know whether work is waiting or stored safely.
- Pending Capture Inbox count badge is visible near capture/collection tools and opens the Inbox.
- Sync status chip shows `Synced`, `Syncing`, `Offline`, `Needs attention/conflicts`, or `Error`; tapping opens Sync screen/banner detail.
- Warnings/conflicts appear as non-blocking persistent banners with the relevant action.

### Epic B — Capture targeting and text capture

**UX-04 — Choose or change capture destination**
As a user, I want the capture form to remember/show my target collection or entry type and let me change it easily, so repeat capture is quick and entries land where expected.
- Capture shows a visible target header (`Target: Thai food · Thai vocabulary`) with change action.
- Recent or pinned collection/entry type is remembered as default; changing target updates the form fields/requirements immediately.
- Choosing a collection locks the entry type to that collection's type; choosing an entry type only sets the type.

**UX-05 — Understand collection filter requirements while capturing**
As a user, I want to see what is needed for my entry to appear in the targeted filtered collection, so I am not surprised when it doesn't show up there.
- If target collection has tag/field-presence/value rules, capture shows lightweight requirements (e.g. "Add tag: food", "Needs a picture") with one-tap apply where possible. In photo/audio draft review, requirements apply to each draft or selected batch (e.g. "Apply tag food to 3 drafts") with the same non-blocking behavior.
- Saving without satisfying them is allowed; a non-blocking notice says "Saved to library; not in Thai food yet" with a way to view why/matching requirements.
- Requirements never auto-apply without the user's action; they are dismissible and clearly worded.

**UX-06 — Fast text entry**
As a user, I want a fast text entry form that saves directly, so manual entries take seconds.
- Field form renders the target entry type fields with required indicators; missing required values block save with inline errors.
- Actions: Save, Save & add another; tags can be added inline; save succeeds offline and shows confirmation.
- Duplicate warning appears when a same-type entry already matches a key field value, with Open existing / Add anyway options.

### Epic C — Photo capture and draft review

**UX-07 — Turn a photo into suggested entries**
As a user, I want a photo of a sign/menu to produce editable draft suggestions, so I can create entries from the world around me.
- Capture/import photo triggers one processing pass; results show detected text regions and suggested drafts mapped to the entry type's fields.
- All detected drafts start selected; the final `Save selected` action is required before anything reaches the library.
- Processing has progress/cancel and works offline by queuing the photo for later enrichment.

**UX-08 — Select and refine photo regions**
As a user, I want to tap or draw regions on the photo and re-run extraction for a region, so I can include the right words and fix misses.
- Photo and draft list are linked: selecting/toggling a region updates draft selection and vice versa; auto-detected regions are tappable; dragging defines a new region.
- `Select all` / `Clear` and per-draft selection controls exist; manual region extraction shows per-region loading/retry without blocking other drafts.
- Cropped region attaches to an image field by default with an option to use the full photo; user can edit crop/fields.
- On a phone, the photo canvas can collapse/pin to a compact strip while editing draft cards, keeping selected count and region status visible; expanding restores region targeting.

**UX-09 — Finish photo review in place**
As a user, I want to review and save photo drafts immediately, so I can keep the capture context and avoid accumulating unreviewed drafts.
- After processing, a Review drafts flow opens scoped to this capture with source photo visible/collapsible and editable draft cards.
- Actions: Save selected (primary), Keep in Inbox, Discard/back; each draft is editable, selectable, and can be merged with an existing entry where applicable.
- Deferred/offline captures live in the global Capture Inbox with a count badge.

### Epic D — Audio capture and trimming

**UX-10 — Record or import audio**
As a user, I want to record or import audio with simple recording controls, so I can capture spoken vocabulary quickly.
- Recording state shows timer, pause/resume, stop, cancel, and microphone permission handling/timeout errors.
- Imported audio follows the same processing/review flow; offline recordings are queued locally with visible state.

**UX-11 — Review transcript drafts and trim clips**
As a user, I want transcript-based draft cards with a focused trim sheet, so each saved entry gets a clean audio clip and editable text.
- One transcription call produces timestamped text; each draft card shows editable fields, assigned time range, play button, and Trim.
- Trim opens a focused waveform sheet for that clip with large drag handles, play/loop preview, and split/merge controls against neighboring segments.
- Drafts save explicitly via `Save selected`; clips extracted locally; multiple drafts can come from one recording.

### Epic E — Capture Inbox

**UX-12 — Process deferred/queued captures**
As a user, I want one Inbox for captures waiting or needing attention, so nothing is lost and offline work can be finished later.
- Inbox lists drafts grouped/ordered clearly with source type icon/preview, target entry type, and state (`Queued`, `Processing`, `Ready`, `Failed`).
- Actions: open/edit, retry failed job, cancel/discard, save selected; pending count appears on launch badges.
- Offline queue resumes automatically when network/AI returns; failures explain what to do.

### Epic F — Collections, library, entries, import/export

**UX-13 — Browse collections as library home**
As a user, I want the library organized around collection cards, so collections and their tools are first-class and immediately accessible.
- Library/Collections hub shows collection cards with name, entry type, live count, filter summary, and quick actions (View entries, Quick revise, New course); includes All entries and global search.
- Empty state explains what a collection is and offers Create collection.
- Entry types are managed from the hub/settings via a clearly visible Entry types action.

**UX-14 — Build and save a filter collection with confidence**
As a user, I want to build collections from visual filter rules with live results, so I can create precise smart views without guesswork.
- New/edit collection chooses entry type, then adds/removes condition rows (tags all/any/none, field presence, value match, text search); live matching count and sample entries update immediately.
- Save requires a name; invalid/empty filter states are explained; Save as collection is also available from a filtered All entries view.
- Editing a filter warns if an entry type change would invalidate existing rules.

**UX-15 — Open a collection and act from it**
As a user, I want a collection view that shows its filtered entries and next study actions, so I can inspect content or start studying in context.
- Collection detail shows name, filter summary, live entry count, entry list (with field summary/media/TTS preview), and actions Quick revise, New course, Edit filter, Add entry.
- Empty filtered collection explains which filter excludes entries and offers Edit filter / Add entry.
- Entry tap opens entry detail; entry list reflects dynamic membership immediately.

**UX-16 — Define/edit entry types safely**
As a user, I want a clear entry-type builder with guardrails, so my fields stay consistent and rules don't break.
- Builder supports adding/reordering fields, choosing kind (`text`, `longText`, `audio`, `image`, `video`), required toggle, and speakable/language/voice for text fields; starter templates offered on creation.
- Schema guardrails are explained when violated: required field blocked when entries exist; promote-to-required only when all entries have values; field removal warns how many values/rules are affected and requires confirmation; kind change disabled while values exist.
- Saving changes updates entries/rules references by stable field ID, not label.

**UX-17 — Inspect and edit an entry directly**
As a user, I want a single editable entry detail screen, so fixing or enriching a word takes minimal navigation.
- Detail renders fields as editable ordered value rows with add/remove/reorder values; media previews with play/record/replace; tags; speaker buttons on speakable fields; "Also in these collections" membership list.
- Save/Done is explicit; leaving with unsaved changes prompts Save / Discard / Cancel; saves offline instantly and confirm.
- Duplicate warning behavior appears on save when a same-type similar value exists; actions Open existing / Add anyway.
- Deleting an entry confirms consequences (removed from collections/future sessions); it does not delete unrelated entries.

**UX-18 — Search and locate entries**
As a user, I want global search and filters across the library, so I can find any entry or content quickly.
- Search from Collections hub/All entries matches field text and tags; results show entry type, field snippet, collection matches.
- Filters can be added/removed; current filtered view can be saved as a collection.
- No-results state suggests clearing filters or changing search.

**UX-19 — Import and export library data**
As a user, I want CSV/JSON import-export with clear mapping and preview, so backup or bulk edits don't corrupt my library.
- Export lets me choose scope/format and uses the platform share/save flow with confirmation.
- Import flow: choose file → choose/create entry type → map columns to fields → preview valid/skipped rows and duplicates → confirm; report shows imported/skipped/errors.
- Import never partially writes ambiguous rows silently; cancel leaves library unchanged.

### Epic G — Rule builder and courses

**UX-20 — Configure revision rules with live preview**
As a user, I want a guided rule builder with a live example question, so I can configure directions and modalities without understanding raw data structures.
- Rule builder follows steps: Content (collection + optional filter, live count, MC feasibility warning) → Rules (rule cards + focused rule editor) → Study plan for courses or Limit for quick revision.
- Rule editor supports modality, ordered multi-select prompt/answer fields, multi-value modes only shown when a field has multiple values (default `combine`), quota, new-item cap, distractor source/count; AI source shows "prepared at session start" note and never calls AI during setup.
- Prompt fields form a composite prompt: first selected prompt field is marked Primary, later fields Supporting; ordered field picker shows selected order and allows reorder; answer fields also ordered. Field selection is configured inside each rule; quick study reuses this builder and remembered rule (no hidden per-session field override).
- Live preview renders a real matching entry as the flashcard or multiple-choice question using the exact composite prompt/answer rendering (primary/supporting hierarchy, media/TTS controls, answer blocks), updates as settings change, and shows inline validation (missing fields, more than one `each` field, insufficient distractors, empty content, hints when many entries lack a selected optional field).

**UX-34 — Compose multi-field prompts and answers**
As a learner, I want to include multiple fields in the question or answer, so that I can study with richer cues (e.g. Thai script + transliteration) or combined answers.
- **Composite prompt:** all selected prompt fields render together as one question in configured order; first prompt field is primary/prominent, subsequent fields are supporting (smaller/muted); no field labels in session. Field kind controls rendering (text wrap, TTS speaker, audio/image/video controls).
- **Missing values:** optional prompt fields with no values are omitted without placeholder; entry remains eligible if ≥1 prompt field and ≥1 answer field have values; question is skipped when all prompt or all answer fields are empty; rule builder/summary may hint when many entries lack a selected optional field.
- **Composite answer:** answer fields render in order (first primary, later supporting) on flashcard back; in multiple choice each option is one entry's complete rendered answer block using the same answer fields/multi modes, deduped/shuffled; media/long options single-column; options may show short answers on one line (`น้ำ — water / liquid`).
- **Multi-value + multi-field:** at most one field per rule may use `each` (validation error otherwise); that field expands per value while other fields render normally; cross-product expansion deferred.
- **Playback:** with composite prompts, auto-play at most one prompt field per card — the first playable prompt field in configured order that has a value; all other prompt/answer media/TTS controls are manual; replay always visible.
- **Progress identity:** direction keyed by unordered sets of prompt/answer field IDs; prompt/answer reorder and non-expanding mode changes preserve progress; adding/removing fields creates a new direction with old progress dormant; switching aggregate↔`each` keeps the other set dormant.

**UX-21 — Create a course study plan**
As a user, I want to choose strategy, cadence, and limits with sensible defaults, so creating a course is guided and predictable.
- Study plan step includes name, selection strategy (SRS default / cycle), session time budget, cadence (daily / weekdays / every N days), reminder time, end condition (ongoing/date/session goal); summary estimates session items/minutes.
- Validation prevents empty rules or untitled course; AI distractor settings show no network call until session start.
- Finish saves course (if due now, appears on Today) or cancels cleanly with confirmation if unsaved.

**UX-22 — See and manage courses**
As a user, I want course cards and a detail screen that make status and next actions clear, so I can start, inspect, or adjust a course quickly.
- Course list cards show status (`Due · ~8 min`, `Next due Tue 09:00`, `Paused`), progress/streak hint, and a one-tap Start on due cards; card body opens detail.
- Detail shows plain-language rule summary ("6× Thai script → English flashcards", "4× Audio → Thai script quiz"), strategy, cadence/next due, new-item pacing, progress/stats, and actions Quick boost, Edit rules, Pause/Resume, End.
- Editing reuses prefilled guided builder; schedule changes apply from next slot; Pause confirms history is kept; End confirm states what stops while history remains.

### Epic H — Quick Revision

**UX-23 — Start a quick cram session in a few taps**
As a user, I want Quick revise from a collection with remembered/clear rules and a time or item limit, so short study sessions are effortless.
- Collection has primary Quick revise action opening a setup sheet with collection preselected, optional filter chips, visible rule summary prefilled from defaults or last-used rule for that collection (showing composite prompt/answer fields, e.g. “Prompt: Thai script + Thai phonetic → Answer: English”), Edit rules link to guided builder/field picker, and time chips (5/10/15 min/custom) or item count. No separate per-session field override; field selection lives in the rule.
- Start launches immediately; if AI distractors are selected, a preparing state shows batch generation; setup is always visible so remembered rules cannot surprise.
- Optional Save as course from setup/summary; in-progress quick sessions can resume until finished/discarded.

**UX-24 — Boost due items from a course**
As a user, I want Quick boost on a course to review only due items with a quick limit, so spare minutes count without changing my study plan.
- Boost sheet from course/Today shows due count and time/item limit choices; no rule editing.
- Completing boost writes answers to that course's SRS, does not mark scheduled session complete, and leaves new-item slots untouched; summary distinguishes cleared/missed items.

### Epic I — Study session player and summary

**UX-25 — Focused flashcard interaction**
As a user, I want a distraction-free flashcard flow with explicit reveal and FSRS grading, so studying feels deliberate and controllable.
- Full-screen session shows minimal chrome: progress (`n/N`), optional time budget, modality/rule label, close; navigation/capture hidden.
- Composite prompt renders ordered fields: first primary/prominent, later supporting (no labels); missing optional prompt fields omitted; answer side renders all answer fields in order.
- Audio/TTS prompts auto-play at most one prompt field per card (first playable prompt field in order with a value); other media/TTS controls manual with replay; flashcard tap or Show answer reveals back; `Again / Hard / Good / Easy` buttons grade and advance immediately.
- Undo last answer available via overflow and as a brief post-grade Undo affordance when safe; close confirmation explains answered progress is kept; interrupted sessions show a resume prompt with course/collection, answered/remaining counts, and Resume / End session (keep progress).

**UX-26 — Multiple-choice interaction with feedback**
As a user, I want to choose an answer, see clear feedback, and move on when ready, so I actually learn from mistakes.
- Composite prompt renders ordered prompt fields with primary/supporting hierarchy; each option is a complete answer block from the entry or a distractor entry using the same answer fields/multi modes (deduped/shuffled); long/media options single-column; tapping selects/locks; correct/incorrect feedback shows icon+text plus correct answer/entry context; explicit Next button advances.
- Feedback uses plain language (e.g. "Marked missed for this session", "Will come back sooner") rather than exposing internal FSRS rating names; in SRS courses, correct auto-grades Good and wrong Again; quick cram records session correctness only and writes no SRS state.
- If AI batch preparation is still running, show preparing state before session; failure shows fallback notice and library distractors; AI distractors operate on complete answer blocks for the rule's answer fields.

**UX-27 — End session and review summary**
As a user, I want a clear summary after finishing, so I know how I did and what's next.
- Summary shows accuracy, time, items answered, missed entries list (tappable), and course/quick-session status; actions Done/Back to Today, Review missed (where applicable), Retry or Save as course for quick cram.
- Time-budget sessions end cleanly after current question; collection runs ending early due to exhausted entries are stated in the summary; early close keeps answered progress; interrupted session resumable prompt appears next time.
- Course summary notes progress updated; boost summary notes scheduled session unaffected.

### Epic J — Sync, conflicts, settings, connections

**UX-28 — Understand sync state and run sync**
As a user, I want visible, low-noise sync status and a place to manage sync, so I know my data is safe and can recover from errors.
- Ambient status chip in collect area/Settings shows Synced/Syncing/Offline/Needs attention/Error; normal sync is silent.
- Sync screen shows S3 configured/setup, last synced time, Sync now, pending changes/media, and error details with Retry/Open settings.
- Sync errors surface as persistent non-blocking banner; no data loss or blocking of local features.

**UX-29 — Resolve sync conflicts per record**
As a user, I want to review conflicting edits per record and choose local/remote/both, with an apply-to-all option, so I stay in control of merged data.
- Persistent conflict banner shows count and opens conflict review; each conflicted record card displays device + timestamp labels, local vs remote summary with changed fields expanded and unchanged fields collapsed, and actions Keep local / Keep remote / Keep both (when meaningful for that record kind).
- Apply to all conflicts in this sync control lets me choose one policy across all pending conflicts; applying a bulk choice is explicit and records where “Keep both” is unavailable are handled clearly.
- Non-conflicting records sync independently; resolving updates progress and shows completion; unresolved conflicts remain flagged.

**UX-30 — Configure connections with graceful fallback**
As a user, I want to set up AI and S3 sync optionally and understand failures, so optional services never block collection or studying.
- Settings/Connections holds S3 and AI sections with masked secure credentials, endpoint/model/voice fields, Test connection, and clear `Not configured / Connected / Error` status; keys never displayed after save or synced.
- Onboarding offers optional setup steps skippable; first AI-dependent action shows short Contextual setup with Configure / Continue without AI / Keep locally.
- AI failure jobs show Retry/Fallback; TTS buttons disabled/hidden with short explanation when unavailable; manual capture and revision work offline.

### Epic K — Onboarding

**UX-31 — Get to first entry quickly**
As a new user, I want lightweight starter setup and contextual empty states, so I can add my first entry in under a minute and understand the basics.
- Onboarding picks/creates an entry type from starter templates (e.g. Thai vocabulary, sentence, Q&A, blank) with brief explanations; optional connections step is skippable.
- Landing creates an automatic "All <entry type>" collection and shows a clear empty-state prompt for Text/Photo/Audio first capture.
- Contextual hints appear only when relevant after first entries (create collection/filter, start Quick revise / New course); no forced multi-screen feature tour.

### Epic L — Accessibility and adaptive layout (cross-cutting)

**UX-32 — Use the app accessibly and on tablet**
As a user, I want the interface to remain usable with accessibility settings and larger tablet screens, so I can study and collect comfortably.
- Interactive targets meet mobile minimum touch size; feedback and status never rely on color alone; controls have meaningful screen-reader labels; text scales without clipping critical actions.
- Light/dark themes maintain contrast; audio has visible playback state and captions/transcript where AI transcript exists.
- Tablet reuses phone flows, copy, and states without hiding functionality: landscape may use two-pane layouts (Collect + Today beside each other, photo canvas beside drafts, collections hub beside selected collection, rule editor beside live preview, conflict list beside diff detail) and keeps study content centered at a comfortable reading width. Portrait tablet falls back to the single-column phone hierarchy with wider max-width; phone remains the canonical wireframe target.

### Epic M — Foldables and adaptive windows

**UX-33 — Use the app seamlessly on a folding phone (Galaxy Z Fold 6+)**
As a foldable phone user, I want the app to adapt between the cover and unfolded displays and preserve what I'm doing, so I can collect and study comfortably in either form.
- Cover display uses compact single-column phone hierarchy and remains usable at narrowest supported width with large text (no horizontal overflow/clipped controls).
- Unfolded inner display uses adaptive two-pane layouts where they reduce navigation/scrolling (Home Collect + Today, photo review canvas + drafts, collections hub + detail, rule editor + preview, conflict list + diff) and centers study sessions at comfortable max-width; constrained widths fall back to single-column.
- Folding/unfolding, rotation, and multi-window resizing preserve current screen/back stack, scroll, form/draft values, open sheet/dialog, capture/draft selection/processing state, and session state (question, reveal/answer, timer, undo, answered progress) without reload or lost edits.
- Keyboard/IME resizing keeps focused field visible; camera/audio interruption by fold/lifecycle preserves captured media/draft or offers clear recovery; half-folded posture uses responsive fallback (no dedicated split layout in v1).
- Large text and accessibility states remain usable on both displays; verify on Galaxy Z Fold 6+ cover/unfolded or equivalent resizable emulator.

---

## 5. Surface specifications (for wireframe generation)

Each surface lists its job, required information, primary actions, key states, and interaction rules. Wireframes should express these requirements without assuming a fixed layout.

### S1 — Home (Collect-first) / Launch + Today

- **Job:** prioritize collecting; make collection tools immediate; keep daily study one tap away.
- **Entry points:** app open; return from save/session; back navigation.
- **Must display:**
  - Direct capture actions: Text, Photo, Audio (first-class, reachable before scrolling past study content).
  - Visible current/target collection or entry-type selector with change action; recent/pinned target context.
  - Collection tools: open Collections/Library, Create/Edit collection/filter, entry type access.
  - Capture Inbox pending count/badge with entry point.
  - Secondary Today/due section: one primary due-course card (name, time estimate, Start, Quick boost) plus compact count/link for additional due courses (e.g. "+N more due"); streak/progress hint optional; if no courses, light prompt for Quick revise / New course; compact next-due/empty message when nothing is due.
  - Sync status chip (`Synced/Syncing/Offline/Needs attention/Error`) and persistent banners for conflicts/errors/queued captures; banners sit above main content without hiding capture actions.
- **Primary actions:** start Text/Photo/Audio capture; open/change target; open collections or filter tools; start due course/boost.
- **States:** fresh install/first open (onboarding incomplete); onboarding complete with 0 entries (empty Home); populated Home; no collections; no courses; due course; multiple due (one card + count/link); all caught up; first-entry hints; returning with interrupted session; offline with populated library; offline with queued captures; AI unconfigured; sync conflict/error; AI preparing (if returning from capture); tablet wide/portrait layout; foldable cover (compact) and unfolded (two-pane) layouts.
- **Interaction rules:** collection/capture visually dominant; Today secondary and capped to one expanded due card so capture + target + collection tools remain above the fold; banners non-blocking with relevant action; target change persists as recent; launch never waits on sync or AI; tablet landscape may place Today beside the wider Collect pane, while portrait tablet stacks phone-like; foldable cover uses compact single-column phone hierarchy, unfolded inner display may place Today beside wider Collect pane; fold/unfold preserves Home state/scroll without reload.

### S2 — Capture target selector & collection requirements

- **Job:** let the user choose/confirm where an entry goes and understand filter requirements without blocking.
- **Must display:** target header (collection or entry type + entry type label); change target picker (recent collections, all collections, entry types); collection filter requirements relevant to the capture (e.g. tag chips, field needs) with one-tap apply where possible. In photo/audio draft review, the same requirements are available per draft or for the selected batch ("Apply tag: food to 3 drafts").
- **Actions:** change target; apply requirement tag/field prompt; dismiss/understand requirement note; proceed/save.
- **States:** target = entry type only; target = unfiltered collection; target = filtered collection with unmet requirements; all requirements satisfied; requirement not auto-applicable (e.g. needs picture → action opens image attach); saved-outside notice; draft-level/batch requirement state in photo/audio review.
- **Interaction rules:** selecting a collection locks entry type; choosing entry type only leaves collection membership automatic; requirements never auto-applied; saving remains allowed and non-blocking notice explains membership; batch apply only affects currently selected drafts and is revocable before save; target picker sheet adapts/repositions on fold/unfold and preserves selection.

### S3 — Text capture

- **Job:** fast manual entry.
- **Must display:** target header (§S2); entry type fields with required markers, multi-value add/remove/reorder controls, media attach/record/replace, tags input, TTS speaker for speakable fields where present; duplicate warning; validation errors.
- **Actions:** Save; Save & add another; change target; cancel/back (confirm if dirty); duplicate actions (Open existing / Add anyway); undo after save.
- **States:** clean form; validation errors; duplicate detected; saving/offline save confirmation; AI unconfigured not relevant.
- **Interaction rules:** save direct without Inbox; offline works; required validation inline; multiple values ordered; fold/unfold/rotation preserves form values, focus, scroll, and dirty state; sheet/dialog repositions.

### S4 — Photo capture & Review drafts

- **Job:** capture photo → auto suggestions with region control → confirm selected drafts in place.
- **Must display:** capture/import source controls; processing state (progress/cancel); photo canvas with detected region overlays, selection outlines, drag-new-region affordance; draft list linked to regions with checkboxes, editable fields, crop/full-photo choice; `Select all` / `Clear`; per-region loading/retry; target collection requirements per draft or selected batch where relevant; primary `Save selected`; `Keep in Inbox`; discard.
- **Actions:** tap region to include/exclude; drag region to extract/translate; edit draft fields; re-run region; save selected; keep in inbox; cancel; retry failed region; merge with existing entry where applicable.
- **States:** camera/import; permission error; processing; all drafts selected default; partial region processing; region re-run failure; zero selected; offline queued; completed/saved confirmation.
- **Interaction rules:** photo/draft linked in both directions; photo canvas collapsible/pinnable while editing drafts with selected count/status visible; on tablet landscape or unfolded foldable canvas and drafts may sit side-by-side; foldable cover uses single-column phone flow; fold/unfold preserves selected drafts, processing state, and scroll; nothing saved until explicit Save selected; crops default attached to image field, full photo optional; per-region work non-blocking; offline photo queued for later; requirement hints non-blocking.

### S5 — Audio capture & Trim sheet

- **Job:** record/import audio → timestamped transcript drafts → trim/extract clips → confirm.
- **Must display:** recording controls (timer, pause/resume, stop, cancel, permission prompt); processing progress; draft cards with text fields, range, play button, Trim; focused trim sheet with waveform, large handles, loop/play preview, split/merge controls, save/cancel; target collection requirements per draft/selected batch where relevant; `Save selected`; `Keep in Inbox`.
- **Actions:** record/import; pause/stop/cancel; play clip; trim; split/merge; edit fields; save selected/keep in inbox; retry transcription.
- **States:** idle/recording/paused/processing/queued/offline; trim editing dirty/cancel; long-recording chunking indication; failure/retry; multiple drafts.
- **Interaction rules:** clip extraction local; waveform only for focused clip; draft cards remain editable; explicit save; offline queue; fold/unfold preserves recording/processing/trim state; if camera/audio is interrupted by fold/lifecycle preserve captured media/draft or offer clear recovery.

### S6 — Capture Inbox

- **Job:** unified queue for deferred, offline, queued, and unfinished captures.
- **Must display:** list with source preview/type, target entry type/collection context, state (`Queued`, `Processing`, `Ready`, `Failed`), last attempt/error hint, pending count; batch select; retry/cancel/discard; open draft review.
- **Actions:** open/edit draft; retry failed; cancel queued/processing; discard; save selected; filter by state optional.
- **States:** empty (with explanation); queued offline; processing; failed with retry; ready; partial processing; badge visible on launch/collections.
- **Interaction rules:** no automatic saving; offline captures persist across restarts; failures explain next step.

### S7 — Collections/Library hub

- **Job:** library home centered on collections and quick content access.
- **Must display:** global search entry; All entries entry; collection cards with name, entry type, live count, filter summary, quick actions (Open, Quick revise, New course); New collection action; entry types management action; sync/launch context optional.
- **Actions:** open collection; quick revise; new course; new/edit collection; open All entries/search; manage entry types.
- **States:** empty library (prompt create collection/capture); no collections but entries exist; filtered empty; many collections; offline; search active.
- **Interaction rules:** live counts reflect filters; collection tools visible; filter summary understandable plain language; foldable cover uses push navigation like phone; unfolded inner display may show collections hub + selected collection two-pane while preserving selected collection/filter/scroll across fold/unfold.

### S8 — Collection detail

- **Job:** view/filtered entries and start study/management in context.
- **Must display:** name, filter summary, live count, entry list with entry preview (key fields, media/TTS icons), actions Quick revise, New course, Edit filter, Add entry; empty-explanation.
- **Actions:** open entry; quick revise; new course; edit filter; add entry prefilled with collection target; back.
- **States:** populated; filtered empty with explanation/actions; offline; entry deletion/refresh; pending draft related not included until saved.
- **Interaction rules:** dynamic membership updates immediately; Quick revise preserves collection context.

### S9 — Filter builder (create/edit collection)

- **Job:** create or edit a live filter collection with confidence.
- **Must display:** entry type selector (locked/change warning when editing), condition rows with add/remove (tags all/any/none, field presence, value match, text search), live matching count and sample entries, name field, Save/Cancel, validation/warnings for type change.
- **Actions:** add/remove conditions; set tag/field/value operators; live-preview sample; save; cancel (confirm dirty); save current filtered All entries as collection.
- **States:** no conditions (matches all of type), zero matches warning, many matches count, invalid condition, editing existing with type change warning, offline local compute.
- **Interaction rules:** count/preview update immediately; save requires name; entry type change warns/does not silently drop rules.

### S10 — Entry detail / edit + duplicate warning

- **Job:** inspect and edit one entry directly.
- **Must display:** entry type label; field rows with ordered values and add/remove/reorder; media preview/record/replace; TTS speaker and playing state; tags; "Also in these collections"; Save/Done; Delete action; duplicate warning dialog/sheet when applicable; unsaved-change prompt.
- **Actions:** edit values/tags/media; add value; speak; open collection; save/done; duplicate Open existing/Add anyway; delete (confirm); discard changes.
- **States:** clean; dirty; validation missing required value; saving; duplicate warning; deletion confirmation; offline local save; TTS unavailable explanation.
- **Interaction rules:** single editable screen; direct editing; explicit save/done with unsaved guard; collection list is informational, not manual membership.

### S11 — Entry type manager & builder

- **Job:** define and safely evolve entry types.
- **Must display:** list of entry types with usage counts/entry counts; create from starter templates or blank; builder field list with drag reorder, field kind, required toggle, speakable/language/voice for text; removal/change guards and explanatory warnings; Save/Cancel.
- **Actions:** add field; reorder; edit label/kind/required/speakable; remove field (confirm with impact copy); create from template; save.
- **States:** new type; existing in-use type; adding required field blocked with explanation; promoting optional field possible only when all entries filled; remove/change kind warnings with counts/rules references; offline.
- **Interaction rules:** stable field IDs under renames; guardrails from product plan enforced with clear messages; no silent data loss.

### S12 — Courses list

- **Job:** see course status and start/manage quickly.
- **Must display:** course cards with name, status/next due, time estimate, progress/streak hint, pause state; one-tap Start on due; affordance to open detail; New course action; empty state.
- **Actions:** start due; open detail; create course; maybe filter active/paused.
- **States:** due; not due (next date); paused; multiple courses; empty; offline.
- **Interaction rules:** due card Start one tap; rest of card opens detail; status obvious with text+icon.

### S13 — Course detail

- **Job:** inspect, start, boost, edit, pause/end one course.
- **Must display:** status/due, next due/reminder, selection strategy, plain-language rule summaries, new-item/session pacing, progress/stats/history summary, Start (when due), Quick boost, Edit rules, Pause/Resume, End.
- **Actions:** start scheduled session; quick boost (due items only); edit in prefilled builder; pause/resume; end (confirm); view session history/missed items.
- **States:** due; not due; paused; paused while due? (show paused); no progress yet; offline; AI ready/preparing note.
- **Interaction rules:** schedule edits apply next slot; pause confirms history kept; end confirms what stops/history retained.

### S14 — Course creation / Rule builder

- **Job:** guided configuration of content, rules, study plan with live preview and validation.
- **Must display:** step indicator (Content → Rules → Study plan for course; Content → Rules → Limit for quick setup); Content step with collection selector, optional filter/tags, live match count, MCQ feasibility warning; Rules step with rule cards showing plain-language composite prompt/answer summaries ("6× Flashcard: Thai script + Thai phonetic → English") and Add rule; focused rule editor with modality choice, ordered multi-select prompt/answer field pickers (first prompt field marked Primary; drag reorder; no labels in session), multi-value mode controls (only when needed), quota, new-item cap, distractor settings (library/collection/AI batch + count/fallback); live example question preview using exact composite prompt/answer rendering; validation errors; summary step fields (name, strategy SRS/cycle, time budget, cadence, reminder, end) + estimated session length; Save/Cancel.
- **Actions:** add/edit/remove rule; reorder; change modality/fields/modes; reorder prompt/answer fields; adjust quotas/caps; live preview; next/back; save; cancel with dirty confirm.
- **States:** no matching entries (preview placeholder + prompt to adjust collection/filter); insufficient MCQ distractors warning; missing prompt/answer fields; more than one `each` field validation error; many entries missing a selected optional prompt field hint; AI distractors note; prefilled edit mode; dirty; validation near the offending field.
- **Interaction rules:** guided steps, defaults prefilled; field selection lives in the rule (no per-session override); live example preview remains visible/expandable while editing key rule fields so changes can be compared (side-by-side on unfolded foldable/tablet); preview shows primary/supporting hierarchy, omitted missing fields, answer blocks/media/TTS controls; AI never called during setup; preview uses real matching entry; validation inline; summary estimate notes actual session may be shorter when fewer due/new items are available; quick revision reuses steps 1–2 + limit; fold/unfold preserves current step, field values, preview, and scroll.

### S15 — Quick Revision setup & Quick boost

- **Job:** start quick cram from collection with minimal setup; boost due items from a course without touching schedule.
- **Must display (cram):** collection preselected, optional filter chips, rule summary prefilled default/last-used, Edit rules link, time chips (5/10/15/custom) or item count, Start, Save as course option; preparing state note if AI distractors.
- **Must display (boost):** course name, due count, time/item limit choices, Start boost; note that scheduled session is untouched.
- **Actions:** change filter; edit rules (full builder); choose limit; start; save as course (cram).
- **States:** collection empty; AI preparing; last-used vs default rule indication; boost with zero due (disabled/explain); offline AI fallback.
- **Interaction rules:** remembered rule always visible; Start immediate except AI batch prep; quick sessions ephemeral; boost writes back SRS only.

### S16 — Study session player

- **Job:** focused flashcard / multiple-choice session with deliberate feedback and recovery.
- **Must display:** top progress `n/N`, optional time budget, rule/modality label, close; composite prompt rendering ordered prompt fields (first primary/prominent, later supporting, no labels; missing optional fields omitted; media/TTS controls inline); flashcard states (front with Show answer/tap; back with all answer fields in order + Again/Hard/Good/Easy); MCQ complete answer blocks per option (deduped/shuffled; media/long single-column), locked selection, feedback (icon+text, correct answer/context, plain-language outcome), Next; overflow/undo plus brief post-grade Undo affordance when safe; AI preparing screen when batch generating; resume prompt with session name, answered/remaining counts, Resume / End session (keep progress).
- **Actions:** reveal; play/replay audio/TTS; grade; select option; next; undo; close/end (confirm keeps progress); resume.
- **States:** loading/preparing AI distractors; composite prompt with some fields missing; front/back; MCQ unselected/selected correct/selected wrong; media/long-content options; undo available/used; time budget warning; offline; session interrupted/resume; exit confirm; foldable cover/unfolded/tablet layouts.
- **Interaction rules:** no navigation/capture; prompt fields ordered with first primary (reorder only in rule builder); auto-play at most one prompt field per card (first playable prompt field with a value in configured order), other media/TTS manual with replay; buttons advance immediately for flashcards, explicit Next for MCQ; feedback not color-only and avoids raw SRS rating labels (quick cram has no SRS state; SRS courses auto-grade Good/Again internally); answered progress preserved on exit; resume prompt appears next open; tablet and unfolded foldable session content stays centered at a comfortable max-width rather than stretching across the screen; fold/unfold mid-question preserves current card, reveal/selected answer, timer, undo, and answered progress without reload.

### S17 — Session summary

- **Job:** confirm outcome and next steps.
- **Must display:** completion state (course scheduled / quick cram / boost), accuracy, time, answered count, missed items list (tappable), actions Done/Back to Today, Review missed (if applicable), Save as course (quick cram only), Retry/discard quick session if exited early.
- **Actions:** tap missed entry; done; save as course; retry; resume if partially completed.
- **States:** full completion; early exit; time-budget end; boost (note schedule untouched); AI fallback notice if used.
- **Interaction rules:** clear status outcomes; no accidental duplicate saves.

### S18 — Sync status & conflict review

- **Job:** make sync state legible and resolve conflicts safely.
- **Must display:** ambient status chip; Sync screen with configured state/setup, last synced, Sync now, pending changes/media, error detail/retry; conflict banner/count; conflict review with card per conflicted record showing device + timestamp labels, changed fields expanded with local vs remote values and unchanged fields collapsed, actions Keep local/Keep remote/Keep both (where applicable), explicit apply-to-all-conflicts control, remaining count, completion state; non-conflicting sync status note.
- **Actions:** Sync now; setup/edit S3; retry; open conflict; choose resolution per record; apply to all; finish.
- **States:** unconfigured; synced; syncing; offline; error/retry; conflicts pending; resolving; conflict copy created; multiple conflicts; resolved.
- **Interaction rules:** manual conflict resolution explicit; non-conflicting records sync separately; no data loss; secrets never shown; Keep both unavailable for record kinds where duplication is not meaningful; bulk apply is a deliberate choice and clearly lists which conflicts it affects; tablet landscape and unfolded foldable may show conflict list beside selected diff detail, with the same per-record and apply-to-all behavior; fold/unfold preserves selected conflict and resolution state.

### S19 — Settings & Connections

- **Job:** central place for optional services, preferences, data tools, and information.
- **Must display:** sections Connections (S3 sync status/setup/test; AI provider base URL, masked key, model fields, default language, TTS voice, test status), Capture/Study preferences (defaults, TTS playback, reminders), Data (Captures Inbox shortcut, Import/Export, cache/storage), Entry types, About/sync status; explanatory status `Not configured / Connected / Error`.
- **Actions:** configure/test connections; edit preferences; open data tools; export/import; manage entry types; sync now.
- **States:** saved secrets masked; error/test failure messages; AI unconfigured; S3 unconfigured; offline; deep link from contextual setup banners.
- **Interaction rules:** no dead ends; keys secure/masked; toggles/choices apply immediately or with Save per section consistently (document behavior in wireframe).

### S20 — Onboarding / first-run

- **Job:** get new user to first entry quickly with minimal setup.
- **Must display:** short welcome/value statement; entry type selection from starter templates (e.g. Thai vocabulary, sentence, Q&A, blank) with brief descriptions; optional Connections step (AI + S3) with skip; landing into Collect workspace with automatic "All <entry type>" collection and empty-state capture prompt; contextual hints later.
- **Actions:** choose template/create blank; connect services or skip; start first capture; finish.
- **States:** template selected; custom blank; skipping connections; back within onboarding (preserve choices); offline.
- **Interaction rules:** infrastructure setup never blocks first entry; onboarding skippable; no long feature tour.

### S21 — Import/Export flow

- **Job:** move data in/out safely.
- **Must display:** export scope/format selection + share/save; import file picker → entry type selection/creation → column mapping → preview table of valid/skipped/duplicate rows → confirm → result report.
- **Actions:** choose file; map columns; adjust type; confirm import; cancel; export.
- **States:** invalid file; missing required mapping; duplicate/skipped preview; partial report; success; offline.
- **Interaction rules:** preview before write; cancel leaves library unchanged; report errors clearly.

---

## 6. End-to-end flows

### Flow 1 — First open to first study
1. Launch onboarding; choose starter entry type or blank.
2. Optionally connect AI/S3 or skip.
3. Land on Collect workspace with auto "All <type>" collection and empty-state capture prompt.
4. Add first entry via Text/Photo/Audio; after save, contextual hints offer Create collection/filter and Start Quick revise/New course.
5. From Today/collection, start Quick revise or create a course → session player → summary.

### Flow 2 — Quick manual text capture with filtered collection target
1. From launch tap Text.
2. Target header shows recent/target collection; change if needed; requirements appear inline.
3. Fill fields, add tags/values, satisfy or ignore requirement; Save or Save & add another.
4. If requirement unsatisfied, non-blocking notice explains library save vs collection membership; entry saves immediately.
5. If duplicate detected, warning with Open existing / Add anyway.

### Flow 3 — Photo capture: quick accept and manual region refine
1. Tap Photo capture → take/import photo.
2. Processing progress; vision returns detected regions + drafts all selected.
3. Tap unwanted regions/drafts to deselect; drag around missed word; region-specific loading; edit text/fields.
4. Crop vs full photo toggle; Save selected (or Keep in Inbox).
5. Entry saved; appears in matching collections; if offline, queued in Inbox with retry.

### Flow 4 — Audio capture and clip trimming
1. Tap Audio capture → record/import; permission prompt if needed; timer/pause/stop/cancel.
2. Processing: transcription with timestamps → draft cards with ranges and play.
3. Open Trim on a card → focused waveform sheet: drag handles, loop/play, split/merge; save trim.
4. Edit fields; Save selected or Keep in Inbox; offline recordings queue.

### Flow 5 — Build a smart collection
1. Collections hub → New collection.
2. Choose entry type; add condition rows (tags/field presence/value/text); live count and samples update.
3. Save with name. Collection appears in hub; filtered All entries view can also be saved as collection.
4. Open collection → Quick revise / New course / Add entry in context.

### Flow 6 — Create a daily mixed-modality SRS course
1. New course from collection (or Courses).
2. Content step: collection + optional filter; live count; warning if too few distractors.
3. Rules step: add rule 1 (flashcard, prompt Thai script, answer English, quota 6, new cap 3); live preview; add rule 2 (multiple choice, prompt Audio random, answer Thai script, quota 4, new cap 2, distractors library/AI batch, count 4); validation.
4. Study plan: SRS strategy, time budget optional, daily cadence, reminder 09:00, ongoing; summary estimate; Save.
5. Course appears in Courses and Today if due.

### Flow 7 — Daily study session, interruption, and summary
1. Today due card → Start.
2. Session full-screen progress/time; audio prompt auto-plays; flashcard reveal → grade advances; MCQ select → feedback stays until Next.
3. Undo available in overflow; close confirms answered progress kept; app interruption allows resume prompt.
4. Time budget ends cleanly after current question; summary with accuracy/time/missed; Done/Back to Today.

### Flow 8 — Quick Revision cram
1. Collection → Quick revise.
2. Sheet preselects collection; optional filter; rule summary from default/last-used; Edit rules opens guided builder; choose 5 min or item count; Start.
3. AI distractors: preparing state then session; failure → fallback notice + library distractors.
4. Summary; optional Save as course; no course progress written.

### Flow 9 — Course quick boost
1. Course card/detail/Today → Quick boost.
2. Sheet shows due count; choose limit; Start.
3. Session uses course rules on due items only; answers write back.
4. Summary notes scheduled session still unchanged; scheduled session later shows remaining due items + new cap.

### Flow 10 — Sync conflict resolution
1. Edit offline on two devices; auto sync on reconnect detects conflicts.
2. Persistent banner "Needs attention · N conflicts" → conflict review.
3. Each record card shows local vs remote diff; choose Keep local / Keep remote / Keep both; or apply-to-all.
4. Resolve; completion state; non-conflicting records already synced; sync chip returns Synced.

### Flow 11 — Optional services and failure recovery
1. Unconfigured AI: first Photo/Audio capture or TTS action shows contextual setup (Configure / Continue without AI / Keep locally); manual entry still works.
2. Offline capture queues in Inbox; reconnect retries; failure shows Retry/Cancel.
3. AI distractor batch fails → fallback to library distractors with notice; TTS failure non-blocking with replay/disable explanation.

---

## 7. Canonical sample data and scenarios for wireframes

Use this consistent sample across wireframes so states and copy feel real:

- **Entry type:** `Thai vocabulary` — fields: `Thai script` (required, text, speakable `th`), `Thai phonetic` (text), `English` (required, text, multi-value), `Audio clip` (audio, multi-value), `Picture` (image, multi-value). Tags: `food`, `basic`, `greeting`.
- **Entries:**
  - น้ำ — English `water`, `liquid`; tags `food`, `basic`; has picture and audio.
  - ขอบคุณ — English `thank you`; tags `greeting`, `basic`; has audio and TTS-speakable script.
  - ผัดไทย — English `pad thai`; tags `food`, `basic`; has picture.
- **Collections:**
  - `All Thai` — entry type Thai vocabulary (no filter).
  - `Thai food` — filter `tag has all food`.
  - `Thai with pictures` — filter `Picture has at least one value`.
- **Courses:**
  - `Thai daily 10` — due now, ~8 min: 6× flashcard Prompt Thai script (primary) + Thai phonetic → English (new cap 3); 4× multiple choice Prompt Audio (random) → Answer Thai script (new cap 2, distractors library count 4, AI batch optional); daily 09:00; ongoing. Used for composite-prompt wireframes (R6/RT3/X6/X7/XT4).
  - `Thai listening` — next due tomorrow 09:00; maybe paused state example.
- **Capture Inbox examples:** one photo draft `ต้มยำ / tom yum` with crop region; one queued audio recording offline; one failed AI job with Retry.
- **Sync example:** two conflicted entries (one local English edit vs remote Picture change; one course rule quota change) to show conflict card/diff/apply-all.
- **Session examples:** flashcard น้ำ front with audio/TTS + Show answer; back `water / liquid` with 4 grade buttons; MCQ audio clip with options `water / liquid`, `thank you`, `pad thai`, `fire` with feedback state; AI preparing state; time budget warning.

---

## 8. Screen inventory and wireframe state checklist

| ID | Surface | Primary job | Required states for wireframe generation | Stories |
|---|---|---|---|---|
| S1 | Launch / Collect + Today | capture-first home + secondary study + status | empty fresh; due course; no due; offline/queued; conflict banner; AI unconfigured maybe | UX-01–03 |
| S2 | Capture target header/sheet | choose/remember target + filter requirements | collection filtered satisfied/unmet; entry type only; recent/pinned; non-blocking outside notice | UX-04–05 |
| S3 | Text capture | fast direct entry | blank; populated invalid; duplicate warning; saved confirmation; Save & add another | UX-06 |
| S4 | Photo capture & review | auto-detect + region/draft review | processing; detected all selected; toggled/clear; drag new region; per-region loading/error; crop/full toggle; offline queued | UX-07–09 |
| S5 | Audio capture & trim | record + transcript drafts + trim sheet | recording/paused/permission; processing; drafts; trim dirty; split/merge; offline queue | UX-10–11 |
| S6 | Capture Inbox | deferred/queued capture queue | empty; queued offline; processing; failed retry; ready; multiple | UX-12 |
| S7 | Collections hub | library home | empty; collections populated; search; entry types entry | UX-13 |
| S8 | Collection detail | filtered entries + study actions | populated; filtered empty explanation; offline; actions | UX-15 |
| S9 | Filter builder | create/edit live filter with preview | no conditions; live count/samples; zero match; type change warning | UX-14 |
| S10 | Entry detail/edit | direct edit + membership + duplicate | clean; dirty; validation; duplicate warning; delete confirm; TTS unavailable | UX-17 |
| S11 | Entry type manager/builder | schema guardrails | template pick; new type; in-use required block; promote required; remove field impact; kind-change blocked | UX-16 |
| S12 | Courses list | start/manage courses | due; not due; paused; empty | UX-22 |
| S13 | Course detail | inspect/start/boost/manage | due; not due; paused; no progress; actions | UX-22, UX-24 |
| S14 | Course/rule builder | guided rules + preview + plan | content; rules list with composite prompt summaries; rule editor preview (primary/supporting prompt fields, multi-answer blocks); field picker primary marker/reorder; validation errors incl. multiple `each`; missing optional field hint; study plan summary; AI batch note | UX-20–21, 34 |
| S15 | Quick revise setup + boost | fast cram/boost with limits | defaults; remembered rule with composite field summary; edit rules/field picker; time/item; AI preparing; zero due boost | UX-23–24 |
| S16 | Session player | focused study | composite prompt primary/supporting; missing optional field omitted; flashcard front/back composite answers; MCQ full answer-block options; selected/feedback; first prompt field autoplay/other controls manual; AI preparing; undo; time warning; exit confirm; resume | UX-25–26, 34 |
| S17 | Session summary | results + next actions | course beat; quick cram; boost; early exit; missed list | UX-27 |
| S18 | Sync status & conflict review | safe sync + manual conflicts | unconfigured; synced; syncing; offline; error; conflict cards; apply all; resolved | UX-28–29 |
| S19 | Settings & Connections | optional setup + prefs + data | unconfigured; connected; error/test fail; masked secrets; offline | UX-30 |
| S20 | Onboarding | starter setup + skip | template selection; connections optional; skip; first capture empty prompt | UX-31 |
| S21 | Import/export | safe data movement | export options; import mapping/preview; invalid file; completion report | UX-19 |
| FOLD | Foldable target (Galaxy Z Fold 6+) | cover + unfolded layouts & continuity | cover Home/capture; unfolded Home/photo/library/rule/session/conflict; fold/unfold mid-edit/session; half-folded fallback; large text | UX-33, UX-32 |

---

## 9. Deferred and not in this UX plan

- Pixel-level layout system, typography scales, brand identity, exact navigation chrome/tab bar composition (wireframe/layout decision, must satisfy §2).
- Visual/interaction design for deferred product features: image-occlusion quiz modality, typing/cloze inputs, pronunciation scoring, Anki `.apkg` import/export, sharing/publishing, bulk edit/merge-duplicates screen, client-side E2E encryption.
- Dedicated Flex Mode dual-half layouts for half-folded foldables (v1 treats half-folded posture as a constrained responsive window).
- Web-specific responsive/desktop interaction design beyond functional Expo fallback.
