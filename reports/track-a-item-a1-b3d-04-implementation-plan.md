# OpenBoard — Track A / Item A1 (`B3D-04`): Initial SSR/Hydration Theme Flash Implementation Plan

**Date:** 2026-12-28
**Stage:** Next Stage 1 — Track A / Item `A1` (`B3D-04`) Planning & Investigation Only
**Status:** **PROPOSAL FOR REVIEW — NO APPLICATION CODE MODIFIED**
**Follows:** [`reports/batch-3d-formal-closure-and-decision-record.md`](./batch-3d-formal-closure-and-decision-record.md) (`953c175d1141877a50fc277a1868aef665b515d4`)
**Application Repository:** `D:\New folder\Miscellaneous\Projects\openboard` (`main`, clean local checkpoint `72c26348bd27ed29437773cb6d60e28c50ae8528`)
**Audit Reports Repository:** `https://github.com/Dolphiny-1412/openboard-audit-reports`

---

## 1. Scope Boundaries Confirmed

- **In Scope (Planning Only):** Track A, Item **`A1` (`B3D-04` — Initial SSR/Hydration Theme Flash)** only.
- **Explicitly Out of Scope:**
  - `A2` (`B3D-12` — 3 pre-existing React 19 ESLint errors: `PersonaStudioModal.tsx:205`, `SlideReferencePane.tsx:23`, `CodeBlock.tsx:144`).
  - Track B (`B1`–`B8`), including `B1` (scheduled strictly *after* `A1` is implemented and verified).
  - Visual redesign or modification of existing themes, accent presets, Audio Mixer, Pomodoro, Whiteboard, TTS, or IndexedDB schemas.
- **Strict Read-Only Verification:** Zero application source files, tests, or Git commits were modified in `openboard` during this planning stage.

---

## 2. Verified Current Behavior & Complete Theme Lifecycle Trace

Inspection of the actual source at checkpoint `72c2634` confirms the exact end-to-end theme lifecycle:

### Step 1 — Server Render & Static Prerendering (`src/app/layout.tsx:45-61`)
- `RootLayout` renders `<html lang="en" data-theme="cozy-dark" suppressHydrationWarning className={...}>`.
- Next.js 16 statically prerenders 9 of 10 routes (`○`); every HTML response arrives with `data-theme="cozy-dark"` and **no** `<head>` pre-paint script.
- `next.config.ts` defines no custom CSP header.

### Step 2 — First-Paint CSS (`src/app/globals.css:3-105, 167-172`)
- Before JavaScript executes, `:root, [data-theme="cozy-dark"]` resolves `--bg: #14100e`, `--bg-elevated: #1c1614`, `--bg-card: #241c19`, `--fg: #f6ede6`, `--accent: #e899a8`, etc.
- `globals.css:167-172` defines:
  ```css
  body {
    background-color: var(--bg);
    color: var(--fg);
    font-family: var(--font-rounded), system-ui, -apple-system, sans-serif;
    transition: background-color 220ms ease, color 220ms ease;
  }
  ```

### Step 3 — Client Hydration & Initial Mount (`src/lib/store/appContext.tsx:125-136, 329-342`)
- `AppProvider` initializes `preferences` synchronously to `DEFAULT_PREFERENCES` (`appTheme: "cozy-dark"`, `accentPreset: "persona"`, `customAccentHex: ""`, `reducedMotion: false`) and `hydrated` to `false`.
- On initial mount — **before** IndexedDB resolves — `appContext.tsx:329-342` executes a `useEffect` that immediately writes `data-theme="cozy-dark"`, `data-reduced-motion`, and all 7 `--accent*` / `--focus-ring` inline styles onto `document.documentElement`.

