# OpenBoard — Batch 3D Stage 2.1: Contrast Remediation Report

**Date:** 2026-12-27  
**Trigger:** Residual `B3D-03` Academic Paper contrast findings identified in [Batch 3D Stage 2 Independent Verification](./batch-3d-stage-2-independent-verification.md)  
**Scope:** Complete remediation of all 7 residual contrast locations (`create/page.tsx`, `MathBlock.tsx`, `CheckpointBlock.tsx`, `flashcards/page.tsx`, `TutorCallPanel.tsx`, `WhiteboardCanvas.tsx`, `PomodoroTimer.tsx`); `B3D-04` and `B3D-12` remain explicitly untouched.

---

## 1. Executive Summary

All 7 residual `B3D-03` contrast locations flagged by the independent verification pass have been resolved using semantic, theme- and board-surface-aware contrast tokens (`resolvedAccent.ink`, `var(--accent-on-dark)`, `var(--status-warning-fg)`, and `getAccessibleAccentInk(hex, resolveBoardSurfaceTheme(appTheme, boardTheme))`).

- **Vitest (`npm test`):** **PASS (`exit 0`) — 14/14 files, 123/123 tests passed** (`+8` new Stage 2.1 tests over the `115/115` baseline).
- **TypeScript (`npx tsc --noEmit`):** **PASS (`exit 0`) — 0 errors**.
- **ESLint (`npm run lint`):** **Exact 3 pre-existing baseline errors, 0 warnings, 0 new errors**.
- **Production Build (`npm run build`):** **PASS (`exit 0`) — 10/10 routes generated cleanly**.
- **Live Browser Verification (`http://localhost:3000`):** **PASS** across all 7 components in Academic Paper (`Match Persona`), Academic Paper + Dark Board override, and Cozy Espresso (`#1d4ed8` custom dark accent), with `CodeBlock` dark surface preserved, `0` console errors, and `0` failed HTTP (`>= 400`) requests.

---

## 2. Exact Files Changed (`openboard/`)

### Created (1 file)
- `tests/batch3d_stage2_1_contrast.test.ts` — 8 regression tests covering `resolveBoardSurfaceTheme`, all 4 themes × 7 accent presets × 4 custom accents (`#1d4ed8`, `#581c87`, `#fde047`, `#0f766e`), all sample-course `MathBlock` annotation colors across all 4 app themes × 3 board themes, component contrast guards across all 7 files, and `CodeBlock` dark-surface preservation.

### Modified (8 files)
- `src/lib/theme/accentContrast.ts` — Added `resolveBoardSurfaceTheme(appTheme, boardTheme)` helper.
- `src/app/create/page.tsx` — Switched all 7 `color: resolvedAccent.primary` text/icon sites (`Engine` CPU icon, `"Load sample lecture (Bode Plots)"`, `Upload` icon, `FileText` status icon, `Page N` slide labels, `Loader2` spinner, `"Tutor voice"` strong name) to `resolvedAccent.ink`, and increased disabled primary button opacity from `0.40`/`0.45` to `0.55`.
- `src/components/player/primitives/MathBlock.tsx` — Resolved board-surface-aware accessible ink via `resolveBoardSurfaceTheme(preferences.appTheme, preferences.boardTheme)` + `getAccessibleAccentInk` for `block.label` and every `ann.term` pill.
- `src/components/player/primitives/CheckpointBlock.tsx` — Resolved board-surface-aware accessible ink for `"Your Turn · Checkpoint"` badge and reaction speaker `{persona.name}:`, and switched `"Hint {idx + 1}:"` from hardcoded `#f0b892` to `var(--status-warning-fg, #f0b892)`.
- `src/app/flashcards/page.tsx` — Switched `"All caught up!"` card persona name from raw `activePersona.accentColor` to `getAccessibleAccentInk(activePersona.accentColor, preferences.appTheme)`.
- `src/components/player/TutorCallPanel.tsx` — Switched status pill and tutor transcript speaker name from raw `persona.accentColor` to `getAccessibleAccentInk(persona.accentColor, preferences.appTheme)`.
- `src/components/player/WhiteboardCanvas.tsx` — Switched floating dark draw-mode banner `PenTool` icon from `var(--accent)` to `var(--accent-on-dark, var(--accent))` and strengthened the `Clear` button border to `border-white/35 hover:bg-white/15`.
- `src/components/study/PomodoroTimer.tsx` — Switched `PomodoroCompletionToast` title from raw `activePersona.accentColor` to `getAccessibleAccentInk(activePersona.accentColor, preferences.appTheme)` and replaced dark-only `hover:bg-white/10` on its dismiss button with theme-aware `hover:opacity-80` + `color: var(--fg-muted)`.

