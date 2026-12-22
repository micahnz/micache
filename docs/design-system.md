# micache — Design System (v1)

> Implementation-oriented design baseline: brand identity, Solarized color tokens, typography (including Thai and Russian UI), spacing/layout, navigation chrome, iconography, motion/haptics, component inventory, accessibility acceptance checklist, and per-surface state matrix. Companion to `docs/product-description.md`, `docs/ux-plan.md`, `docs/technical-plan.md`, and `docs/wireframes/`.

---

## 1. Brand identity

- **Name:** `micache` (lowercase wordmark; not translated in any locale).
- **Visual direction:** calm paper/ink study tool on a **Solarized light/dark palette**; flat surfaces, clear borders, minimal elevation, no glassmorphism in v1.
- **Icon:** simple geometric stacked-card / lowercase “m” mark on Solarized `base03` (`#002b36`) background with `base3`/`base2` shapes and a small Solarized blue/cyan accent; must read at launcher sizes. Replace default scaffold assets in Phase 0/1.
- **Splash:** centered mark on Solarized `base3` (`#fdf6e3`) for light and `base03` (`#002b36`) for dark if Expo SDK 58 supports light/dark splash variants; otherwise `base3` paper with dark mark. No tagline/text.
- **Android adaptive icon / iOS icon:** same mark; foreground/background derived from Solarized base03/base3.
- **Personality:** quiet, trustworthy, study-focused; no celebratory/confetti decoration.

---

## 2. Color system — Solarized foundation + AA-safe semantic tokens

Raw Solarized accents are used for **non-text accents, icons, fills, charts, selection tints, and large text**; small text/links/status text use AA-safe Solarized-derived variants so contrast passes on both screen and alternate surfaces.

### 2.1 Raw Solarized palette

| Name | Hex |
|---|---|
| base03 | `#002b36` |
| base02 | `#073642` |
| base01 | `#586e75` |
| base00 | `#657b83` |
| base0 | `#839496` |
| base1 | `#93a1a1` |
| base2 | `#eee8d5` |
| base3 | `#fdf6e3` |
| yellow | `#b58900` |
| orange | `#cb4b16` |
| red | `#dc322f` |
| magenta | `#d33682` |
| violet | `#6c71c4` |
| blue | `#268bd2` |
| cyan | `#2aa198` |
| green | `#859900` |

### 2.2 Semantic tokens

```ts
// src/theme/tokens.ts (shape)
export const colors = {
  light: {
    bg: '#fdf6e3',              // base3
    surface: '#fdf6e3',         // base3
    surfaceAlt: '#eee8d5',      // base2
    surfacePressed: '#e4dcc6',
    text: '#073642',            // base02 (12.05:1 on base3)
    textMuted: '#566c73',       // AA-safe Solarized base01 variant (5.14:1 on base3, 4.52:1 on base2)
    textDisabled: '#657b83',    // base00; non-essential/disabled only (4.13:1)
    border: '#586e75',          // base01; ≥3:1 UI boundary on base3/base2
    borderSubtle: '#93a1a1',    // base1; decorative dividers only
    primary: '#073642',         // base02 fill
    onPrimary: '#fdf6e3',       // base3 text (12.05:1)
    primaryPressed: '#002b36',
    primarySoft: '#eee8d5',     // with text base02
    accent: '#268bd2',          // raw Solarized blue for non-text/large
    accentText: '#056ab1',      // AA-safe blue text/link (5.26:1 base3, 4.63:1 base2)
    success: '#5b6f00',         // AA-safe green text (5.24:1 / 4.61:1)
    warning: '#8a5e00',         // AA-safe yellow text (5.29:1 / 4.66:1)
    danger: '#c91f1c',          // AA-safe red text (5.27:1 / 4.64:1)
    info: '#056ab1',
    focusRing: '#056ab1',
    focusHalo: '#fdf6e3',
  },
  dark: {
    bg: '#002b36',              // base03
    surface: '#073642',         // base02
    surfaceAlt: '#0b3f4c',
    surfacePressed: '#0f4a59',
    text: '#eee8d5',            // base2 (12.25:1 on base03, 10.61:1 on base02)
    textMuted: '#93a1a1',       // base1 (5.61:1 on base03, 4.86:1 on base02)
    textDisabled: '#839496',    // base0; non-essential/disabled only
    border: '#839496',          // base0; ≥3:1 on base03/base02
    borderSubtle: '#586e75',    // decorative only
    primary: '#eee8d5',         // base2 fill
    onPrimary: '#002b36',       // base03 text (12.25:1)
    primaryPressed: '#fdf6e3',
    primarySoft: '#073642',
    accent: '#268bd2',
    accentText: '#3ca1e8',      // AA-safe blue text (5.33:1 base03, 4.62:1 base02)
    success: '#90a40b',         // AA-safe green text (5.36:1 / 4.64:1)
    warning: '#c0940b',         // AA-safe yellow text (5.35:1 / 4.63:1)
    danger: '#ff6966',          // AA-safe red text (5.34:1 / 4.62:1)
    info: '#3ca1e8',
    focusRing: '#3ca1e8',
    focusHalo: '#002b36',
  },
} as const;
```

