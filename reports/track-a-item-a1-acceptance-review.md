# OpenBoard — Next Stage 1.1: Independent `A1` (`B3D-04`) Acceptance Review

**Date:** 2026-12-28
**Stage:** Next Stage 1.1 — Read-Only Independent Acceptance Review of Track A / Item `A1` (`B3D-04`)
**Follows:** [`reports/track-a-item-a1-b3d-04-implementation-report.md`](./track-a-item-a1-b3d-04-implementation-report.md) (`d4acd6524799a3d493bf638ee5ccab42728eeb7a`)
**Application Repository:** `D:\New folder\Miscellaneous\Projects\openboard` (`main`, local checkpoint `72c26348bd27ed29437773cb6d60e28c50ae8528`; all 5 `A1` files local and uncommitted; zero edits, commits, pushes, or deployments performed during this review)
**Audit Reports Repository:** `https://github.com/Dolphiny-1412/openboard-audit-reports`

---

## 1. Approved Scope vs. Actual Changed Files

**Authorization Verified:** User explicitly selected `(Recommended) Approve Option 1 — Authorize implementing A1 (B3D-04) now within the exact 5-file scope`.

**Newly Verified `git status --short` against `72c26348bd27ed29437773cb6d60e28c50ae8528`:**

| Approved File | Actual Status | Scope Match |
| --- | --- | --- |
| `src/lib/theme/themeBootstrap.ts` | `??` Created (`313` lines) | Exact match |
| `src/app/layout.tsx` | `M` Modified (`+7 / -0` lines) | Exact match |
| `src/lib/store/appContext.tsx` | `M` Modified (`+127 / -8` lines) | Exact match |
| `src/app/globals.css` | `M` Modified (`+5 / -0` lines) | Exact match |
| `tests/track_a1_theme_bootstrap.test.ts` | `??` Created (`527` lines, `7` tests) | Exact match |

- **Scope deviations:** **None.** Zero unrelated files modified. `B3D-12` (`PersonaStudioModal.tsx`, `SlideReferencePane.tsx`, `CodeBlock.tsx`), Track B (`B1`–`B8`), Audio Mixer, Pomodoro, Whiteboard, TTS, Graph2D/3D, FSRS, and Dexie schema remain completely untouched.
- **Git status:** All changes remain strictly local and uncommitted.

---

## 2. Independently Reproduced Automated Checks & Production Build

All checks below were **newly reproduced** during this review (not copied from `d4acd65`):

| Check | Command | Newly Reproduced Result | Notes |
| --- | --- | --- | --- |
| TypeScript | `npx tsc --noEmit` | **PASS** (`exit 0`, `0` errors) | Clean |
| Full Vitest Suite | `npm test` | **PASS** (`exit 0`, `17/17` files, `139/139` tests) | `132` baseline + `7` new `A1` tests |
| Targeted ESLint | `npx eslint src/lib/theme/themeBootstrap.ts src/app/layout.tsx src/lib/store/appContext.tsx tests/track_a1_theme_bootstrap.test.ts` | **PASS** (`exit 0`, `0` errors, `0` warnings) | `globals.css` is CSS and not linted by ESLint |
| Full Repository ESLint | `npm run lint` | **BASELINE** (`exit 1`, exact `3` errors, `0` warnings) | Confined strictly to untouched `B3D-12` lines (`PersonaStudioModal.tsx:205`, `SlideReferencePane.tsx:23`, `CodeBlock.tsx:144`) |
| Production Build | `$env:NODE_OPTIONS="--use-system-ca"; npm run build` | **PASS** (`exit 0`, `10/10` routes) | Preserved all **9 static (`○`) routes** + 1 dynamic (`ƒ /api/tts`) |

---

## 3. Independently Reproduced Live Browser Verification (`http://localhost:3000`, 1440×900)

Executed against a fresh `npm run start` server after the freshly reproduced build (`visited_origins: http://localhost:3000`, `blocked_origins: none`, **`0` ConsoleErrors** across all 42 steps):

| Check | Newly Reproduced Verdict | Observed Evidence |
| --- | --- | --- |
| 1. **Cozy Espresso** default (`/`) | **PASS** | `data-theme="cozy-dark"`, `data-reduced-motion="false"`, `--accent: #e899a8`, `0` ConsoleErrors. |
| 2. **Academic Paper + Ocean Sky** preset (`/`) | **PASS** | Warm ivory background + `--accent: #6ec1f2` / `--accent-ink: #0f70a9` immediately at DCL and post-load; zero dark or pink flash. |
| 3. **Academic Paper + Custom Hex `#1d4ed8` + Reduced Motion ON** on uncached lesson player load (`/library/linear-algebra-vectors/lesson/vectors-and-dot-product`) | **PARTIAL / FAIL (uncached SSR inline-hex accent flash)** | **Theme & Reduced Motion PASS:** `data-theme="academic-paper"`, `data-reduced-motion="true"`, and `--accent: #1d4ed8` / `--accent-fg: #ffffff` applied pre-paint at DCL (warm ivory background immediately; `BEAT 1 OF 5` text already `#1d4ed8` blue). **Accent Flash Found:** On an **uncached** first load before JS finished hydrating, three controls whose SSR HTML bakes literal `resolvedAccent.primary` hex values — the **Theme button dot**, **Play button**, and **Beat 1 progress bar** — rendered pink (`#e899a8`) at DCL before switching to `#1d4ed8` blue post-load. (Cached reloads hydrated fast enough that DCL already showed `#1d4ed8`.) |
| 4. **Midnight City** (`/`) | **PASS** | `data-theme="midnight"`, `data-reduced-motion="true"`, `--accent: #1d4ed8` at DCL and post-load; zero flash. |
| 5. **Botanical Study + Match Persona (Milo `#63b3ed`)** on `/personas` | **PASS** | `data-theme="forest-dark"`, `data-reduced-motion="true"`, `data-theme-bootstrapped="true"` at DCL (`null` post-load), `--accent: #63b3ed`, header pill `Milo`, Milo card `Active` immediately with zero Rose/pink flash. |
| 6. **Reset All Local Data** (`/settings` → hard reload `/`) | **PASS** | Restored `cozy-dark`, `data-reduced-motion="false"`, `Rose` immediately; subsequent hard reload of `/` showed `data-theme="cozy-dark"` and `data-theme-bootstrapped=null` at DCL (confirming `"openboard-theme-bootstrap-v1"` was deleted). |