### Step 4 — Asynchronous IndexedDB Hydration (`src/lib/store/appContext.tsx:212-251`, `src/lib/providers/storage/dexie.ts:81-91`)
- `AppProvider`'s `hydrate()` `useEffect` calls `Promise.all([localStorageProvider.getPreferences(), ...])`, which opens Dexie (`openboard-local-v1`) and reads `db.preferences.get("default")` asynchronously.
- Only *after* the IndexedDB transaction settles (typically 15–80 ms after first paint) does `setPreferences(savedPrefs)` run and trigger `appContext.tsx:329-342` to update `document.documentElement.setAttribute("data-theme", preferences.appTheme)` and `--accent*`.

### Step 5 — `resetAllLocalData()` Behavior (`src/lib/store/appContext.tsx:453-465`)
- Calls `localStorageProvider.clearLocalData()` (IndexedDB), `clearPersistedAmbientMix()` (`openboard-ambient-mix-v1`), and `clearPersistedPomodoroSessions()` (`ob-pomo-*` prefix), then resets React state to `DEFAULT_PREFERENCES`.
- Does **not** currently know about any theme bootstrap `localStorage` key because none exists yet.

---

## 3. Confirmed Root Cause (Three Compounding Mechanisms)

The initial theme flash documented in `B3D-04` is caused by **three interacting factors** verified in the source:

1. **Async-only storage for theme preferences:** Theme and accent settings live exclusively in IndexedDB (`dexie.ts`), which is inherently asynchronous and cannot be read synchronously before first paint. Every non-default theme (`academic-paper`, `midnight`, `forest-dark`) and every non-default accent flashes `cozy-dark` + default Rose on hard reload (`F5`) or direct URL navigation.
2. **220 ms `body` background crossfade during hydration:** Because `body` has `transition: background-color 220ms ease, color 220ms ease` (`globals.css:171`) while inner cards (`var(--bg-card)`, `var(--bg-elevated)`) snap immediately when `data-theme` changes, switching from `cozy-dark` to `academic-paper` after first paint causes a visible ~220 ms hybrid state where ivory/white cards sit over a dark-to-brown fading `<body>` background (the exact visual artifact observed in Stage 1 audit).
3. **Unprotected mount `useEffect` clobber hazard (critical implementation constraint):** Even if a `<head>` script pre-paints `data-theme="academic-paper"`, the existing `appContext.tsx:329-342` `useEffect` currently runs unconditionally on mount with `DEFAULT_PREFERENCES` (`cozy-dark`) *before* IndexedDB resolves — which would revert `<html>` back to `cozy-dark` and create a **double flash** unless guarded!

---

## 4. Proposed Solution (Recommended — Option 1)

### Architecture Overview
Introduce a tiny, pure, dependency-free theme bootstrap module (`src/lib/theme/themeBootstrap.ts`) backed by a versioned `localStorage` mirror (`"openboard-theme-bootstrap-v1"` — matching `AMBIENT_MIX_STORAGE_KEY = "openboard-ambient-mix-v1"` in `src/lib/audio/mixerState.ts:8`) paired with a static blocking `<head>` inline script in `src/app/layout.tsx` and a hydration-safe guard in `src/lib/store/appContext.tsx`.

### Key Design Details

#### 4.1 Resolved-Token Bootstrap Snapshot (`src/lib/theme/themeBootstrap.ts`)
Store a small, strictly validated JSON payload under `"openboard-theme-bootstrap-v1"`:

```ts
export const THEME_BOOTSTRAP_STORAGE_KEY = "openboard-theme-bootstrap-v1";
const THEME_BOOTSTRAP_SCHEMA_VERSION = 1;

export interface ThemeBootstrapSnapshot {
  version: 1;
  appTheme: AppTheme;            // validated against allowlist: "cozy-dark" | "midnight" | "forest-dark" | "academic-paper"
  accentPreset: AccentPreset;    // validated against ACCENT_PRESETS allowlist
  customAccentHex: string;       // "" or validated #rrggbb
  reducedMotion: boolean;        // user's in-app reduced-motion toggle
  accent: {
    primary: string;             // validated #rrggbb
    onPrimary: string;           // "#14100e" | "#ffffff"
    ink: string;                 // validated #rrggbb
    onDarkSurface: string;       // validated #rrggbb
    secondary: string;           // validated #rrggbb
    soft: string;                // validated rgba(...)
  };
}
```

