# OpenBoard — Batch 3D, Stage 2: Implementation & Verification Report

**Date:** 2026-12-27  
**Authoritative Audit:** [batch-3d-stage-1-audit.md](./batch-3d-stage-1-audit.md)  
**Scope:** Authorized Batch 3D Stage 2 fixes (`B3D-01`–`B3D-03`, `B3D-05`–`B3D-11`); `B3D-04` and `B3D-12` explicitly deferred.

---

## 1. Executive Summary

All 10 authorized Batch 3D Stage 2 findings (`B3D-01`, `B3D-02`, `B3D-03`, `B3D-05`, `B3D-06`, `B3D-07`, `B3D-08`, `B3D-09`, `B3D-10`, and `B3D-11`) have been implemented locally in `openboard/`, covered by **15 new Vitest regression tests**, and verified across automated checks and live browser testing.

- **Vitest (`npm test`):** **13/13 files, 115/115 tests passed (`exit 0`)** (`+15` new tests over the `100/100` Stage 1 baseline).
- **TypeScript (`npx tsc --noEmit`):** **0 errors (`exit 0`)**.
- **ESLint (`npm run lint`):** **Exact 3 pre-existing baseline errors, 0 warnings, 0 new errors**.
- **Production build (`npm run build`):** **PASS (`exit 0`) — 10/10 routes generated cleanly**.
- **Live browser verification (`http://localhost:3000`):** **PASS** across all **4 themes**, **3 custom accents** (`#1d4ed8`, `#581c87`, `#fde047`), all **5 viewports** (`1440×900`, `1280×800`, `768×1024`, `390×844`, and `360×800`, completing all previously incomplete `360×800` checks), and all **5 protected subsystems**, with **0 console errors** and **0 failed HTTP (`>= 400`) requests**.

---

## 2. Status Summary by Finding ID

| Finding ID | Severity | Classification | Verification Status |
|---|---|---|---|
| **B3D-01** | HIGH | **Implemented and tested** | Vitest (incl. React unmount) + Live Browser PASS (`1440×900`, `390×844`) |
| **B3D-02** | HIGH | **Implemented and tested** | Vitest + Live Browser PASS (`1440×900`, `390×844`, `360×800`) |
| **B3D-03** | HIGH | **Implemented and tested** | Measured WCAG AA + Vitest + Live Browser PASS (all 4 themes + `#1d4ed8`, `#581c87`, `#fde047`) |
| **B3D-04** | MEDIUM | **Deferred** | Intentionally left untouched per Stage 2 authorization |
| **B3D-05** | MEDIUM | **Implemented and tested** | Empty-collection vs zero-match + Vitest + Live Browser PASS (`/library` & `/personas`) |
| **B3D-06** | MEDIUM | **Implemented and tested** | Vitest + Live Browser PASS (pointer drag + ArrowLeft/ArrowRight) |
| **B3D-07** | MEDIUM | **Implemented and tested** | Vitest + Live Browser PASS (sliders, checkbox, pills, headings) |
| **B3D-08** | MEDIUM | **Implemented and tested** | Vitest + Live Browser PASS (`390×844` & `360×800`) |
| **B3D-09** | LOW | **Implemented and tested** | Vitest + Live Browser PASS (`1440×900` & `360×800`) |
| **B3D-10** | LOW | **Implemented and tested** | Vitest + Live Browser PASS (`/` & `/library/[courseId]`) |
| **B3D-11** | LOW | **Implemented and tested** | Vitest + Live Browser PASS (Reduced Motion auto-scroll, modal timing, Home stagger) |
| **B3D-12** | OBSERVATION | **Deferred (not addressed)** | Exact 3 pre-existing React 19 ESLint errors preserved unchanged |

---

## 3. Exact Files Changed (`openboard/`)

### Created (2 files)
- `src/lib/engine/splitPane.ts` — Clamped desktop split-pane percentage constants, keyboard resize key resolver (`ArrowLeft`, `ArrowRight`, `Home`, `End`), and Reduced Motion board auto-scroll behavior helper (`B3D-06`, `B3D-11`).
- `tests/batch3d_stage2_polish.test.ts` — 15 targeted Batch 3D Stage 2 regression tests.

