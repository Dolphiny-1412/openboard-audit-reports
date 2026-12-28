# OpenBoard — Batch 3D Stage 2.3: Manual QA & Closure Readiness Report

**Date:** 2026-12-28  
**Preceding Report:** [Batch 3D Stage 2.2 Final QA, Outstanding Verification & Closure](./batch-3d-stage-2-2-final-qa-and-closure.md)  
**Batch 3D Closure Readiness:** **READY FOR HUMAN MANUAL QA** (`QA incomplete` until the 4 human-only checks below are executed and recorded; zero automated or engineering blockers remain.)

---

## 1. Current Repository State & Stage 2.2 Source Reconciliation

- **Application Repository:** `D:\New folder\Miscellaneous\Projects\openboard`
  - **Branch:** `main`
  - **HEAD:** `313af6fb21426a97592c2e651abcac0d16d3d2d9` (`313af6f Initial commit from Create Next App`)
  - **Working Tree:** All Batches 1–3D changes present locally (uncommitted; zero files modified in Stage 2.3).
  - **Live Local Server:** Production build running on `http://localhost:3000` (`next start`, ready for immediate manual QA).
- **Stage 2.2 Reconciliation Against Actual Source:** **100% MATCH (0 discrepancies).**
  - `src/components/audio/AmbientMusicPlayer.tsx:193` contains `Sounds (${activeTiles.length + (ambientAudio.customTrackName ? 1 : 0)})`.
  - `src/lib/audio/ambientEngine.ts:792,801,849,862` contains `URL.revokeObjectURL` and `removeAttribute("src")` + `load()` on both `loadCustomTrack` (replace) and `clearCustomTrack`.
  - `src/app/layout.tsx` contains zero `localStorage` theme mirroring or blocking `<script>` (`B3D-04` confirmed deferred).
  - `B3D-12` confirmed untouched at exact baseline lines (`PersonaStudioModal.tsx:205`, `SlideReferencePane.tsx:23`, `CodeBlock.tsx:144`).

---

## 2. Fresh Automated & Regression Verification (Stage 2.3 Rerun)

| Check | Command | Stage 2.2 Baseline | Stage 2.3 Fresh Rerun | Match? |
|---|---|---|---|---|
| **Vitest** | `npm test` | 15/15 files, 126/126 tests | **PASS (`exit 0`) — 15/15 files, 126/126 tests (`6.08s`)** | **Exact match** |
| **TypeScript** | `npx tsc --noEmit` | 0 errors | **PASS (`exit 0`) — 0 errors** | **Exact match** |
| **ESLint** | `npm run lint` | 3 pre-existing errors, 0 warnings | **Exact 3 pre-existing errors, 0 warnings (`exit 1`)** (`PersonaStudioModal.tsx:205`, `SlideReferencePane.tsx:23`, `CodeBlock.tsx:144`) | **Exact match** |
| **Production Build** | `npm run build` | 10/10 routes | **PASS (`exit 0`) — 10/10 routes compiled in 2.2s** (`/`, `/_not-found`, `/api/tts`, `/create`, `/flashcards`, `/library`, `/library/[courseId]`, `/library/[courseId]/lesson/[lessonId]`, `/personas`, `/settings`) | **Exact match** |

### Protected Subsystem Regression Coverage (All 10 Verified Passing in Rerun)
- **Audio Mixer (`batch2a_audio_timer.test.ts` + `batch3d_stage2_2_qa.test.ts`):** 16 tests **PASS**
- **Pomodoro (`batch2a_audio_timer.test.ts` + `batch3d_stage2_2_qa.test.ts`):** Included above **PASS**
- **Whiteboard & Batch 3A Compositing (`batch3a_board_snapshot.test.ts`):** 13 tests **PASS**
- **Lesson Player (`batch1_regressions.test.ts`, `batch1_hotfix.test.ts`, `timeline.test.ts`, `dsl.test.ts`):** 38 tests **PASS**
- **Graph2D & Graph3D (`batch2b_rendering_motion.test.ts` + `batch3d_stage2_polish.test.ts`):** 25 tests **PASS**
- **CodeBlock (`batch3d_stage2_1_contrast.test.ts` + `batch3d_stage2_polish.test.ts`):** 23 tests **PASS**
- **TTS & Kokoro-82M (`tts.test.ts` + `batch1_hotfix.test.ts`):** 21 tests **PASS**
- **FSRS Flashcards (`flashcards.test.ts` + `batch2c_accessibility.test.ts`):** 12 tests **PASS**
- **Persona Studio (`batch3d_stage2_polish.test.ts` + `batch3b_accent_foreground.test.ts`):** 22 tests **PASS**
- **IndexedDB & Ingestion (`ingest.test.ts` + `batch2a_audio_timer.test.ts`):** Unchanged & **PASS**