- Additional Solarized accent variants (AA-safe on both screen and alt surfaces): light blue `#056ab1`, cyan `#00746b`, green `#5b6f00`, yellow `#8a5e00`, orange `#ba3a05`, red `#c91f1c`, magenta `#c0236f`, violet `#5a5fb2`; dark blue `#3ca1e8`, cyan `#34aba2`, green `#90a40b`, yellow `#c0940b`, orange `#f57540`, red `#ff6966`, magenta `#fd60ac`, violet `#8e93e6`.
- **Usage rules:**
  - Normal text ≥4.5:1; large text ≥3:1; UI component boundaries/icons/focus indicators ≥3:1 against adjacent colors.
  - Raw Solarized accents (`blue/cyan/green/yellow/orange/red/...`) are for fills, icons, charts, borders, selection tints, and large text; use semantic AA-safe tokens for small text/links/status labels.
  - Primary buttons use high-contrast ink fills (light: base02 + base3; dark: base2 + base03) rather than raw blue fill with small text.
  - Correct/incorrect and statuses always pair color with icon + text (`✓ Correct`, `✕ Wrong`, status label); never color alone.
  - Text over media requires a scrim or solid backing to maintain contrast.
  - Focus indicator: 2px Solarized blue/cyan ring + 2px contrast halo (`focusHalo`) so it is visible on any surface.
- **Appearance:** Settings → Appearance: **System (default) / Light / Dark**; follow system via `useColorScheme`; dark mode uses Solarized base03/base02 (not pure black).

---

## 3. Typography

### 3.1 Fonts

- **UI/Latin/Cyrillic:** platform system font (iOS San Francisco, Android Roboto) — full Latin/Cyrillic coverage including Russian UI.
- **Thai:** system Thai fonts (Android Noto Sans Thai / iOS Thonburi); no bundled font in v1. Dedicated Thai text styles:
  - No uppercase/letter-spacing transforms on Thai text.
  - Taller line-height (~1.4–1.5) and min readable size ≥15sp for Thai prompts/entries.
  - Mixed Thai+Latin content wraps naturally; avoid truncating Thai words with ellipsis where meaning matters.
- Bundle a Thai-capable brand font later only if cross-device consistency requires it.

### 3.2 Type scale

| Token | Size/Line-height | Weight | Use |
|---|---|---|---|
| `display` | 28 / 34 | 700 | Onboarding/hero titles |
| `title` | 20 / 26 | 700 | Screen/section titles |
| `heading` | 17 / 23 | 600 | Card/section headings |
| `body` | 15 / 21 | 400 | Default body, forms, lists |
| `bodyStrong` | 15 / 21 | 600 | Emphasis/labels |
| `label` | 13 / 18 | 600 | Field labels, chips, metadata |
| `caption` | 11 / 15 | 400 | Captions/helper text (non-essential only) |
| `thaiPrompt` | 26 / 36 | 700 | Flashcard Thai prompt |
| `thaiBody` | 16 / 24 | 400 | Thai entry fields |