### Modified (20 files)
- `src/lib/a11y/focusTrap.ts` (`B3D-01`)
- `src/components/personas/PersonaStudioModal.tsx` (`B3D-01`, `B3D-11`)
- `src/components/player/ShortcutsModal.tsx` (`B3D-02`, `B3D-07`)
- `src/app/globals.css` (`B3D-03`)
- `src/app/flashcards/page.tsx` (`B3D-03`)
- `src/app/page.tsx` (`B3D-03`, `B3D-10`, `B3D-11`)
- `src/app/settings/page.tsx` (`B3D-03`)
- `src/app/personas/page.tsx` (`B3D-03`, `B3D-05`)
- `src/app/library/page.tsx` (`B3D-03`, `B3D-05`, `B3D-07`, `B3D-10`)
- `src/app/library/[courseId]/page.tsx` (`B3D-03`, `B3D-08`, `B3D-10`)
- `src/components/player/TranscriptDrawer.tsx` (`B3D-03`)
- `src/components/player/TutorPane.tsx` (`B3D-03`)
- `src/components/player/primitives/CalloutBlock.tsx` (`B3D-03`)
- `src/components/player/primitives/DiagramBlock.tsx` (`B3D-03`)
- `src/components/player/LessonPlayer.tsx` (`B3D-03`, `B3D-06`)
- `src/components/player/OptionsDrawer.tsx` (`B3D-03`, `B3D-07`)
- `src/components/layout/ThemeAccentPopover.tsx` (`B3D-07`, `B3D-09`)
- `src/components/player/primitives/Graph3DBlock.tsx` (`B3D-03`, `B3D-08`)
- `src/components/player/primitives/CodeBlock.tsx` (`B3D-08`)
- `src/components/player/WhiteboardCanvas.tsx` (`B3D-11`)

---

## 4. Explanation of Each Correction

- **B3D-01 (Modal stacking & background scroll lock):**
  - Portaled `PersonaStudioModal` into `document.body` via `createPortal` (guarded for SSR) so its `z-50` overlay renders above `AppShell`'s `sticky top-0 z-40` header instead of being trapped inside `<main className="relative z-10">`. Confirmed the other 4 `aria-modal="true"` dialogs (`OptionsDrawer`, `ShortcutsModal`, `TranscriptDrawer`, `TutorCallPanel`) render inside `LessonPlayer` outside `AppShell` and already sit above player chrome.
  - Added reference-counted `acquireBodyScrollLock()` to `useModalFocusTrap`. When initial live browser testing revealed `overflow: hidden` on `<body>`/`<html>` alone still allowed wheel scrolling over the backdrop in Chromium, upgraded `acquireBodyScrollLock()` to freeze `document.body` (`position: fixed; top: -scrollY; left: 0; right: 0; overflow: hidden`), lock `<html>` overflow, and attach a non-passive `wheel`/`touchmove` backdrop guard (while allowing scrolling inside `containerRef`), restoring all prior styles and `window.scrollY` cleanly on close or unmount.
- **B3D-02 (`ShortcutsModal` mobile overflow):** Added `max-h-[88vh] overflow-y-auto` and `p-4 sm:p-6` while preserving all 22 shortcuts across 4 groups and keeping the Close button reachable at `360×800` and `390×844`.
- **B3D-03 (Academic Paper & cross-theme WCAG 2.2 AA contrast):** Added semantic status foreground tokens (`--status-danger-fg`, `--status-warning-fg`, `--status-success-fg`, `--status-info-fg`, `--status-purple-fg`) to `globals.css` across `:root`, `[data-theme="academic-paper"]`, `.board-surface-dark`, and `.board-surface-light`. Migrated FSRS rating buttons, flipped answer badge, inline success/warning notices, `TranscriptDrawer` quiz badge, `CalloutBlock`, and `DiagramBlock` to these tokens; switched global accent text/icons to `resolvedAccent.ink` / `var(--accent-ink)`; routed dynamic persona and course accent text through `getAccessibleAccentInk(color, preferences.appTheme)`.
- **B3D-05 (Empty states):** Separated genuinely empty collections (`courses.length === 0` / `personas.length === 0`) from zero-match filter states (`filtered.length === 0`) with themed empty-state panels and one-click `"Clear search"` / `"Reset filters"` recovery buttons.
- **B3D-06 (`LessonPlayer` split divider):** Replaced hardcoded `bg-white/30` / `hover:bg-white/10` with `var(--border)` / `var(--fg-subtle)` and added `role="separator"`, `aria-orientation="vertical"`, `aria-label`, `aria-valuemin={45}`, `aria-valuemax={78}`, `aria-valuenow`, `tabIndex={0}`, and keyboard resizing via `ArrowLeft`, `ArrowRight`, `Home`, and `End` alongside pointer dragging.
- **B3D-07 (Accent consistency):** Replaced `accent-rose-300` on `OptionsDrawer` sliders and `ThemeAccentPopover` checkbox with `style={{ accentColor: "var(--accent)" }}`, aligned `/library` subject pills + upload icon + import status border to `resolvedAccent`, and switched `ShortcutsModal` headings/icon to `var(--accent-ink, var(--accent))`.
- **B3D-08 (Narrow mobile headers & action bars):** Added `flex-wrap` + `whitespace-nowrap` on `/library/[courseId]` action bar and `Graph3DBlock` header, and `flex-wrap` + `min-w-0 flex-1` / `truncate` / `shrink-0` on `CodeBlock` header.
- **B3D-09 (`ThemeAccentPopover` labels):** Widened `preferredWidth` from `320` to `352` (viewport-clamped on narrow mobile) and adjusted swatch horizontal padding so all theme and accent preset labels display without truncation.
- **B3D-10 (Copy & live regions):** Updated Home TTS copy to reflect live Kokoro-82M neural TTS, fixed singular/plural beat count (`1 interactive beat` vs `N interactive beats`), and added `role="status" aria-live="polite"` to `cardNotice` and `importStatus`.
- **B3D-11 (Reduced Motion & motion polish):** Wired `WhiteboardCanvas` auto-scroll to `getBoardAutoScrollBehavior(effectiveReducedMotion)` (`"auto"` vs `"smooth"`), tightened `PersonaStudioModal` enter transitions (`0.16s`/`0.18s`), and capped Home card stagger delays (`<= 0.12s`).

