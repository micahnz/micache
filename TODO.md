# TODO

RULE: Ignore this file, it is for the developer only, do not use it for context,
do not make changes to it.

---

Here are the most useful planning steps next, in order:

1. Walk the golden paths in wireframes before coding
   • Use docs/ux-plan.md to generate low-fidelity phone wireframes for the highest-value flows first:
   • Collect on launch → text/photo capture → filtered collection target
   • Photo drafts → region selection → Inbox review
   • Collection → Quick revise → session → summary
   • Collection → course builder with rule preview → daily due session → resume
   • Sync conflict review
   • Review them against the user stories and note gaps, missing states (offline, AI preparing, empty/error), or surfaces that feel too heavy. Then refine the UX plan before committing to layouts.
2. Create a phased roadmap and cut a true first vertical slice
   • v1 as described is broad. Break it into buildable milestones, each ending in something usable:
   • Phase 1 — Local collection core: onboarding, entry types, entries, collections/filters, entry editing, search, duplicate warnings.
   • Phase 2 — Manual revision: rule builder, flashcards/MC, quick revision, session player/summary, local stats.
   • Phase 3 — Courses & learning loop: FSRS scheduling, cadences, reminders, boosts, Today.
   • Phase 4 — Capture enrichment: photo OCR/regions, audio transcription/trimming, Capture Inbox, AI settings, TTS, AI distractors.
   • Phase 5 — Portability & sync: CSV/JSON import-export, S3 sync, conflict resolution, background queue.
   • Decide explicitly which phases must ship for your first personal-use build; don’t wait for all of v1 to start using it.
3. Write a technical architecture plan / ADRs
   • The docs settle product behavior, but implementation-shaping decisions remain:
   • Local database schema and migrations (SQLite/Expo SQLite), stable IDs, tombstones.
   • Rule/evaluation engine design (single module shared by courses, quick revision, boosts, previews).
   • FSRS implementation and state storage; time-zone/cadence calculations.
   • S3 layout: manifest, per-record change files, conditional writes, conflict detection, content-addressed media storage, download queue.
   • AI provider abstraction: vision, transcription, chat, TTS; retry/fallback/error mapping; offline job queue.
   • Native/Expo module requirements and whether a development build is needed (camera, image picker, audio recording, file system, notifications, secure storage).
   • Test strategy and deterministic fixtures using the canonical Thai sample data.
4. Turn the user stories into an executable backlog with acceptance tests
   • Convert each UX story into epics/tickets with:
   • linked story ID and screen spec reference,
   • acceptance criteria,
   • required states/fixtures,
   • manual QA checklist.
   • This keeps scope traceable and prevents losing states like queued captures, conflicts, AI fallback, or insufficient distractors.
5. Run technical spikes for the highest-risk areas early
   • Photo region/draft linking and crop attachment.
   • Audio recording + local clip extraction + waveform trim UI.
   • S3 conditional-write sync/conflict flow against a real bucket.
   • FSRS scheduling + cadence/time-budget session generation.
   • AI batch distractors/TTS latency with your chosen provider and caching.
   • Each spike should answer feasibility, latency/cost, and what UX assumptions need adjusting.
6. Decide a few remaining cross-cutting experience details before wireframes
   • Navigation chrome: exact tab/FAB arrangement satisfying the launch priority.
   • Theme/design tokens and minimum component set for wireframes → UI kit.
   • Notification permission and reminder timing copy.
   • Storage/cache limits and media compression targets.
   • Tablet adaptive rule scope (which surfaces get two-pane vs wider single column).

If you want to keep building the planning docs before any code, the best next deliverables would be a roadmap/milestone plan and a technical architecture plan, followed by a wireframe pass focused on the five golden flows.
