# OpenBoard — Batch 3D Closure Approval & Next-Stage Decision Packet

**Date:** 2026-12-28
**Stage:** Batch 3D — Closure Approval & Next-Stage Decision Gate (Decision Only — No Code Changes)
**Follows:** [`reports/batch-3d-closure-assessment.md`](./batch-3d-closure-assessment.md) (`438024066caef970957c5844c74ecc270ddb5b93`)
**Application Repository:** `D:\New folder\Miscellaneous\Projects\openboard` (`main`, `HEAD 313af6f` — 20 local modified/untracked file paths uncommitted; no commit, push, or deployment)
**Audit Reports Repository:** `https://github.com/Dolphiny-1412/openboard-audit-reports`

---

## PART 1 — Batch 3D Formal Closure

### 1. Reconfirmed Closure Assessment & Evidence
- **Human Manual QA (`4/4` PASS):**
  - **MQA-1:** Physical speakers, mixer separation, master volume, uploaded `.mp3`, and tutor speech — **PASS** (Stage 2.4).
  - **MQA-2:** Native Windows `prefers-reduced-motion` toggle and live sync — **PASS** (Stage 2.4).
  - **MQA-3:** Screen reader pass (Windows Narrator / NVDA) — **PASS** (Stage 2.4).
  - **MQA-4:** Live Pomodoro `Short Break (05:00)` completion toast and 3-note chime through physical speakers — **PASS** (Stage 2.5 Option A).
- **Automated Verification & Build Baseline:**
  - **Vitest:** `16/16` files, `132/132` tests passing.
  - **TypeScript (`npx tsc --noEmit`):** `0` errors.
  - **Targeted ESLint (Stage 2.5 files):** `0` errors, `0` warnings.
  - **Full ESLint:** Exact `3` unchanged pre-existing `B3D-12` errors, `0` warnings.
  - **Production Build (`npm run build`):** `10/10` routes compiled cleanly; live server running on `http://localhost:3000`.
- **In-Scope Audit Findings (`10/12` Resolved & Verified):** `B3D-01`, `B3D-02`, `B3D-03` (plus Stage 2.1 7-component remediation), `B3D-05` through `B3D-11`, Stage 2.2 `Sounds (1)` MP3 fix, and Stage 2.5 Option A chime fix.

### 2. Explicitly Deferred Items (Not Considered Resolved)
Closing Batch 3D does **not** resolve or hide these two deferred items; they remain open and explicitly tracked for future authorization:
- **`B3D-04`:** Initial SSR/hydration theme flash before saved preferences load.
- **`B3D-12`:** Three pre-existing React 19 ESLint violations (`src/components/personas/PersonaStudioModal.tsx:205`, `src/components/player/SlideReferencePane.tsx:23`, `src/components/player/primitives/CodeBlock.tsx:144`).

**Non-binding recommendation:** Approve formal closure of Batch 3D.

---

## PART 2 — Next-Stage Decisions (Presented Independently)

### TRACK A — Technical Debt Cleanup

#### A1. `B3D-04` — Resolve Initial SSR/Hydration Theme Flash
- **Expected behavior:** Saved Study Room theme and accent preferences apply before first paint so non-default themes (e.g., Academic Paper) never flash Cozy Espresso on load or hard refresh.
- **Likely affected files:** `src/app/layout.tsx`, `src/lib/store/appContext.tsx`, `src/app/globals.css`, plus targeted Vitest coverage.
- **Approach & dependencies:** Mirror minimal theme/accent bootstrap keys to `localStorage` alongside IndexedDB and inject a small, synchronous, defensive pre-paint `<script>` in `<head>` (pairing with `suppressHydrationWarning` on `<html>`). Depends on keeping `resetAllLocalData()` in sync with any new `localStorage` mirror keys.
- **Risks:** React hydration mismatch warnings if attributes diverge between SSR and client; stale theme key if `resetAllLocalData()` misses cleanup; must sanitize/validate stored values strictly before applying.
- **Proposed verification:** Vitest tests for theme bootstrap & `resetAllLocalData()`, `tsc`, ESLint, `next build`, and live hard-refresh checks in all 4 themes confirming zero flash and zero hydration console warnings.