---

## 3. Root Causes

1. **Raw `resolvedAccent.primary` / `var(--accent)` on text & icons:** `create/page.tsx`, `MathBlock.tsx`, and `CheckpointBlock.tsx` applied the raw accent swatch directly as foreground text/icon color, dropping below `2:1` when pastel accents (`#e899a8`) rendered on Academic Paper or dark custom accents (`#1d4ed8`) rendered on dark themes.
2. **Board-surface override mismatch:** `MathBlock` and `CheckpointBlock` can render on a `"dark"` or `"light"` whiteboard independent of `appTheme`; using `resolveBoardSurfaceTheme(appTheme, boardTheme)` ensures labels and sample-course math annotations (`#68d391`, `#f0b892`, `#e899a8`, `#7cc6fe`) automatically adapt between light and dark board surfaces.
3. **Un-migrated raw `persona.accentColor` and `#f0b892`:** Secondary persona/hint text in `CheckpointBlock`, `flashcards/page.tsx` (`"All caught up!"`), `TutorCallPanel`, and `PomodoroCompletionToast` bypassed `getAccessibleAccentInk` and `--status-warning-fg`.
4. **Dark floating banner using page-theme `--accent`:** `WhiteboardCanvas`'s floating draw indicator uses a fixed dark background (`rgba(20, 16, 14, 0.88)`); using `var(--accent-on-dark)` guarantees high contrast on dark surfaces even when Academic Paper's `#275678` or dark custom `#1d4ed8` is active.

---

## 4. Measured Before/After WCAG 2.2 AA Contrast Ratios

| Component & Element | Surface | Before | After | WCAG AA (`>= 4.5:1`) |
|---|---|---|---|---|
| `/create` Load sample / icons / Tutor voice (Paper, Rose) | `#f2ede5` | `#e899a8` (`1.89:1`) | `#c72d4a` (**`4.62:1`**) | **PASS** |
| `/create` Load sample / icons / Tutor voice (Cozy, `#1d4ed8`) | `#241c19` | `#1d4ed8` (`2.50:1`) | `#5d81e9` (**`4.61:1`**) | **PASS** |
| `MathBlock` label (Paper, Match board, Rose) | `#f5f0e8` | `#e899a8` (`1.94:1`) | `#c72d4a` (**`4.74:1`**) | **PASS** |
| `MathBlock` label (Paper, Dark board, `#275678`) | `#241c19` | `#275678` (`2.14:1`) | `#438dc2` (**`4.64:1`**) | **PASS** |
| `MathBlock` annotation `v·w > 0` (`#68d391`, Paper) | `#f5f0e8` | `#68d391` (`1.64:1`) | `#237944` (**`4.76:1`**) | **PASS** |
| `MathBlock` annotation `v·w = 0` (`#f0b892`, Paper) | `#f5f0e8` | `#f0b892` (`1.55:1`) | `#a95217` (**`4.74:1`**) | **PASS** |
| `MathBlock` annotation `v·w < 0` (`#e899a8`, Paper) | `#f5f0e8` | `#e899a8` (`1.94:1`) | `#c72d4a` (**`4.74:1`**) | **PASS** |
| `MathBlock` annotation `f_y` (`#7cc6fe`, Paper) | `#f5f0e8` | `#7cc6fe` (`1.63:1`) | `#016cbe` (**`4.76:1`**) | **PASS** |
| `CheckpointBlock` badge (Paper, Rose) | `#f5f0e8` | `#e899a8` (`1.94:1`) | `#c72d4a` (**`4.74:1`**) | **PASS** |
| `CheckpointBlock` Hint label (Paper) | `#f5f0e8` | `#f0b892` (`1.55:1`) | `#9a3412` (**`6.44:1`**) | **PASS** |
| `CheckpointBlock` persona reaction name (Paper, Rose) | `#f5f0e8` | `#e899a8` (`1.94:1`) | `#c72d4a` (**`4.74:1`**) | **PASS** |
| `Flashcards` `"All caught up!"` persona name (Paper, Rose) | `#f2ede5` | `#e899a8` (`1.89:1`) | `#c72d4a` (**`4.62:1`**) | **PASS** |
| `TutorCallPanel` status pill & speaker (Paper, Rose) | `#f2ede5` | `#e899a8` (`1.89:1`) | `#c72d4a` (**`4.62:1`**) | **PASS** |
| `WhiteboardCanvas` `PenTool` on dark banner (Paper `#275678`) | `#14100e` | `#275678` (`2.42:1`) | `#438dc2` (**`5.25:1`**) | **PASS** |
| `WhiteboardCanvas` `PenTool` on dark banner (`#1d4ed8`) | `#14100e` | `#1d4ed8` (`2.82:1`) | `#5d81e9` (**`5.21:1`**) | **PASS** |
| `PomodoroCompletionToast` title (Paper, Rose) | `#f2ede5` | `#e899a8` (`1.89:1`) | `#c72d4a` (**`4.62:1`**) | **PASS** |