- Dynamic type: allow system scaling; test at 200%; critical actions/labels must not clip — layouts wrap/scroll instead of truncating.
- Dates/times/numbers via `Intl` formatting; no hardcoded locale formats.

---

## 4. Localization (i18n)

- **Locales day 1:** `en` (English, default/fallback) and `ru` (Russian).
- **Stack:** `expo-localization` + `i18next`/`react-i18next`; resource files `src/i18n/locales/en.json`, `src/i18n/locales/ru.json`; all UI strings keyed from the first screen — no hardcoded UI copy.
- **Language setting:** Settings → Language: **System (default) / English / Русский**; resolves device locale via `expo-localization`; language changes apply immediately without reload; missing keys fall back to English.
- **Pluralization/formatting:** Russian plural forms via i18next suffixes (`_one/_few/_many/_other`) and `Intl.PluralRules`/`Intl.DateTimeFormat`/`Intl.NumberFormat`; interpolate variables with escaping. Example: “1 entry / 2 entries” → “1 запись / 2 записи / 5 записей”.
- **Layout QA:** Russian strings often 20–30% longer than English; test screens at `ru` with 200% text scale, compact cover display, unfolded foldable, and tablet.
- **Scope:** app name `micache` not translated; content fields/user data are language-agnostic (Thai script still rendered with Thai styles); AI prompts/output language independent of UI locale; no RTL layout work in v1 (deferred).

---

## 5. Spacing, sizing, radius, elevation

- **Spacing scale (4pt):** `4 / 8 / 12 / 16 / 24 / 32 / 48`.
- **Screen padding:** 16px compact, 24px medium/expanded; section gap 24px; card padding 12px compact / 16px wide; list row min-height 52px; controls min-height 44px.
- **Widths:** single-column forms/lists max **720px**; centered study session max **560px**; photo/entry previews may fill up to 720px; two-pane shells full width with 24px outer gutter, 16–24px gap, pane minimums **320dp primary / 280dp secondary**.
- **Radii:** `6` inputs/chips, `12` cards/buttons? (buttons 10), `16` sheets/dialogs, `999` pills/FAB. Use consistent tokens: `radiusSm 6`, `radiusMd 12`, `radiusLg 16`, `radiusPill 999`.
- **Borders:** 1px using Solarized border tokens; avoid heavy borders/shadows.
- **Elevation:** flat by default; shadow only for FAB, sheets, dialogs (small soft shadow); no glassmorphism v1.
- **Touch targets:** minimum 44×44pt (hitSlop allowed if visual is smaller); ≥8px separation for adjacent small controls.

---

## 6. Motion and haptics

- **Motion tokens:** `fast 120ms`, `normal 180ms`, `slow 240ms`; ease-out for entrances, ease-in for exits. Functional motion only:
  - Sheets/dialogs slide/fade ~180–220ms.
  - Flashcard reveal crossfade/flip ~160–200ms.
  - MCQ selection/feedback instant-to-150ms; progress/timer updates smooth but non-distracting.
  - No confetti, looping, or decorative animations; animations never block input.
- **Reduced motion:** honor `AccessibilityInfo.isReduceMotionEnabled`; replace transforms with instant/crossfade; no motion required to understand state.
- **Haptics (`expo-haptics`):** subtle only on deliberate actions — flashcard grade tap (light impact), MCQ option select (light), correct/wrong feedback (gentle success/warning; no harsh buzz), destructive confirm (light). No scroll/typing/ambient sync haptics. Settings → Preferences → **Haptic feedback** toggle (default on); respect platform settings where possible.

---

## 7. Navigation chrome and iconography