#### A2. `B3D-12` — Resolve the Three Pre-Existing React 19 ESLint Violations
- **Expected behavior:** `npm run lint` passes with `0` errors and `0` warnings across the entire repository without regressing component behavior.
- **Affected files:**
  1. `src/components/personas/PersonaStudioModal.tsx:205` (`react-hooks/purity` — `Date.now()` in render for `previewPersona.id`; use deterministic preview sentinel ID while keeping `Date.now()` inside save handler).
  2. `src/components/player/SlideReferencePane.tsx:23` (`react-hooks/set-state-in-effect` — replace effect syncing `page` from `activePage` with derived/keyed state or previous-prop reconciliation).
  3. `src/components/player/primitives/CodeBlock.tsx:144` (`react-hooks/set-state-in-effect` — replace effect syncing `source` from `block.code` with keyed reset or state reconciliation while preserving local edits and fixed dark syntax colors).
- **Dependencies:** Independent of A1 and Track B.
- **Risks:** Subtle stale-state regression on beat/slide switching or Persona Studio create vs. edit ID handling.
- **Proposed verification:** Targeted Vitest tests for Persona Studio preview/save IDs, SlideReferencePane page sync, and CodeBlock beat changes; full `npm run lint` (`0` errors, `0` warnings); `tsc`; full Vitest; `next build`; live browser check of all three components.

---

### TRACK B — User-Requested Polish (Individual Independent Items)