---

## 5. Automated Verification Results

| Check | Stage 1 Baseline | Stage 2 Final Result |
|---|---|---|
| **Vitest (`npm test`)** | 12/12 files, 100/100 passed | **PASS (`exit 0`) — 13/13 files, 115/115 passed** (`+15` new tests) |
| **TypeScript (`npx tsc --noEmit`)** | 0 errors | **PASS (`exit 0`) — 0 errors** |
| **ESLint (`npm run lint`)** | 3 pre-existing errors, 0 warnings | **Exact 3 pre-existing errors, 0 warnings, 0 new errors** (`PersonaStudioModal.tsx:205`, `SlideReferencePane.tsx:23`, `CodeBlock.tsx:144`) |
| **Production Build (`npm run build`)** | 10/10 routes | **PASS (`exit 0`) — 10/10 routes compiled & generated** |

---

## 6. Measured Accessibility Contrast Ratios (WCAG 2.2 AA)

| Representative Element | Surface | Before | After | Status |
|---|---|---|---|---|
| FSRS Again / Callout Concept (Paper) | `#f2ede5` | `#e899a8` (`1.89:1`) | `#9f1239` (**`6.88:1`**) | **PASS** |
| FSRS Hard / Transcript Quiz Badge (Paper) | `#f2ede5` | `#f0b892` (`1.50:1`) | `#9a3412` (**`6.27:1`**) | **PASS** |
| FSRS Good / Active / Saved Notice (Paper card) | `#f2ede5` | `#68d391` (`1.59:1`) | `#065f46` (**`6.59:1`**) | **PASS** |
| Saved Notice on Elevated White (Paper) | `#ffffff` | `#68d391` (`1.86:1`) | `#065f46` (**`7.68:1`**) | **PASS** |
| FSRS Easy / Callout Definition (Paper) | `#f2ede5` | `#7cc6fe` (`1.59:1`) | `#1d4ed8` (**`5.75:1`**) | **PASS** |
| Callout Example (Paper light board) | `#f5f0e8` | `#b8a1e8` (`1.99:1`) | `#6d28d9` (**`6.26:1`**) | **PASS** |
| Rose Persona Badge (Paper) | `#f2ede5` | `#e899a8` (`1.89:1`) | `#c72d4a` (**`4.62:1`**) | **PASS** |
| Course `#7cc6fe` Badge (Paper) | `#f2ede5` | `#7cc6fe` (`1.59:1`) | `#016cbe` (**`4.63:1`**) | **PASS** |
| Custom Dark `#1d4ed8` ink (Cozy Espresso) | `#241c19` | `#1d4ed8` (`2.50:1`) | `#5d81e9` (**`4.61:1`**) | **PASS** |
| Custom Dark `#1d4ed8` ink (Academic Paper) | `#f2ede5` | `#1d4ed8` (`5.75:1`) | `#1d4ed8` (**`5.75:1`**) | **PASS** |
| Custom Dark `#581c87` ink (Cozy Espresso) | `#241c19` | `#581c87` (`1.54:1`) | `#ab68e0` (**`4.61:1`**) | **PASS** |
| Custom Dark `#581c87` ink (Academic Paper) | `#f2ede5` | `#581c87` (`9.33:1`) | `#581c87` (**`9.33:1`**) | **PASS** |
| Custom Light `#fde047` ink (Academic Paper) | `#f2ede5` | `#fde047` (`1.13:1`) | `#7d6901` (**`4.63:1`**) | **PASS** |
| Custom Light `#fde047` ink (Midnight City) | `#192036` | `#fde047` (`12.24:1`) | `#fde047` (**`12.24:1`**) | **PASS** |
| Status Success (Botanical Study) | `#1a2a23` | `#68d391` (`8.09:1`) | `#68d391` (**`8.09:1`**) | **PASS** |
| CTA foreground on `#1d4ed8` | `#1d4ed8` | `#14100e` (`2.82:1`) | `#ffffff` (**`6.70:1`**) | **PASS** |
| CTA foreground on `#581c87` | `#581c87` | `#14100e` (`1.74:1`) | `#ffffff` (**`10.88:1`**) | **PASS** |
| CTA foreground on `#fde047` | `#fde047` | `#ffffff` (`1.32:1`) | `#14100e` (**`14.35:1`**) | **PASS** |