---

## 4. Remaining Known Issues, Code Review Observations & Risks

1. **Pre-hydration SSR inline-hex accent flash on cold uncached loads (MEDIUM — found by independent browser test):**
   - Elements reading CSS custom properties (`var(--accent)`, `var(--accent-ink)`) paint with the bootstrapped accent at frame 0 before JS downloads.
   - Components baking JS `resolvedAccent.primary` / `resolvedAccent.onPrimary` into SSR inline `style` attributes (specifically the Theme dot in `ThemeAccentPopover.tsx` and the Play button / progress bar in `PlaybackBar.tsx`) emit literal `#e899a8` in prerendered HTML until React hydrates on uncached cold loads.
   - Fixing those components would require touching files outside the 5 approved `A1` files and was therefore **not** performed during this review.
2. **Two minor low-risk `appContext.tsx` diff observations (found by independent source audit):**
   - `updatePreferences()` (`appContext.tsx:473-475`) checks `!userEditedPreferencesRef.current` without also checking `!hydrated` when deciding whether to merge `preHydrateBoot`. Harmless in single-tab sessions, but could pull stale cross-tab `localStorage` on the first edit if another tab changed theme after hydration.
   - `deleteCustomPersona()` (`appContext.tsx:517-521`) invokes `setUserEditedPreferences(true)` inside `setStoredPreferences`'s updater function (impure state updater; cleaner hoisted outside the updater).
3. **Environmental & deployment caveats:**
   - The browser sandbox HUD tracks `ConsoleErrors` (`0`), but does not separately list non-error `console.warn` counts.
   - Any future strict `Content-Security-Policy` header will need a SHA-256 hash or nonce for `THEME_BOOTSTRAP_INLINE_SCRIPT`.
   - Pre-existing users upgrading with IndexedDB preferences saved prior to `A1` experience 1 single legacy hydration load to seed `"openboard-theme-bootstrap-v1"`.

---

## 5. Acceptance Criteria & Checkpoint Safety Assessment

| Criterion | Verdict |
| --- | --- |
| 1. Zero dark/light room-theme flash across all 4 themes | **PASS** |
| 2. Zero accent flash across presets, custom hex, and Match Persona | **PARTIAL FAIL** — **PASS** on CSS-variable elements, cached reloads, and `Match Persona`; **FAIL** on cold uncached lesson load for SSR-baked inline-hex controls (`Theme` dot, `Play` button, `Beat 1` progress bar). |
| 3. `0` console errors across tested routes & reloads | **PASS** (`0` ConsoleErrors; `console.warn` caveat noted) |
| 4. All 9 static (`○`) routes + 1 dynamic (`ƒ /api/tts`) route preserved | **PASS** |
| 5. `resetAllLocalData()` removes `"openboard-theme-bootstrap-v1"` and restores `cozy-dark` | **PASS** |
| 6. Automated suite (`139/139`), `tsc` (`0`), targeted ESLint (`0`), full ESLint (`3` untouched `B3D-12`) | **PASS** |
| 7. Protected subsystems untouched | **PASS** |

- **Acceptance Criteria Verdict:** **6/7 PASS, 1/7 PARTIAL FAIL** (Criterion 2 on cold uncached SSR inline-hex controls).
- **Safe to checkpoint?** **Technically safe** (`139/139` tests, `0` errors, zero regressions, primary dark/light `B3D-04` room-theme flash eliminated), **or** **Option C (`A1.1` narrow correction)** can cleanly eliminate the uncached inline-hex accent flash and tighten the two `appContext.tsx` guards before checkpointing.

---

## 6. Pending User Acceptance Decision

| Option | Meaning & Consequence | Status |
| --- | --- | --- |
| **A. ACCEPT `A1` + Local Checkpoint Commit** | Closes `A1` accepting the uncached SSR-inline-hex accent flash as a known limitation, creates a local-only Git checkpoint commit in `openboard`, and readies `B1` planning. | **AWAITING USER DECISION** |
| **B. ACCEPT `A1` (Keep Uncommitted)** | Accepts `A1` as-is with the same known limitation and keeps the 5 files uncommitted on top of `72c2634`. | **AWAITING USER DECISION** |
| **C. REQUEST SPECIFIC CORRECTIONS (`A1.1`)** | Keeps `A1` open and prepares a narrow correction plan (switching SSR-baked inline-hex accents in `ThemeAccentPopover` / `PlaybackBar` to `var(--accent)` / `var(--accent-fg)` + tightening the two `appContext.tsx` guards). | **AWAITING USER DECISION** |
| **D. REJECT `A1` + Rollback Proposal** | Rejects `A1` and prepares a clean rollback plan back to `72c26348bd27ed29437773cb6d60e28c50ae8528`. | **AWAITING USER DECISION** |