| Item | Expected Behavior | Likely Scope / Files | Risks & Dependencies | Proposed Verification |
| --- | --- | --- | --- | --- |
| **B1. Smooth ambient audio visual entrance & exit animations** | Ambient backdrop layers ease/fade in and out smoothly when channels turn on/off or change volume instead of appearing abruptly, while remaining disabled under reduced motion. | `src/components/layout/AmbientBackdrop.tsx`, `src/app/globals.css` *(Audio Mixer audio engine untouched)* | Compositor/GPU overhead if over-animated; must respect `effectiveReducedMotion`. Pairs naturally with **B2**. | Vitest reduced-motion & render tests + live browser toggle checks under normal and reduced motion. |
| **B2. Make the Wind ambient visual more dynamic** | Enhance the 7 slow uniform `WIND_STREAKS` with layered, organic gusts and subtle drifting motion responsive to wind volume so Wind feels alive rather than static. | `src/components/layout/AmbientBackdrop.tsx`, `src/app/globals.css` | Visual clutter could distract from whiteboard reading or raise GPU load. Must honor Batch 2B reduced motion. | Live desktop/mobile visual inspection across light & dark themes + reduced-motion verification. |
| **B3. Improve default tutor voice to sound warmer** | Make default tutor speech sound warmer and less robotic (better natural/neural Web Speech voice ranking + gentle prosody tuning, and/or clearer guidance/defaulting toward Kokoro-82M neural TTS where supported). | `src/lib/providers/tts/voices.ts`, `src/lib/providers/tts/webSpeech.ts`, `src/lib/providers/tts/`, optionally `src/lib/store/appContext.tsx` | **High care:** Must preserve Batch 1 cancellation race guards, `speechGuard.ts` minimum-duration plausibility checks, and zero-voice reading-clock fallback. Installed OS voices vary by machine; Kokoro-82M downloads weights on first load. | Batch 1 & `speechGuard` Vitest suites + voice-ranking tests + live physical-speaker check by user. |
| **B4. Full up/down/left/right 3D navigation** | Allow full interactive pitch/yaw rotation and up/down/left/right pan/nudge on 3D surfaces via pointer drag and accessible on-screen/keyboard directional controls, plus Reset View. | `src/components/player/primitives/Graph3DBlock.tsx`, `src/lib/motion/graph3dSchedule.ts` | **Moderate risk:** Must preserve Batch 2B zero-idle-RAF loop when static/off-screen/hidden/reduced-motion, Batch 3A canvas snapshot compositing, and mobile touch scroll safety. | Vitest scheduling & camera-transform tests + live desktop/mobile drag, keyboard, reset, and snapshot checks. |
| **B5. Accessible explanations for disabled settings** | Hovering or keyboard-focusing any disabled/overridden setting (e.g., in-app reduced-motion toggle overridden by OS `prefers-reduced-motion`) explains clearly why it cannot be toggled. | `src/app/settings/page.tsx` (and shared accessible tooltip/helper if needed) | Native `disabled` controls suppress hover/focus in many browsers; requires `aria-disabled` or focusable wrapper with `aria-describedby` and contrast-safe styling in all 4 themes. | Vitest accessibility attribute tests + live hover, keyboard-Tab, and Academic Paper contrast checks. |
| **B6. Custom Study Room theme colors** | Allow customizing Study Room surface/background colors (like Custom Accent Color) with automatic WCAG AA contrast-safe foreground, muted, border, and status token derivation. | `src/components/layout/ThemeAccentPopover.tsx`, `src/lib/theme/accentContrast.ts`, `src/lib/store/appContext.tsx`, `src/app/globals.css` | **Highest complexity/risk in Track B:** Arbitrary background colors can break Batch 3B/3C/3D contrast unless full surface + foreground + status token derivation is enforced. Interacts with **A1 (`B3D-04`)**. | Automated WCAG AA contrast matrix across dark/mid/light custom colors + persistence/reset tests + live browser check. |
| **B7. Improve Sounds button screen-reader announcements** | Keep header Sounds button accessible name crisp and unambiguous by hiding decorative `<Music>` icon and animated equalizer bars with `aria-hidden="true"` and verifying button labeling. | `src/components/audio/AmbientMusicPlayer.tsx` *(trigger button markup only — no audio engine changes)* | Very low risk; note Windows Narrator inherently announces `"banner"` when entering `<header>` landmarks, so valid landmark semantics must be preserved. | Targeted Vitest DOM/a11y test + quick Narrator/NVDA live check. |
| **B8. Review optional Pomodoro stay-on-completion preference** | Review and optionally add a Pomodoro popover toggle: **Auto-advance to next phase** (current default: `Short Break` → `Focus 25:00`) vs. **Stay on current mode** after completion. | `src/lib/study/pomodoroController.ts`, `src/components/study/PomodoroTimer.tsx`, `src/lib/store/appContext.tsx` | Low risk; must preserve single-fire completion, Stage 2.5 Option A chime lifecycle, daily focus session counting, and `resetAllLocalData()` cleanup. | Vitest tests for both auto-advance and stay-on-mode completion + chime regression verification. |

---

## PART 3 — Local Git Checkpoint Commit Decision (Independent)

`D:\New folder\Miscellaneous\Projects\openboard` currently sits on `main` at `HEAD 313af6f` with **20 uncommitted/untracked file paths** covering all verified Batch 1 through Batch 3D Stage 2.5 work.

- **What a local checkpoint commit does:** Preserves the verified Batch 1–3D baseline (`132/132` tests, `10/10` routes, `4/4` manual QA PASS) as a clean local rollback point with clear diffs before any Track A or Track B changes begin.
- **What it does NOT do:** It does **not** push to any remote, deploy the app, close Batch 3D, or authorize Track A / Track B implementation.
- **Non-binding recommendation:** Authorize a **local-only checkpoint commit** in `openboard` after approving Batch 3D closure and before beginning any new implementation stage.

---

## PART 4 — Pending User Decision Record

| # | Decision Item | Status |
| --- | --- | --- |
| 1 | Formal closure of **Batch 3D** (with `B3D-04` and `B3D-12` remaining deferred) | **AWAITING USER DECISION** |
| 2 | Local-only Git checkpoint commit in `openboard` (no push/deploy) | **AWAITING USER DECISION** |
| 3 | Next-stage track selection (`Track A`, `Track B`, `Both`, or `Neither`) | **AWAITING USER DECISION** |
| 4 | Individual item prioritization (`A1`–`A2` and/or specific `B1`–`B8` items) | **AWAITING USER DECISION** |