**Why store already-resolved `accent` tokens?**
- When `accentPreset === "persona"`, the active accent depends on `activePersona` (which may be a custom persona stored in IndexedDB) and `getAccessibleAccentInk()`'s HSL contrast solver (`src/lib/theme/accentContrast.ts:137-182`).
- Caching the already-resolved 6 accent tokens avoids duplicating `DEFAULT_PERSONAS`, `ACCENT_PRESETS`, or the WCAG contrast binary search inside the blocking `<head>` script, keeping the inline script tiny (~1 KB) while working seamlessly for **all 4 themes, all 7 presets, `"persona"` (including custom personas), and custom hex accents**.

#### 4.2 Pure Injectable Helpers (`src/lib/theme/themeBootstrap.ts`)
Mirroring the Batch 2A `mixerState.ts` pattern:
- `parseThemeBootstrap(raw: string | null): ThemeBootstrapSnapshot | null` — strict allowlist + regex validation (`/^#[0-9a-fA-F]{6}$/`, `/^rgba\(\s*\d{1,3}\s*,\s*\d{1,3}\s*,\s*\d{1,3}\s*,\s*(?:0|1|0?\.\d+)\s*\)$/`). Rejects malformed JSON, unknown schema versions, or tampered strings safely.
- `loadThemeBootstrap(storage?: StorageLike | null): ThemeBootstrapSnapshot | null` — wrapped in `try/catch` for private browsing / disabled storage.
- `saveThemeBootstrap(snapshot: ThemeBootstrapSnapshot, storage?: StorageLike | null): void` — wrapped in `try/catch` for quota/storage errors.
- `clearThemeBootstrap(storage?: StorageLike | null): void` — removes `"openboard-theme-bootstrap-v1"` cleanly, never throws.
- `applyThemeBootstrapToRoot(root: HTMLElement, snapshot: ThemeBootstrapSnapshot, osReducedMotion: boolean): void` — shared DOM application semantics (sets `data-theme`, `data-reduced-motion`, `data-theme-bootstrapped="true"`, and all 7 CSS custom properties including `--focus-ring`).
- `THEME_BOOTSTRAP_INLINE_SCRIPT: string` — static build-time constant IIFE executed synchronously in `<head>` with the exact same allowlist/regex checks, OS `matchMedia("(prefers-reduced-motion: reduce)")` check, and `try/catch` wrapper. **Zero user input is ever interpolated into the `<script>` tag.**

#### 4.3 Blocking Pre-Paint Injection (`src/app/layout.tsx`)
- Render a `<head>` element inside `<html lang="en" data-theme="cozy-dark" suppressHydrationWarning ...>` containing:
  ```tsx
  <head>
    <script
      id="openboard-theme-bootstrap"
      dangerouslySetInnerHTML={{ __html: THEME_BOOTSTRAP_INLINE_SCRIPT }}
    />
  </head>
  ```
- Executes synchronously during HTML parsing **before** `<body>` is parsed or painted.
- Because `data-theme` is applied on `<html>` *before* `<body>` paints, `body`'s `transition: background-color 220ms ease, color 220ms ease` (`globals.css:171`) does **not** trigger on initial page load, eliminating the mixed dark-background / light-card artifact completely while preserving the smooth 220 ms crossfade when the user interactively switches themes later!
- `<html suppressHydrationWarning>` is already in place (`layout.tsx:54`), preventing React hydration warnings for `data-theme`, `data-reduced-motion`, `data-theme-bootstrapped`, and inline `style` custom properties on `<html>`.