- **Bottom tabs (all layout classes):** `Home`, `Library`, `Courses`, `Settings` with icon + label using Expo Router NativeTabs. Icons: `@expo/vector-icons` Ionicons (verify SDK 58 availability): `home-outline/home`, `library-outline/library`, `school-outline/school`, `settings-outline/settings`; 24px tab icons.
- **Global Capture FAB:** pill/FAB (`add`/camera icon + accessible label “Capture entry”) anchored bottom-right above tab bar with 16px edge offset + bottom safe inset; visible on Home/Library/Courses; hidden in Settings, full-screen sessions, camera, AI-processing screens; opens `/capture` modal sheet.
- **Top app bar per screen:** title + contextual actions (Home: sync chip/Inbox; Library: Search/New collection; Courses: New course; Settings: none; detail screens: Back + primary/overflow). Titles use `title` style; one primary action max in bar.
- **Back/deep links:** native back gesture/button; unsaved-edit/exit confirmations as planned; `micache://` deep links map to routes; selected collection/course/conflict preserved in route params across fold/unfold.
- **Full-screen sessions:** hide tabs/FAB; centered max-560px content; grade bar fixed bottom; close confirms keeps answered progress.
- **Iconography:** one consistent Ionicons family; sizes 20px inline / 24px nav/actions; icons paired with text for primary actions/status where space allows; never icon-only for destructive/critical status; decorative icons hidden from screen readers; color-independent status icons/text.
- **@expo/ui / native pickers:** use where they fit Expo SDK 58 (date/time pickers, system dialogs); custom in-repo primitives elsewhere.

---

## 8. Responsive, foldable, and safe-area rules

- **Window classes:** compact `<600dp`, medium `600–839dp`, expanded `≥840dp`; use `useWindowDimensions()`, never device-model checks.
- **Orientation:** `orientation: "default"`; no orientation lock; phone landscape is responsive but not a separate design pass; `expo-screen-orientation` only for a specific temporary need.
- **Two-pane:** medium/expanded use master-detail where both panes fit (primary ≥320dp, secondary ≥280dp); otherwise single-column with wider max-width. Two-pane surfaces: Home (Collect + Today), Library hub + detail, Photo canvas + drafts, Rule editor + preview, Conflict list + diff. Study sessions stay centered, never split.
- **Safe areas/insets:** `react-native-safe-area-context` on every screen; sheets/action bars/FAB respect bottom inset; session controls respect top/bottom insets; keyboard/IME resize keeps focused field visible (forms scroll; no fixed-height forms).
- **Reflow vs scroll:** all primary screens scroll vertically; two-pane panes scroll independently; photo canvas collapses/pins compact, side-by-side medium/expanded; rule preview collapsible/stacked compact, side-by-side medium/expanded; long question/answer scrolls inside centered session column with fixed grade bar; bottom sheets reposition or become centered dialogs when constrained.
- **Fold/unfold continuity:** folding/unfolding, rotation, multi-window resizing preserve route/back stack, scroll, form/draft values, open sheet/dialog, capture selections/processing state, and session state (question, reveal/answer, timer, undo, answered progress); no reload. Half-folded/Flex Mode = constrained responsive window in v1; dedicated dual-half layouts deferred.
- **Breakpoints for max widths:** single-column 720px, session 560px, two-pane full width with gutters; foldable cover ~360dp-class is the narrowest compact test target.

---

## 9. Component inventory

All components live in `src/components/ui/` (or feature-specific composition) and consume tokens + i18n strings; states below must be supported.

### 9.1 Composite prompt and answer rendering rules

- **Prompt stack:** ordered prompt fields render as one vertical stack. First prompt field is **Primary** (prominent; e.g. `thaiPrompt` for Thai script/large text, media controls sized as primary); subsequent fields are **Supporting** (smaller/muted `body`/`bodyStrong`), separated by 8–12px. No field labels appear in the session.
- **Missing fields:** optional prompt fields with no values are omitted without gap/placeholder; if the primary field is missing, the next available field takes primary prominence. If no prompt field or no answer field has a value, no card is shown.
- **Media/TTS:** field kind determines control — image/video preview, audio play/replay range, speakable text speaker button. At most one prompt field auto-plays per card (first playable field with a value in configured order); all other controls are manual and labeled.
- **Answer block:** answer fields stack in order (first primary, later supporting) on flashcards and on MCQ options. Short answer fields may inline on one line (`น้ำ — water / liquid`); long/media options wrap or show thumbnails/play controls; media/long options stay single-column. Correct/wrong feedback always uses icon + text + color.
- **Rule builder preview:** uses the exact same prompt/answer renderer at reduced scale so configured order/hierarchy/missing-field behavior is visible before saving.
- **Direction changes:** reordering prompt fields visually changes only which field is primary; support a subtle note in rule builder that field set changes start a new progress direction (reorder/mode changes preserve progress).