---

## 5. Verification Results vs Baseline

| Check | Stage 2 Baseline | Stage 2.1 Final Result |
|---|---|---|
| **Vitest (`npm test`)** | 13/13 files, 115/115 passed | **PASS (`exit 0`) — 14/14 files, 123/123 passed** (`+8` new tests) |
| **TypeScript (`npx tsc --noEmit`)** | 0 errors | **PASS (`exit 0`) — 0 errors** |
| **ESLint (`npm run lint`)** | 3 pre-existing errors, 0 warnings | **Exact 3 pre-existing errors, 0 warnings, 0 new errors** (`PersonaStudioModal.tsx:205`, `SlideReferencePane.tsx:23`, `CodeBlock.tsx:144`) |
| **Production Build (`npm run build`)** | 10/10 routes | **PASS (`exit 0`) — 10/10 routes compiled & generated** |

---

## 6. Live Browser Verification & Protected Systems

- **Academic Paper (`Match Persona` `#e899a8`) — PASS:**
  - `/create`: `"Load sample lecture (Bode Plots)"`, `Upload`, `Engine` CPU, `FileText`, and `Page 1–5` labels all verified at `rgb(199, 45, 74)` (`#c72d4a`).
  - `MathBlock` (Beats 3–5): labels `#c72d4a`, annotations `#237944`, `#a95217`, `#c72d4a`. Switching `OptionsDrawer` Board surface to `"Dark board"` inside Academic Paper automatically switched labels/annotations to light `#e899a8` / `#68d391` / `#f0b892`.
  - `CheckpointBlock`: `"YOUR TURN · CHECKPOINT"` & `"Rose:"` at `#c72d4a`, `"Hint 1:"` at burnt-orange `#9a3412`.
  - `TutorCallPanel`: `"Connected · Push mic or type below"` & `"Rose"` at `#c72d4a`, closed via Escape.
  - `WhiteboardCanvas` draw bar: `PenTool` via `var(--accent-on-dark)` (`#e899a8` on dark banner) + `border-white/35` `Clear` button.
  - `CodeBlock`: fixed dark `#141110` editor surface & `#f0b892` callout preserved unchanged.
  - `/flashcards`: crisp dark ink across Question, Answer, deck controls, and FSRS rating buttons.
- **Cozy Espresso + `#1d4ed8` custom dark accent — PASS:**
  - `/create` buttons/icons and `WhiteboardCanvas` `PenTool` icon verified at lightened `rgb(93, 129, 233)` (`#5d81e9`).
- **Protected Systems (Audio Mixer, Pomodoro, Whiteboard compositing, Lesson Player, Graph2D/Graph3D, CodeBlock, TTS, FSRS, Persona Studio, IndexedDB):** **0 regressions**, `0` console errors, `0` HTTP `>= 400` failures.

---

## 7. Deferred Items & Outstanding Manual Checks

- **`B3D-04` (Theme hydration flash):** Explicitly deferred; untouched.
- **`B3D-12` (3 pre-existing React 19 ESLint errors):** Explicitly untouched (`PersonaStudioModal.tsx:205`, `SlideReferencePane.tsx:23`, `CodeBlock.tsx:144`).
- **Manual checks retained:** Physical speaker audio output, real uploaded MP3 playback, native OS `prefers-reduced-motion`, real screen-reader pass, and live visual triggering of `PomodoroCompletionToast` completion timer (verified via code + unit test + contrast calculation; not waited 15+ minutes in live browser).