---

## 3. Deferred Items (Confirmed Untouched)

- **`B3D-04` (Hard-reload Academic Paper theme hydration flash):** Deferred; zero changes made.
- **`B3D-12` (3 pre-existing React 19 ESLint errors):** Deferred; zero changes or suppressions made (`PersonaStudioModal.tsx:205`, `SlideReferencePane.tsx:23`, `CodeBlock.tsx:144`).

---

## 4. Human Manual QA Execution Runbook

Open `http://localhost:3000` in your desktop browser (Chrome or Edge on Windows) to run all 4 remaining human-only tests. None of these 4 tests are marked passed until you execute them and record your evidence below.

---

### Manual Test 1 — Physical Speaker / Headphone Output & Uploaded Local MP3

**Prerequisites**
- Speakers or headphones connected and unmuted at a comfortable Windows volume (~30–50%), browser tab not muted.
- One real local `.mp3` music/audio file on disk (any 10+ second track).
- Browser open at `http://localhost:3000/`.

**Exact Steps**
1. Open the **Sounds** popover in the top header and click **Play** (default preset `Rainy Lo-Fi Desk`).
2. Listen for both warm Lo-Fi chords and Rain simultaneously.
3. Drag **Rain** down to `0%` while leaving **Lo-Fi** active; then drag **Fireplace** up to `65%`.
4. Drag the **Master Volume** slider slowly from `60%` → `10%` → `80%`, then click **Pause** and **Play** again.
5. Reload the page (`F5`) and reopen **Sounds**.
6. Click **Mute & clear all active sounds** (so all 12 tiles read `Off`), then click **Load your own local audio file (.mp3 / .wav)** and pick your local `.mp3`.
7. Listen for your `.mp3` playing cleanly; check the header badge text (`Sounds (1)`). Close the popover and verify the floating mini bar shows your filename; test **Pause**, **Play**, and **Quick master volume** on the mini bar.
8. Reopen **Sounds**, click **Remove custom track (`X`)**, and verify audio stops immediately.
9. Navigate to `/settings` and click **Preview voice** (or start Beat 1 unmuted in `/library/linear-algebra-vectors/lesson/vectors-and-dot-product`) to verify audible tutor speech output (Web Speech or Kokoro-82M).

**Expected Results**
- Every toggled ambient sound is audibly distinct, smooth, and free of harsh clipping, distortion, or pops.
- Lowering one channel affects only that channel; Master Volume scales all active sounds proportionally (including the uploaded `.mp3`).
- After `F5` reload, customized volumes remain restored in the UI and audio stays **silent** (no autoplay).
- Uploaded `.mp3` plays audibly with all 12 ambient channels at `0%`, navbar displays `Sounds (1)`, Pause/Resume/Master Volume work audibly, and clicking `X` immediately silences playback and returns navbar to `Sounds`.
- Tutor speech plays audibly and clearly without overlapping voices.

**PASS / FAIL Criteria**
- **PASS:** All 5 expected results hold audibly with zero clipping, stuck audio, phantom playback, or console errors.
- **FAIL:** Any channel is silent when >0%, leaks sound when muted/paused, autoplays after reload, fails to play/stop the uploaded `.mp3`, or produces distorted/overlapping audio.

---

### Manual Test 2 — Native Windows `prefers-reduced-motion` Behavior

**Prerequisites**
- Browser open at `http://localhost:3000/library/multivariable-calculus-tangent-planes/lesson/tangent-planes-3d`.
- In the **Theme** popover, confirm `"Reduce background animations"` is **UNCHECKED**.
- Confirm the 3D Paraboloid is currently orbiting (`Orbiting` button active) and ambient backdrop motion is visible.

**Exact Steps**
1. Open Windows Settings:
   - **Windows 11:** `Settings → Accessibility → Visual effects → Animation effects` → toggle **Off**.
   - **Windows 10:** `Settings → Ease of Access → Display → Show animations in Windows` → toggle **Off**.