| Component | Variants / states | Notes / accessibility |
|---|---|---|
| Button | primary, secondary, ghost, danger, small/block; pressed/disabled/loading | min 44pt height; accessible label; loading keeps width/label; no icon-only primary |
| IconButton | default/ghost/danger; 44pt target | requires `accessibilityLabel`; hitSlop if visual smaller |
| FAB / Capture action | default, pressed; hidden states | pill or circular; label “Capture entry”; bottom-right safe inset |
| Chip / Tag | static, selectable/removable, add (`+`), filter summary | 44pt target row or hitSlop; selected state uses border/fill + check, not color only |
| Card | default, strong/selected, soft, status (success/warn/danger) | 1px border, radius 12; tappable card has accessible role/label |
| ListRow | default, selected, disabled; leading/trailing slots | min-height 52px; selection indicator + accessible state |
| Input / Textarea | default, focused, invalid, disabled, with helper/error; multi-value row | label associated; error text + icon; focus ring; keyboard/IME behavior |
| Stepper | value with −/+ buttons | accessible increment/decrement labels; min 44pt buttons |
| SegmentedControl | 2–4 options; selected | accessible radio/tab roles; label text not truncated |
| Picker / Sheet | bottom sheet (compact), centered dialog (wide/constrained) | focus containment, return focus on close; drag handle not sole affordance; safe inset |
| Dialog | confirm, destructive, unsaved, conflict choice | `accessibilityViewIsModal`; title/body/actions; cancel/secondary order consistent |
| Banner | info, warn, danger, success; action button; dismiss | persistent issues; live-region announce when appearing; text + icon |
| Toast / Snackbar | transient confirmation/undo | short-lived, accessible live region; not sole error mechanism |
| EmptyState | illustration/glyph optional, title, body, primary/secondary actions | explain job + next action; no dead ends |
| ProgressBar / Skeleton | determinate/indeterminate; AI processing only | accessible progress label; local data no fake spinner |
| StatCard | value, label, trend history optional | numbers via Intl; labels readable |
| GradeBar | Again/Hard/Good/Easy; disabled/pressed | 44pt targets; accessible labels include grade name; fixed bottom in session |
| MCQOption | unselected/selected/correct/wrong/disabled; image/audio variant | icon + text feedback, not color only; accessible role/state; large tap area |
| Waveform / TrimSheet | static/playing/trim handles/split-merge | handles have accessible increment/decrement/time labels; loop preview; large targets |
| PhotoCanvas / RegionOverlay | photo with detected/selected regions, drag-new, loading/retry | zoom/crop controls accessible; selected count text; collapse/pin control labeled |
| ConflictDiffCard | local/remote/both; per-record diff | device/timestamp labels; unchanged collapsed; actions reachable |
| MediaPicker | image/audio/video picker sheet, record/replace/remove | permission states; platform picker integration; no dead ends |
| Banner/Status chip | synced/syncing/offline/needs attention/error | text + icon; tappable to sync screen; not color only |

---

## 10. Accessibility acceptance checklist