#### 4.4 Hydration-Safe Lifecycle & Double-Flash Prevention (`src/lib/store/appContext.tsx`)
1. **Preserve SSR/Client Initial Render Parity:** Keep `useState<UserPreferences>(DEFAULT_PREFERENCES)` unchanged during initial render so the initial client VDOM matches SSR HTML 100% (**zero React hydration mismatches** on components using `preferences.appTheme` or `resolvedAccent` in JSX/inline styles).
2. **Track Explicit User Edits Pre-Hydration:** Add a `userEditedPreferencesRef = useRef(false)` set to `true` inside `updatePreferences()` (and `deleteCustomPersona()` when resetting `activePersonaId`), preventing late IndexedDB resolution from clobbering an immediate user interaction (consistent with Batch 2A's `hasUserInteracted` guard in `mixerState.ts`).
3. **Prevent Mount Clobber (No Double Flash):**
   - On client mount (post-hydration `useEffect`), read `loadThemeBootstrap()` synchronously. If present and `!userEditedPreferencesRef.current`, immediately seed `preferences`'s theme/accent/reducedMotion fields so JS-driven inline styles (`resolvedAccent.ink`, `WhiteboardCanvas`) align in the very first post-mount commit without waiting for IndexedDB.
   - In the DOM-sync `useEffect` (`appContext.tsx:329-342`), while `!hydrated && !userEditedPreferencesRef.current && root.getAttribute("data-theme-bootstrapped") === "true"`:
     - Do **not** overwrite `data-theme` or `--accent*` back to `DEFAULT_PREFERENCES` (`cozy-dark`).
     - Still keep `data-reduced-motion` aligned if OS preference changes.
   - Once `hydrated === true` (or `userEditedPreferencesRef.current === true`), write the authoritative `data-theme`, `data-reduced-motion`, and all 7 CSS variables to `document.documentElement`, remove `data-theme-bootstrapped`, and call `saveThemeBootstrap(...)` so `localStorage` stays continuously mirrored with IndexedDB — including when:
     - the user changes Study Room theme, accent preset, custom hex accent, active persona, or reduced-motion toggle;
     - a custom persona's colors are edited via `saveCustomPersona()`;
     - a legacy user upgrades with existing IndexedDB preferences (auto-populates `localStorage` on first load so every subsequent load is flash-free).
4. **Clean Reset (`resetAllLocalData()` in `src/lib/store/appContext.tsx:453-465`):**
   - Call `clearThemeBootstrap()`.
   - Remove `data-theme-bootstrapped` on `document.documentElement` (if in browser).
   - Reset `userEditedPreferencesRef.current = true` (so no stale in-flight hydrate overrides reset), reset `preferences` to `DEFAULT_PREFERENCES`, and let the DOM-sync effect restore `cozy-dark` cleanly.

#### 4.5 CSS Check (`src/app/globals.css`)
- **No destructive changes required to existing theme palettes or transitions.**
- Keep `body { transition: background-color 220ms ease, color 220ms ease; }` intact for interactive theme switching, and preserve both `:root[data-reduced-motion="true"] body { transition-duration: 0.01ms; }` and `@media (prefers-reduced-motion: reduce)` rules.
- *(Optional defensive safeguard to confirm during implementation:)* If any browser still triggers a 1-frame body transition during pre-hydration bootstrap, adding a targeted `[data-theme-bootstrapped="true"] body { transition: none !important; }` rule in `globals.css` guarantees zero background transition until React hydration removes `data-theme-bootstrapped`, while leaving interactive theme transitions 100% unchanged!

---

## 5. Alternatives Considered & Trade-Offs

| Option | Approach | Pros | Cons / Why Selected or Rejected |
| --- | --- | --- | --- |
| **Option 1 (Recommended)** | `localStorage` resolved-token mirror (`openboard-theme-bootstrap-v1`) + static blocking `<head>` inline script + `appContext.tsx` hydration guard | Preserves static prerendering (`9/10` static routes); zero theme/surface/CSS-accent flash across all 4 themes, 7 presets, custom hex, and custom personas; works offline/local-first; zero hydration mismatch; tiny (~1 KB) inline script; clean fallback if `localStorage` is unavailable. | Single legacy-upgrade load still reads IndexedDB once to seed `localStorage`; if a strict CSP without inline script hashes is added in future deployment, requires adding a SHA-256 hash or nonce. |
| **Option 2** | Cookie-backed SSR theme (`cookies()` in `layout.tsx`) | Theme attribute rendered directly in server HTML without inline JS. | **Rejected:** Calling `cookies()` in `RootLayout` opts the entire app out of Next.js static prerendering (converting all 9 static routes to dynamic SSR `ƒ`), breaks static export/offline assumptions, duplicates cookie size on every HTTP request, and still cannot know OS `prefers-reduced-motion` server-side. |
| **Option 3** | CSS-only `@media (prefers-color-scheme: light)` | Zero JS required. | **Rejected:** Cannot represent OpenBoard's 4 themes (`cozy-dark`, `midnight`, `forest-dark`, `academic-paper`), overrides explicit user theme choice (e.g., Cozy Espresso on a light OS), and cannot restore accent presets or custom hex accents. |
| **Option 4** | Hide `body` (`opacity: 0` / `visibility: hidden`) until IndexedDB hydrates | Eliminates visible color switch during async load. | **Rejected:** Replaces a theme flash with a blank screen delay on every visit, degrades FCP/LCP, and leaves the page invisible if JS is delayed or blocked. |

---

## 6. Exact Files Expected to Change (If Approved)

| File | Action | Purpose |
| --- | --- | --- |
| `src/lib/theme/themeBootstrap.ts` | **Create** | Versioned `localStorage` snapshot schema, strict parser/validator, `loadThemeBootstrap`, `saveThemeBootstrap`, `clearThemeBootstrap`, `applyThemeBootstrapToRoot`, and static `THEME_BOOTSTRAP_INLINE_SCRIPT`. |
| `src/app/layout.tsx` | **Modify** | Inject `<head><script id="openboard-theme-bootstrap" dangerouslySetInnerHTML={{ __html: THEME_BOOTSTRAP_INLINE_SCRIPT }} /></head>` inside `<html>`. |
| `src/lib/store/appContext.tsx` | **Modify** | Guard mount DOM-sync against reverting bootstrapped `<html>` state before `hydrated`; seed theme state post-mount; mirror resolved tokens via `saveThemeBootstrap()` on hydrate & updates; clear via `clearThemeBootstrap()` in `resetAllLocalData()`. |
| `src/app/globals.css` | **Modify (minimal, ~3 lines)** | Add `[data-theme-bootstrapped="true"] body { transition: none !important; }` so pre-hydration bootstrap never animates `body` background/color while keeping interactive theme crossfade intact. |
| `tests/track_a1_theme_bootstrap.test.ts` | **Create** | Comprehensive regression tests for schema validation, inline script execution against JSDOM, double-flash prevention, reduced-motion sync, storage failure resilience, and `resetAllLocalData()` cleanup. |

*(Zero changes to `PersonaStudioModal.tsx`, `SlideReferencePane.tsx`, `CodeBlock.tsx`, `AmbientBackdrop.tsx`, Audio Mixer, Pomodoro, Whiteboard, TTS, or Dexie schema.)*

---

## 7. Risks, Accessibility, Reduced-Motion & Rollback Analysis

### Hydration & SSR Risks
- **Risk:** React hydration mismatch if `<html ...>` or child JSX diverges between SSR and initial client render.
- **Mitigation:** Inline script mutates **only** `document.documentElement` (already marked `suppressHydrationWarning` at `layout.tsx:54`). `AppProvider` keeps `useState(DEFAULT_PREFERENCES)` on initial render so all child JSX and inline styles match SSR byte-for-byte on hydration; post-mount seeding runs inside `useEffect`.

### Accessibility & Reduced-Motion Implications
- **Contrast preservation:** Storing and applying the already-resolved WCAG AA accent tokens (`--accent`, `--accent-fg`, `--accent-ink`, `--accent-on-dark`, `--accent-2`, `--accent-soft`, `--focus-ring`) ensures Academic Paper and dark themes never briefly render low-contrast pastel text/rings during page load.
- **Reduced motion:** Inline script also evaluates `parsed.reducedMotion || window.matchMedia("(prefers-reduced-motion: reduce)").matches` and sets `data-reduced-motion="true"` before first paint, preventing even a 1-frame decorative CSS animation flash on reload when reduced motion is enabled.
- **Photosensitivity:** Eliminating the dark-to-bright (`#14100e` → `#f8f5ef`) hard-reload flash improves visual comfort for photosensitive users on Academic Paper.

### Regression Risks
- **Stale `localStorage` after `resetAllLocalData()`:** Mitigated by calling `clearThemeBootstrap()` inside `resetAllLocalData()` and testing it directly.
- **Custom persona color edit drift:** Mitigated by mirroring `resolvedAccent` whenever `hydrated` is true and `preferences.appTheme` or `resolvedAccent` changes (which automatically covers `saveCustomPersona` and `deleteCustomPersona`!).
- **Corrupted / tampered `localStorage` or blocked storage (Incognito/iframe):** Strict allowlist/regex validation + `try/catch` around all `localStorage` and `JSON.parse` calls ensures safe fallback to `cozy-dark` with zero runtime errors.
- **Future strict CSP header:** If a production host later enforces `Content-Security-Policy: script-src 'self'` without `'unsafe-inline'`, the static inline script will require adding its SHA-256 hash (or switching to a request nonce). Documented as a deployment note.

### Rollback Strategy
- Cleanly isolated to 1 new helper module, 1 new test file, and small localized edits in `layout.tsx`, `appContext.tsx`, and `globals.css`.
- Because `openboard` now has local checkpoint `72c26348bd27ed29437773cb6d60e28c50ae8528`, full rollback is a single `git checkout -- ...` / `git restore` with zero database migration or schema impact (`openboard-local-v1` IndexedDB is completely untouched).

---

## 8. Comprehensive Test & Verification Plan (For Implementation Stage)

### Automated Tests (Vitest — New `tests/track_a1_theme_bootstrap.test.ts` + Full Suite)
1. **Schema & validation:** Valid snapshots for all 4 themes (`cozy-dark`, `midnight`, `forest-dark`, `academic-paper`), all 7 accent presets, and custom hex accents round-trip cleanly.
2. **Malformed / adversarial storage:** Invalid JSON, unknown `version`, invalid `appTheme` (e.g., `"evil"` / XSS payload), malformed hex/rgba tokens, or throwing `StorageLike` return `null` without throwing.
3. **Inline script execution (`THEME_BOOTSTRAP_INLINE_SCRIPT`):** Executing the actual inline script string in JSDOM against populated `localStorage` sets `data-theme`, `data-reduced-motion`, `data-theme-bootstrapped="true"`, and all 7 CSS custom properties on `document.documentElement` synchronously before React mounts.
4. **Reduced-motion pre-paint:** Inline script sets `data-reduced-motion="true"` when either `snapshot.reducedMotion === true` OR `window.matchMedia("(prefers-reduced-motion: reduce)")` matches.
5. **Double-flash / mount-clobber prevention:** Mounting `AppProvider` when `document.documentElement` is pre-bootstrapped to `academic-paper` does **not** revert `data-theme` to `cozy-dark` while Dexie `getPreferences()` is still pending.
6. **Late hydration vs. user edit race:** Changing theme via `updatePreferences()` before Dexie resolves is not overwritten when Dexie finishes hydrating.
7. **Reset cleanup:** `clearThemeBootstrap()` and `resetAllLocalData()` remove `"openboard-theme-bootstrap-v1"` and restore `data-theme="cozy-dark"`.
8. **Full regression baseline:**
   - `npm test` (expect `17/17` files, `132 + N` tests passing)
   - `npx tsc --noEmit` (`0` errors)
   - Targeted ESLint on all A1 created/modified files (`0` errors, `0` warnings)
   - Full `npm run lint` (exact `3` pre-existing untouched `B3D-12` errors, `0` warnings)
   - `npm run build` (`10/10` routes, preserving `9` static `○` routes + `1` dynamic `ƒ /api/tts`)

### Live Browser Verification (Production Server `http://localhost:3000`)
1. Switch to **Academic Paper** + custom accent (e.g., `#1d4ed8` or Ocean Sky), hard-refresh (`F5` / `Ctrl+Shift+R`) across `/`, `/library`, `/flashcards`, and `/settings`:
   - Confirm `0` React hydration warnings/errors in browser console.
   - Confirm `document.documentElement.getAttribute("data-theme") === "academic-paper"` immediately on initial document load with **no dark-to-light flash** or dark background bleed behind light cards.
2. Repeat hard-refresh verification for **Midnight City**, **Botanical Study**, and **Cozy Espresso**.
3. Test **Match Persona** with a custom persona color and verify custom persona accent survives hard-refresh without Rose flash.
4. Trigger **Reset All Local Data** on `/settings`, verify `"openboard-theme-bootstrap-v1"` is removed from `localStorage`, and confirm hard-refresh cleanly loads `cozy-dark`.
5. Confirm interactive theme switching in `ThemeAccentPopover` still transitions smoothly under normal motion and snaps cleanly under reduced motion.

---

## 9. Measurable Acceptance Criteria

`A1` (`B3D-04`) will be considered complete only when **all** of the following hold:
1. Hard reload (`F5` / direct URL navigation) with `academic-paper`, `midnight`, or `forest-dark` saved paints the saved theme from frame 0 with **zero dark/light background flash** and **zero mixed dark-body/light-card bleed**.
2. Saved accent tokens (all 7 presets, `persona` including custom personas, and custom hex) apply before first paint and remain WCAG AA contrast-safe.
3. **Zero** React hydration warnings or console errors occur across all routes.
4. `next build` preserves all **9 static (`○`) routes** and **1 dynamic (`ƒ /api/tts`) route** (`10/10` total).
5. `resetAllLocalData()` removes `"openboard-theme-bootstrap-v1"` and restores default `cozy-dark`.
6. All existing `132` tests + all new `A1` tests pass; `tsc --noEmit` = `0` errors; targeted ESLint = `0` errors/warnings; full ESLint remains at the exact `3` untouched `B3D-12` errors.
7. Protected subsystems (Audio Mixer, Pomodoro, Whiteboard, TTS, Graph2D/3D, FSRS, Persona Studio, IndexedDB) remain completely unaffected.

---

## 10. Remaining Uncertainties (Flagged Before Implementation)

1. **JS-inline-styled elements during the 1-frame React hydration window:** CSS-variable-driven surfaces, backgrounds, text, borders, and `var(--accent*)` elements paint with the saved theme at frame 0 (before JS). A few components pass `resolvedAccent.ink` or `preferences.appTheme` via React inline `style` props (for example, `WhiteboardCanvas` board theme when `boardTheme === "match"`). Seeding `preferences` synchronously on client mount (post-hydration `useEffect`) minimizes any inline-style update to a single post-hydration commit (~1 frame) without causing React hydration mismatches; we will verify during live browser testing whether any visible inline-style flicker remains on `/library/.../lesson/...`.
2. **Legacy first-load migration:** Existing users who already saved a non-default theme in IndexedDB prior to `A1` will have 1 single legacy hydration load that seeds `"openboard-theme-bootstrap-v1"`; every subsequent visit/reload will be flash-free.
3. **Future strict CSP environments:** If OpenBoard is later deployed behind a strict `Content-Security-Policy` disallowing inline scripts, a SHA-256 hash of `THEME_BOOTSTRAP_INLINE_SCRIPT` (or nonce) will need to be included in `script-src`.

---

## 11. User Approval Gate

**No implementation has started.** Please review this plan and choose how you would like to proceed:
- **Approve Option 1** to authorize implementing **Track A — Item `A1` (`B3D-04`)** within the exact 5-file scope above.
- **Request modifications** (e.g., adjust key name, skip `globals.css` rule, or change fallback behavior).
- **Defer / hold `A1`** without modifying application code.