2. Switch back to the OpenBoard browser tab **without refreshing**.
3. Open DevTools (`F12` → Elements) and inspect `<html data-reduced-motion="...">`.
4. Observe the 3D Paraboloid (`Graph3DBlock`) and test:
   - Drag the 3D canvas with your mouse to rotate the surface manually.
   - Click **Reset**.
   - Navigate between beats (`,` / `.` or Next/Prev buttons) and observe whiteboard auto-scroll.
   - Open and close `Theme` popover and `ShortcutsModal` (`?`).
5. Return to Windows Settings and toggle **Animation effects** back **On**.
6. Switch back to OpenBoard and observe `data-reduced-motion` and `Graph3DBlock`.

**Expected Results**
- Turning Windows **Animation effects Off** immediately sets `<html data-reduced-motion="true">` without needing a reload or checking the in-app checkbox.
- `Graph3DBlock` stops auto-orbiting (`Auto-orbit` button becomes disabled with reduced-motion tooltip), decorative ambient animations stop, and whiteboard auto-scroll jumps cleanly (`behavior: "auto"`) without smooth-scroll drift.
- Drag-to-rotate on the 3D canvas, **Reset**, beat navigation, popovers, and modals remain 100% functional with no layout breaks.
- Turning Windows **Animation effects On** immediately restores `data-reduced-motion="false"` and re-enables `Orbiting`.

**PASS / FAIL Criteria**
- **PASS:** OS toggle dynamically switches `data-reduced-motion`, stops decorative loops & auto-orbit without breaking interactive controls or layout, and cleanly restores when re-enabled.
- **FAIL:** OpenBoard ignores the OS setting, requires a manual reload to react, freezes interactive controls (drag/Reset/modals), or causes layout breakage.

---

### Manual Test 3 — Screen-Reader Testing (NVDA or Windows Narrator)

**Prerequisites**
- NVDA (recommended, `Ctrl+Alt+N`) or Windows Narrator (`Win+Ctrl+Enter`) running with speech audible.
- Browser open at `http://localhost:3000/` at desktop width (`>= 1280px`).

**Exact Steps**
1. **Header Controls (`/`):** Use `Tab` to move across the brand link, navigation links, `Timer`, `Sounds`, `Theme`, and active persona link. Listen to each announcement.
2. **Modal Focus Trap & Validation (`/personas`):**
   - Navigate to `/personas`, focus **Create Custom Persona**, and press `Enter`.
   - Confirm the screen reader announces a dialog (`"Custom Persona Studio"`, dialog role) and moves focus inside.
   - Press `Tab` repeatedly past the last control and `Shift+Tab` before the first control.
   - Clear the Name input (if prefilled) and submit empty form (`Create Persona`) to trigger validation; listen for the invalid state and error message (`"Please enter a persona name."`).
   - Press `Escape` to close and listen for focus returning to **Create Custom Persona**.
3. **Live Region Announcement (`/library/linear-algebra-vectors`):**
   - Navigate to `/library/linear-algebra-vectors`, focus **Build Flashcards**, and press `Enter`.
   - Listen for automatic polite status announcement of the `cardNotice` banner (`role="status" aria-live="polite"`) without focus jumping away.
4. **Split-Pane Separator & Shortcuts Modal (`/library/linear-algebra-vectors/lesson/vectors-and-dot-product`):**
   - Tab to the vertical resize divider between Whiteboard and Tutor Pane. Listen for role (`separator`), label (`"Resize whiteboard and tutor pane"`), and numeric value (`64`).
   - Press `ArrowLeft` twice and `ArrowRight` twice; confirm updated values (`62`, `60`, `62`, `64`) are announced.
   - Press `?` to open **Keyboard Shortcuts**, verify dialog announcement and Escape focus restoration.
5. **Flashcards (`/flashcards`):**
   - Navigate to `/flashcards`, press `Space` to flip a card, and Tab across `Again` / `Hard` / `Good` / `Easy` to confirm clear labels, intervals, and shortcut hints.

**Expected Results**
- Every icon-only button has a meaningful spoken name (no raw `"button"` without label) and announces `expanded`/`collapsed` or `pressed` state accurately.
- `PersonaStudioModal` traps focus strictly inside the dialog, announces its title and validation error, and restores focus to the trigger on `Escape`.
- `cardNotice` is announced politely on flashcard generation.
- The desktop split divider announces `separator`, vertical orientation, accessible label, and live `aria-valuenow` changes on `ArrowLeft`/`ArrowRight`.
- Flashcard rating buttons announce label, next review interval, and hotkey (`1`–`4`).