- **Contrast:** normal text ≥4.5:1; large text ≥3:1; UI components/icons/borders/focus indicators ≥3:1 against adjacent colors; no text baked into images; text over media uses scrim/solid backing.
- **Targets/layout:** ≥44×44pt touch targets (hitSlop allowed); ≥8px separation for adjacent small controls; no orientation lock; at 200% system text scale no critical actions/labels clipped (scroll/wrap instead of truncate).
- **Screen readers:** labels/roles/hints on all controls; screen headings/landmarks; live-region announcements for MCQ feedback, grading/session transitions, timer warnings, sync/conflict banners, AI preparing/failure; decorative icons hidden; modal/sheet focus containment and return focus; route changes announce screen title.
- **Keyboard/Switch/focus:** logical reading/focus order; visible focus ring (2px Solarized blue/cyan + halo); external keyboard/switch access for primary actions; no keyboard trap; predictable focus after dialogs/Next card.
- **Color/motion:** status and correct/incorrect always icon+text; reduced-motion respected; haptics optional via Settings.
- **Verification:** automated token contrast checks + RNTL accessibility queries/labels in component tests + manual TalkBack (Android/foldable) and VoiceOver (iOS) smoke pass each phase; no formal third-party WCAG audit in v1.

---

## 11. State taxonomy and per-surface state matrix

### 11.1 Global state treatments

- **Empty:** `EmptyState` component explaining the surface's job + next action(s); never just “Nothing here”.
- **Loading:** skeleton/spinner only for remote/AI work; local lists render immediately. Progress with cancel for AI/processing.
- **Error:** persistent `Banner` or inline field error; state what failed, whether data is safe, and Retry/Fallback/Open settings actions.
- **Offline:** status chip/banner; local features remain enabled; queued counts visible.
- **Partial/queued:** per-item state rows (`Queued/Processing/Ready/Failed`), progress indicators, retry/cancel.
- **Conflict:** persistent banner + dedicated review; per-record choices + apply-all.
- **AI preparing/fallback:** pre-session preparing screen with cancel/fallback; fallback notice banner in session; unconfigured contextual setup sheet.
- **Success/confirmation:** toast/snackbar or inline notice; undo where practical.
- **Destructive/unsaved:** dialog with consequences + Cancel/Confirm; answered progress retained on session exit.

### 11.2 Per-surface checklist