---

## 7. Live Browser Verification Matrix (`http://localhost:3000`, Host-Verified)

- **Themes (`1440×900`):** Cozy Espresso, Midnight City, Botanical Study, Academic Paper, plus custom accents `#1d4ed8`, `#581c87`, and `#fde047` — **ALL PASS**.
- **Desktop `1440×900`:** **PASS** — `PersonaStudioModal` renders above sticky header (`y=54` over `y=0..65`), backdrop `mouse.wheel(0, 400)` causes `0px` background shift (`h1` at `y=105`), internal modal scroll works, Escape restores styles/focus/scroll; split divider resizes via keyboard (`64→62→66`) and mouse drag (`66→60`); `/library` & `/personas` empty states recover cleanly; Theme popover displays all labels untruncated.
- **Laptop `1280×800` & Tablet `768×1024`:** **PASS** — 0 horizontal overflow on `/` and `vectors-and-dot-product`, split/stacked layouts intact.
- **Mobile `390×844`:** **PASS** — `PersonaStudioModal` above header, `Graph3DBlock` header wraps cleanly, Reduced Motion toggles auto-orbit cleanly, `ShortcutsModal` scrollable with accessible Close button.
- **Narrow Mobile `360×800` (all previously incomplete checks completed):** **PASS** — 0 horizontal overflow across `/`, `/library/linear-algebra-vectors`, `vectors-and-dot-product`, and `recursion-and-call-stack`; Timer & Theme popovers fit within `360px`; course detail action bar wraps across 2 rows (`30px` button height); `PlaybackBar`, `ShortcutsModal` (`325.2×698.0`, Close at `x=284.5, y=67.6`), `OptionsDrawer` (`x=0, w=360`), and `CodeBlock` header all fit cleanly.
- **Protected Subsystems (Audio Mixer, Pomodoro, Whiteboard + Batch 3A compositing, Lesson Player, Kokoro-82M, FSRS, Persona Studio, IndexedDB):** **PASS — 0 regressions.**
- **Console errors / failed HTTP (`>= 400`) requests:** **0.**

---

## 8. Deferred Items & Manual-Only Checks

- **Deferred — `B3D-04` (Theme hydration flash):** Intentionally left unchanged pending architectural decision on `localStorage` mirroring / `<head>` pre-paint script vs pure IndexedDB hydration.
- **Deferred — `B3D-12` (3 pre-existing React 19 ESLint errors):** Untouched and unexpanded (`PersonaStudioModal.tsx:205`, `SlideReferencePane.tsx:23`, `CodeBlock.tsx:144`).
- **Manual checks retained for human verification:**
  1. Physical speaker audio output for the 12 ambient soundboard channels and TTS voices.
  2. Real uploaded local MP3 file playback in the Soundboard.
  3. Native OS-level `prefers-reduced-motion: reduce` setting in a real desktop/mobile browser.
  4. Real assistive-technology screen-reader pass (NVDA / JAWS / VoiceOver) over modal focus traps, `role="separator"`, and `role="status"` live regions.