**PASS / FAIL Criteria**
- **PASS:** All 5 flows announce meaningful roles, names, states, errors, and live updates with accurate keyboard focus order and zero focus traps/escapes.
- **FAIL:** Any control announces as unlabeled `"button"`, focus escapes an open modal, Escape fails to restore focus, `cardNotice` is silent, or the split divider cannot be understood/operated via keyboard + AT.

---

### Manual Test 4 — Live Pomodoro Completion Toast (Academic Paper & Cozy Espresso)

**Prerequisites**
- Browser open at `http://localhost:3000/` with speakers/headphones on.
- Theme set to **Academic Paper** with **Match Persona** (`Rose`, `#e899a8`).

**Exact Steps**
1. Open the **Timer** popover in the header.
2. Switch mode from `Focus` to **Short Break** (`05:00`) so completion occurs in 5 minutes (no code edits).
3. Click **Start Short Break** and close the popover.
4. Navigate to `/library` and then `/personas` while the timer counts down to confirm route-independent continuity.
5. Wait until the countdown reaches `00:00` (5 minutes wall-clock time).
6. When `PomodoroCompletionToast` appears at top-right:
   - Listen for the gentle 3-note chime (must play exactly once).
   - Inspect `"Rose · Timer Done!"` contrast and body text readability on **Academic Paper** (`#c72d4a` crimson title on crisp white surface).
   - Click a navigation item or scroll the page while the toast is visible to verify the toast does **not** block clicks or interfere with UI interactions.
   - Open **Theme** and switch temporarily to **Cozy Espresso** while the toast is still visible; inspect contrast (`#e899a8` rose title on dark elevated surface).
   - Click the toast's **X** (`Dismiss timer notification`) button.
   - Open **Timer** popover and verify mode switched cleanly to `Focus` (`25:00`) and timer is stopped (`Start Focus`).
7. Switch back to your preferred theme.

**Expected Results**
- Timer continues smoothly across route changes and completes exactly once at `00:00`.
- Gentle 3-note chime plays once with no duplicate chimes or duplicate toasts.
- Toast renders cleanly at top-right (`top-20 right-5`), does not obstruct header controls or page clicks, and is clearly legible in both **Academic Paper** and **Cozy Espresso**.
- Clicking `X` dismisses the toast cleanly; Pomodoro state is ready on `Focus` (`25:00`).

**PASS / FAIL Criteria**
- **PASS:** Single chime + single toast appear accurately at `00:00`, contrast is crisp in both Academic Paper and Cozy Espresso, background UI remains interactive, and dismissal/mode transition work cleanly.
- **FAIL:** Toast fails to appear, fires duplicates, looks washed out/illegible on either theme, blocks header/page clicks, fails to dismiss, or leaves timer in an inconsistent state.

---

## 5. Manual QA Sign-Off Scorecard (For User Completion)

| Test ID | Manual Check | Result (`PASS` / `FAIL`) | Environment / Notes |
|---|---|---|---|
| **MQA-1** | Physical speaker / headphone output & uploaded `.mp3` | `[ ] PASS  [ ] FAIL` | Device / `.mp3` tested: |
| **MQA-2** | Native Windows `prefers-reduced-motion` | `[ ] PASS  [ ] FAIL` | Windows version / browser: |
| **MQA-3** | Screen reader pass (NVDA / Narrator) | `[ ] PASS  [ ] FAIL` | AT used / findings: |
| **MQA-4** | Live Pomodoro completion toast (Paper & Espresso) | `[ ] PASS  [ ] FAIL` | Observed contrast & chime: |

---

## 6. Closure Decision Gate

- **Current Status:** **`QA incomplete`** — Automated verification (`126/126` Vitest, `0` TypeScript errors, unchanged `3` pre-existing ESLint errors, `10/10` production routes) is **100% green**, and `http://localhost:3000` is running the fresh build.
- **Once you report `PASS` on MQA-1 through MQA-4:** Batch 3D can be legitimately closed, and we can commit/push the final closure report (and decide whether to schedule deferred `B3D-04` / `B3D-12` or commit `openboard/`).
- **If any MQA item reports `FAIL`:** Stop closure and open a narrowly scoped fix solely for the failed item.