| Surface | Required states & treatment |
|---|---|
| S1 Home / Collect + Today | fresh empty (EmptyState + capture prompt); populated; no collections (entry-type target + New collection emphasis); no courses (Today light prompt); all caught up; multiple due (one card + “+N more due”); first-entry hints; resume prompt dialog; offline banner + Inbox badge; conflict/error banner; AI unconfigured chip; foldable cover/unfolded layout. |
| S2 Capture target selector | recent/pinned target; entry-type only; filtered collection with unmet requirements (inline chips, non-blocking); no recent collections (EmptyState + New collection shortcut); saved-outside notice; sheet repositioned/dialog on wide. |
| S3 Text capture | clean; validation errors inline; duplicate warning dialog (Open existing / Add anyway / Cancel); saving/offline confirmation; saved-outside notice + one-tap fix; dirty cancel confirm; keyboard/IME resize; 200% text. |
| S4 Photo capture & review | start/camera/import; permission prompt/denied recovery; processing progress/cancel; offline queued; failure Retry/Open manually; review all-selected default; toggled/excluded; drag-new region loading/error; zero selected; crop/full-photo; target requirements per draft/batch; saved confirmation; collapse/pin canvas. |
| S5 Audio capture & trim | permission prompt/denied; recording/paused; import file/error; processing/queued/failure+retry; draft review (all selected); per-draft requirements; trim dirty cancel; split/merge; non-destructive range playback; offline queue; long-recording chunking indication. |
| S6 Capture Inbox | empty explanation; ready; queued offline; processing; failed with Retry/Cancel/Open manually; partial processing; badge counts; no auto-save. |
| S7 Collections hub | populated cards/counts; empty with entries (explain live filters); fresh empty library (capture/import); search active; zero-result collection card; offline; collection actions sheet (rename/duplicate/delete confirm blocked if referenced by non-ended course). |
| S8 Collection detail | populated; long list/search/sort active; filtered empty explanation (Edit filter/Add entry/View all); offline; entry tap; quick revise/new course; deleted/tag-removed membership refresh. |
| S9 Filter builder | no conditions (= all type); live count/samples; zero-match warning; type-change guard dialog; dirty cancel; save validation; tablet/foldable side-by-side preview. |
| S10 Entry detail/edit | clean/dirty; validation; duplicate warning dialog; unsaved-change dialog; delete confirm (consequences); TTS unavailable explanation; media picker/record/replace/remove; collection membership update; save/offline confirmation. |
| S11 Entry type manager/builder | template pick; new type; existing in-use; required-field blocked; promote-required unavailable until filled; removal impact dialog; kind-change blocked; field edit sheet; unsaved guard; dirty cancel. |
| S12 Courses list | due (one-tap Start); upcoming/next due; paused; empty (New course/Quick revise prompt); offline; multiple due. |
| S13 Course detail | due/not due/paused; no progress yet; boost available/zero due disabled; edit rules; pause/resume/end confirmations; end date/session-goal pickers; history/weak items; AI preparing note; offline. |
| S14 Course/rule builder | Content step (collection/filter/live count/zero match); Rules step (multi cards, add/reorder/duplicate/delete, delete-last blocked); rule editor live preview/validation; field picker; insufficient distractors warning; Study plan summary; prefilled edit/dirty cancel; AI batch note. |
| S15 Quick revise setup + boost | defaults; remembered rule; empty collection disabled Start + Edit filter/Add entry; AI preparing; zero due boost disabled/explained; Save-as-course prefilled plan; quick session resumable/discard. |
| S16 Session player | flashcard front/back; MCQ unselected/selected/correct/wrong feedback; media/audio/TTS playing/replay; AI preparing; fallback notice; undo snackbar/overflow; time-budget warning; exit confirm; interrupted resume prompt; large text/long content; centered tablet/foldable; fold/unfold continuity. |
| S17 Session summary | course complete (progress updated); quick cram complete; boost (scheduled session unchanged); early exit (resume/discard quick; course resumable); time-budget end; collection exhausted early; AI fallback notice if used; missed items tappable. |
| S18 Sync status & conflict review | unconfigured setup; synced; syncing; offline queued; error/retry/edit connection; conflict banner/count; per-record diff; keep local/remote/both; apply-all sheet; many conflicts; resolved completion; provider capability warning; tablet/foldable list+detail. |
| S19 Settings & Connections | hub sections; S3/AI forms masked credentials; test success/failure; TTS settings/cache clear; sync states; unconfigured/connected/error; offline; deep links; appearance/language/haptics preferences; i18n `ru`/`en`. |
| S20 Onboarding | welcome first open only; template picker; blank type setup/validation; optional connections skippable; inline connection test success/failure; reminder permission prompt/denied; first landing empty Home; routing logic. |
| S21 Import/export | CSV export options/share; import file picker; mapping/required validation; preview valid/skipped/duplicate; result report; invalid file/offline errors; cancel leaves library unchanged. |
| FOLD (Galaxy Z Fold 6+) | cover compact layouts; unfolded two-pane/centered layouts; fold/unfold mid-edit/mid-session; half-folded constrained fallback; camera/audio interruption recovery; IME; rotation/multi-window; large text on cover. |
| Global/cross-cutting | offline chip/banners; sync conflict/error banners; AI unconfigured/preparing/fallback; permission denied recovery; reduced motion; 200% text; screen-reader live regions; ru/en localization. |

---

## 12. Implementation notes and verification

- Tokens live in `src/theme/tokens.ts`; components in `src/components/ui/`; i18n resources in `src/i18n/locales/en.json` + `ru.json`; icon set via `@expo/vector-icons` Ionicons (verify package/SDK 58 before adding).
- Contrast table values in §2 are computed for the token pairs used; add a token contrast unit test to prevent regressions.
- Verify Expo SDK 58 docs before adding modules/config: splash light/dark config, `expo-localization` API, `expo-haptics`, `expo-notifications`, `@expo/vector-icons` availability, `react-native-safe-area-context` insets behavior on foldables/tablets.
- Design assets to produce in Phase 0/1: app icon mark + adaptive icon layers, light/dark splash mark, optional empty-state glyphs from the same mark family.
- QA matrix includes `en` + `ru`, 200% text, compact cover display, unfolded foldable, tablet portrait/landscape, reduced motion, TalkBack/VoiceOver, and permission/offline/conflict states.
