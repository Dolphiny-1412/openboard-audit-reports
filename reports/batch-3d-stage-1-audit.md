# OpenBoard — Batch 3D: Final UI Polish & Interaction Audit Report
## Stage 1: Comprehensive Read-Only Audit

**Date:** 2026-12-27  
**Mode:** Strictly Read-Only (No source, dependency, or database changes made)

---

## Summary Table

| Finding ID | Severity | Area | Description | Recommended Action |
|---|---|---|---|---|
| **B3D-01** | **HIGH** | Modal / Stacking | `PersonaStudioModal` (`z-50`) is trapped inside `<main className="relative z-10">`, rendering underneath `<header className="sticky top-0 z-40">`, and background page scrolls while open. | Render modals via `createPortal(..., document.body)` (or lift modal stacking context above `z-40`) and add body scroll locking in `useModalFocusTrap`. |
| **B3D-02** | **HIGH** | Modal / Responsive | `ShortcutsModal` lacks `max-h-[88vh] overflow-y-auto`, causing its 22 shortcuts (~900 px stacked) to clip vertically off-screen on `360×800` / `390×844` mobile viewports. | Add `max-h-[88vh] overflow-y-auto` (matching `PersonaStudioModal`) and tighten mobile padding on `ShortcutsModal`. |
| **B3D-03** | **HIGH** | Theme / WCAG Contrast | Academic Paper fails WCAG AA contrast on hardcoded pastel inline colors: Flashcard FSRS buttons (`#e899a8`, `#f0b892`, `#68d391`, `#7cc6fe`), inline `#68d391` notices/badges, `#f0b892` transcript quiz badge, `resolvedAccent.primary` text/icons on Home, and pastel per-persona/course/block labels. | Route accent text/icons to `resolvedAccent.ink` / `var(--accent-ink)` and run pastel semantic/persona/course badge colors through `getAccessibleAccentInk(color, appTheme)`. |
| **B3D-04** | **MEDIUM** | Theme / Hydration | Hard reload (`F5` / direct URL visit) when `academic-paper` is saved flashes `cozy-dark` before IndexedDB hydrates, briefly mixing dark background with light surfaces. | Mirror lightweight theme/accent attributes to `localStorage` + a tiny blocking `<head>` bootstrap script (or keep current IndexedDB-only hydration if flash is acceptable — decision required). |
| **B3D-05** | **MEDIUM** | Empty States | `/library` search and `/personas` Role × Dynamic filters render blank whitespace with zero guidance or recovery button when 0 items match. | Add explicit 0-match empty-state cards with a one-click `"Clear search"` / `"Reset filters"` button on both pages. |
| **B3D-06** | **MEDIUM** | Player / A11y & Theme | Desktop `LessonPlayer` split-pane resize handle uses `bg-white/30` / `hover:bg-white/10` (invisible on Academic Paper) and lacks `role="separator"`, `aria-orientation`, `aria-label`, and keyboard resize support. | Replace hardcoded white classes with semantic border/muted tokens and add `role="separator"`, `aria-orientation="vertical"`, `aria-valuenow`, and ArrowLeft/ArrowRight support. |
| **B3D-07** | **MEDIUM** | Accent Consistency | `OptionsDrawer` sliders and `ThemeAccentPopover` checkbox hardcode `accent-rose-300`; `/library` active subject filter pill uses `activePersona.accentColor` instead of `resolvedAccent.primary`; `ShortcutsModal` headings use `var(--accent)` instead of `var(--accent-ink)`. | Replace `accent-rose-300` with `style={{ accentColor: resolvedAccent.primary }}`, align `/library` subject pills with `resolvedAccent`, and use `var(--accent-ink)` in `ShortcutsModal`. |
| **B3D-08** | **MEDIUM** | Responsive / Mobile | Narrow mobile (`360×800`) course action bar wraps `"Export Course JSON"` to 3 lines (`62px` tall) beside 2-line buttons; `Graph3DBlock` header wraps its title to 3 lines (`137.56×60px`) at `390×844`; `CodeBlock` header lacks `flex-wrap`/`truncate`. | Add `flex-wrap` on `/library/[courseId]` action bar and `Graph3DBlock` header, and `min-w-0 truncate` + `shrink-0` on `CodeBlock` header title/actions. |
| **B3D-09** | **LOW** | Popover / Copy | `ThemeAccentPopover` (`preferredWidth={320}`) truncates preset labels (`"Academic Pap..."`, `"Match Pers..."`) in its 2-column grid. | Increase `preferredWidth` to `352` (clamped on mobile by `AnchoredPopover`) or adjust swatch padding/font size so all preset labels read in full. |
| **B3D-10** | **LOW** | Copy & Live Region | Home page still claims `"with free in-browser neural TTS coming next"` despite Kokoro-82M being live; `/library/[courseId]` prints `"1 interactive beats"` (plural grammar); `cardNotice` banner lacks `role="status"` / `aria-live="polite"`. | Update Home copy to reflect live Kokoro-82M neural TTS, singularize `"1 interactive beat"`, and add `role="status" aria-live="polite"` to `cardNotice`. |
| **B3D-11** | **LOW** | Motion / Reduced Motion | `WhiteboardCanvas` auto-scroll hardcodes `behavior: "smooth"` even when Reduced Motion is enabled; `PersonaStudioModal` backdrop/dialog enter feels slightly sluggish (~450–1500ms settle on mobile); Home card stagger delays leave lower cards briefly dimmed. | Pass `effectiveReducedMotion ? "auto" : "smooth"` to `scrollIntoView`, tighten modal enter spring/duration, and compress Home stagger delays. |
| **B3D-12** | **OBSERVATION** | Baseline Lint | The 3 pre-existing React 19 ESLint errors (`PersonaStudioModal.tsx:204`, `SlideReferencePane.tsx:23`, `CodeBlock.tsx:144`) remain unchanged from Batch 3C. | Leave untouched unless explicitly scheduled for a dedicated React 19 lint cleanup batch. |

---

## 1. Executive Summary

OpenBoard is functionally solid, cohesive, and free of critical blockers. Across automated verification (**100/100 Vitest tests passing**, **0 TypeScript errors**, **unchanged 3 pre-existing ESLint errors**) and live inspection of all application routes, all 4 themes, custom accents, and all 5 protected subsystems, **0 CRITICAL defects** were found. Core workflows — including the 12-tile Soundboard audio mixer, global route-independent Pomodoro timer, Whiteboard drawing & Batch 3A compositing, Lesson Player playback/Graph2D/Graph3D/CodeBlock, FSRS Flashcards, and Persona Studio — continue to operate reliably with zero HTTP `>= 400` errors, zero broken images, and zero application runtime exceptions.

However, the audit identified **3 HIGH-severity defects**, **5 MEDIUM-severity defects**, **3 LOW-severity polish items**, and **1 baseline OBSERVATION** that should be reviewed before a final Batch 3D implementation stage:
- **Modal stacking & mobile overflow (`B3D-01`, `B3D-02`):** `PersonaStudioModal` is trapped under `AppShell`'s `z-40` sticky header because `<main>` establishes a `z-10` stacking context, and `ShortcutsModal` omits vertical scroll constraints (`max-h` / `overflow-y-auto`), causing clipping on mobile screens.
- **Academic Paper contrast gaps (`B3D-03`):** While Batch 3B/3C solved primary CTA foregrounds and semantic accent tokens, several remaining inline pastel colors (FSRS rating buttons, `#68d391` / `#f0b892` status/quiz badges, Home `resolvedAccent.primary` links/headings, and per-persona/course/block labels) still fail WCAG 2.2 AA on light paper.
- **UX & polish gaps (`B3D-04`–`B3D-11`):** Missing 0-match empty states on `/library` and `/personas`, invisible/non-keyboard desktop split divider on light theme, leftover `accent-rose-300` native controls, narrow-mobile wrapping on course actions & 3D graph headers, truncated Theme popover labels, outdated Kokoro-82M copy, and `scrollIntoView({ behavior: "smooth" })` ignoring Reduced Motion.

---

## 2. Application Areas Inspected

| Area | Inspection Method | Status |
|---|---|---|
| Visual Design & 4 Themes (`Cozy Espresso`, `Midnight City`, `Botanical Study`, `Academic Paper`) + `#1d4ed8` custom accent | Static CSS/TSX + Live Desktop Browser (`1440×900`) | Completed |
| Navigation, Popovers, Modals, Forms, Empty/Error States | Static TSX + Live Desktop (`1440×900`) & Tablet/Mobile (`768×1024`, `390×844`) | Completed |
| Animations, Transitions & Reduced Motion | Static TSX/CSS + Live Desktop (`1440×900`) & Mobile (`390×844`) | Completed |
| Responsive Layouts (`1440×900`, `1280×800`, `768×1024`, `390×844`) | Live Browser Sweep | Completed |
| Responsive Layout — Narrow Mobile (`360×800`) | Live Browser (`/` + `/library/[courseId]`) + Static Code Review (`PlaybackBar`, `ShortcutsModal`, `CodeBlock`) | Partially completed live (3 final `360×800` live checks interrupted by host restart; see Section 13 Confirmation) |
| Accessibility & Keyboard Interaction | Static ARIA/Focus Audit + Live Desktop Keyboard Testing | Completed (screen-reader AT remains manual) |
| Protected Features (Audio Mixer, Pomodoro, Whiteboard, Player/Lessons, Persona Studio) | Static Inspection + Live Desktop Browser + Existing Vitest Suites | Completed (physical speaker output & uploaded MP3 remain manual) |
| Technical Health (`npm test`, `tsc`, `eslint`) | Direct CLI Execution (Read-Only) | Completed (`npm run build` not re-run to avoid mutating `.next/`) |

---

## 3. Pages and Components Reviewed

- **Routes (10 total):**
  - `/` — `src/app/page.tsx`
  - `/create` — `src/app/create/page.tsx`
  - `/library` — `src/app/library/page.tsx`
  - `/library/[courseId]` — `src/app/library/[courseId]/page.tsx`
  - `/library/[courseId]/lesson/[lessonId]` (`vectors-and-dot-product`, `tangent-planes-3d`, `recursion-and-call-stack`)
  - `/flashcards` — `src/app/flashcards/page.tsx`
  - `/personas` — `src/app/personas/page.tsx`
  - `/settings` — `src/app/settings/page.tsx`
- **Layout, Styling & Accessibility:**
  - `src/components/layout/AppShell.tsx`, `src/components/layout/ThemeAccentPopover.tsx`, `src/app/globals.css`, `src/lib/a11y/focusTrap.ts`
- **Player, Whiteboard & Primitives:**
  - `src/components/player/LessonPlayer.tsx`, `src/components/player/PlaybackBar.tsx`, `src/components/player/WhiteboardCanvas.tsx`, `src/components/player/TutorPane.tsx`, `src/components/player/OptionsDrawer.tsx`, `src/components/player/TranscriptDrawer.tsx`, `src/components/player/ShortcutsModal.tsx`, `src/lib/engine/shortcuts.ts`
  - `src/components/player/primitives/CalloutBlock.tsx`, `src/components/player/primitives/DiagramBlock.tsx`, `src/components/player/primitives/Graph3DBlock.tsx`, `src/components/player/primitives/CodeBlock.tsx`
- **Protected Feature Components:**
  - `src/components/personas/PersonaStudioModal.tsx`, `src/components/audio/AmbientMusicPlayer.tsx`, `src/components/study/PomodoroTimer.tsx`, `src/components/player/TutorCallPanel.tsx`, `src/components/player/AnnotationOverlay.tsx`

---

## 4. Critical and High-Severity Findings

No **CRITICAL** findings were discovered. Three **HIGH** findings are confirmed:

### Finding B3D-01
1. **Unique finding ID:** `B3D-01`
2. **Severity:** `HIGH`
3. **Affected page/component:** `PersonaStudioModal` inside `AppShell` (and any future modal rendered inside `<main>`); modal scroll-locking via `useModalFocusTrap`
4. **Exact file and line references:**
   - `src/components/layout/AppShell.tsx:87-95` (`<header className="sticky top-0 z-40 ...">`)
   - `src/components/layout/AppShell.tsx:266` (`<main className="flex-1 relative z-10">{children}</main>`)
   - `src/components/personas/PersonaStudioModal.tsx:276-293` (`fixed inset-0 z-50 ...`)
   - `src/lib/a11y/focusTrap.ts:81-158` (no `document.body.style.overflow = "hidden"` lock)
5. **Current behavior:** Because `<main>` defines `relative z-10`, it creates a stacking context below `<header>` (`z-40`). `PersonaStudioModal` renders inside `<main>` without a portal, so its `fixed inset-0 z-50` overlay is trapped inside `z-10` and slides underneath the `65px` sticky navigation bar. On mobile (`390×844`), the modal top edge (`y ≈ 50.6px`) is covered by the sticky header. In addition, scrolling with a wheel/touch over the modal backdrop scrolls the underlying `/personas` page (`h1` moved from `y=105` to `y=-395`).
6. **Expected behavior:** Modal dialogs must render above the sticky header with an uninterrupted backdrop covering the entire viewport, and background page scrolling must be locked while an `aria-modal="true"` dialog is open.
7. **Reproduction steps:**
   1. Navigate to `/personas` (especially visible at `390×844` or after scrolling).
   2. Click `"Create Custom Persona"`.
   3. Observe the top of the modal dialog sitting behind the sticky `<header>` and scroll the mouse wheel over the dimmed backdrop to watch `/personas` scroll behind it.
8. **Evidence:** Verified both in source (`AppShell.tsx:87` `z-40` vs `AppShell.tsx:266` `z-10` wrapping `PersonaStudioModal.tsx:281` `z-50`) and in live browser passes (`y=50.64` beneath `65px` header at `390×844`; background `/personas` `h1` scrolled `500px` behind backdrop on desktop).
9. **Recommended correction:** Portal `PersonaStudioModal` (and other `aria-modal="true"` dialogs inside `<main>`) to `document.body` via React `createPortal`, and add reference-counted `document.body.style.overflow = "hidden"` locking inside `useModalFocusTrap` (restored cleanly on close/unmount).
10. **Status:** Confirmed (code + live browser).

---

### Finding B3D-02
1. **Unique finding ID:** `B3D-02`
2. **Severity:** `HIGH`
3. **Affected page/component:** `ShortcutsModal` (Lesson Player)
4. **Exact file and line references:**
   - `src/components/player/ShortcutsModal.tsx:27-44`
   - `src/lib/engine/shortcuts.ts:11-54` (22 shortcut rows across 4 groups)
5. **Current behavior:** Unlike `PersonaStudioModal` (`max-h-[88vh] overflow-y-auto`), `ShortcutsModal`'s inner card uses `w-full max-w-4xl rounded-3xl border p-6 shadow-2xl` with no `max-h` and no `overflow-y-auto`, centered inside `fixed inset-0 z-50 flex items-center justify-center p-4`. On single-column mobile screens (`360×800`, `390×844`), all 22 shortcut rows plus 4 group headers stack vertically to ~900 px, overflowing above and below the viewport so the header/Close button (`X`) and bottom shortcuts are clipped off-screen with no scroll container.
6. **Expected behavior:** `ShortcutsModal` must fit within the viewport height on every screen size with internal scrolling (`max-h-[88vh] overflow-y-auto`) so the Close button and all 22 shortcuts remain reachable.
7. **Reproduction steps:**
   1. Open any lesson on a `360×800` or `390×844` viewport.
   2. Click the Keyboard Shortcuts (`?`) button in `PlaybackBar`.
   3. Observe vertical overflow above/below the `800px` / `844px` viewport with no scrollbar.
8. **Evidence:** Direct source inspection of `ShortcutsModal.tsx:37` (`className="w-full max-w-4xl rounded-3xl border p-6 shadow-2xl"`) and `shortcuts.ts:11-54` (22 items in `grid-cols-1` below `640px`).
9. **Recommended correction:** Add `max-h-[88vh] overflow-y-auto` (and `p-4 sm:p-6`) to the modal container in `ShortcutsModal.tsx:37`.
10. **Status:** Confirmed (deterministic layout math from source inspection; live `360×800` capture was interrupted by host restart).

---

### Finding B3D-03
1. **Unique finding ID:** `B3D-03`
2. **Severity:** `HIGH`
3. **Affected page/component:** Academic Paper (`academic-paper`) light theme contrast across `/flashcards`, `/`, `/settings`, `/personas`, `/library`, `/library/[courseId]`, `TranscriptDrawer`, `TutorPane`, `CalloutBlock`, `DiagramBlock`
4. **Exact file and line references:**
   - `src/app/flashcards/page.tsx:603-625` — FSRS rating buttons use hardcoded pastel inline text colors (`#e899a8`, `#f0b892`, `#68d391`, `#7cc6fe`) on light cards (~1.7:1–2.2:1 contrast).
   - `src/app/page.tsx:50, 58, 218, 367` — Hero eyebrow, `"taught your way"`, `"Full library"` link, and Feature Pillar icons use `resolvedAccent.primary` instead of `resolvedAccent.ink` (low-contrast pastel on Academic Paper; low-contrast dark blue `#1d4ed8` on Cozy Espresso).
   - `src/app/settings/page.tsx:148`, `src/app/personas/page.tsx:523`, `src/app/library/[courseId]/page.tsx:178` — Inline `color: "#68d391"` bypasses the `.text-emerald-400` Academic Paper CSS override (~1.9:1 contrast).
   - `src/components/player/TranscriptDrawer.tsx:114` — Inline `Quiz` badge uses `color: "#f0b892"` (~1.7:1 on light paper).
   - `src/components/player/primitives/CalloutBlock.tsx:56`, `src/components/player/primitives/DiagramBlock.tsx:16-35`, `src/components/player/TutorPane.tsx:248-405`, `src/app/library/page.tsx:173`, `src/app/personas/page.tsx:413` — Per-persona / per-course / block pastel accent strings rendered directly as text color on light surfaces.
5. **Current behavior:** In Academic Paper (and with dark custom accents such as `#1d4ed8` on dark themes for Home `resolvedAccent.primary` text), these text labels and icons drop well below WCAG 2.2 AA (`4.5:1` for normal text, `3:1` for large text/UI icons), making ratings, badges, and status confirmations washed out and hard to read.
6. **Expected behavior:** Every text label, link, badge, and status message meets WCAG 2.2 AA (`>= 4.5:1`) across all 4 themes and all accent choices.
7. **Reproduction steps:**
   1. Open Theme popover and select **Academic Paper**.
   2. Visit `/flashcards` (flip a card to see Again/Hard/Good/Easy), `/`, `/personas` (observe `"Active"` button and dynamic badges), `/settings` (trigger save notice), and a lesson's `TranscriptDrawer` & `CalloutBlock`.
8. **Evidence:** Verified in source lines above and observed live across Academic Paper and `#1d4ed8` custom accent in Desktop Pass 1 (`http://localhost:3000`, host-verified).
9. **Recommended correction:** Use `resolvedAccent.ink` / `var(--accent-ink)` for global accent text/icons, define theme-aware semantic status CSS variables (e.g., `--status-success-fg`, `--status-warning-fg`, `--status-danger-fg`, `--status-info-fg`) in `globals.css` for Academic Paper vs dark themes, and pass dynamic per-persona/per-course/block colors through `getAccessibleAccentInk(color, preferences.appTheme)`.
10. **Status:** Confirmed (code + live browser).

---

## 5. Medium-Severity Findings

### Finding B3D-04
1. **Unique finding ID:** `B3D-04`
2. **Severity:** `MEDIUM`
3. **Affected page/component:** Global theme hydration (`layout.tsx` / `appContext.tsx`)
4. **Exact file and line references:** `src/app/layout.tsx`, `src/lib/store/appContext.tsx`
5. **Current behavior:** Because `appTheme` is loaded asynchronously from IndexedDB on client mount, performing a hard reload or direct URL load when `academic-paper` is selected briefly flashes `cozy-dark` before switching to `academic-paper`, momentarily mixing dark body background with light-styled components during transition.
6. **Expected behavior:** Reloading or directly opening a route while `academic-paper` (or another non-default theme) is saved should render in the saved theme without a dark-to-light flash.
7. **Reproduction steps:** Select **Academic Paper**, then perform a hard reload on `/personas` or `/library`.
8. **Evidence:** Observed during Desktop Pass 1 when hard-navigating to `/personas` while Academic Paper was persisted.
9. **Recommended correction:** Mirror `appTheme` (and accent tokens) to a small synchronous `localStorage` key read by an inline pre-paint `<script>` in `layout.tsx` (making sure `resetAllLocalData()` clears it too). *Requires user decision on whether adding a small pre-paint script is preferred over pure IndexedDB hydration.*
10. **Status:** Confirmed (live browser).

---

### Finding B3D-05
1. **Unique finding ID:** `B3D-05`
2. **Severity:** `MEDIUM`
3. **Affected page/component:** `/library` search filter & `/personas` Role × Dynamic filters
4. **Exact file and line references:**
   - `src/app/library/page.tsx:156-160`
   - `src/app/personas/page.tsx:380-384`
5. **Current behavior:** When `filtered.length === 0` (e.g., searching `"zzzzz-no-match"` on `/library`, or selecting `Caregiver` + `Yandere` on `/personas`), the grid renders completely empty whitespace with no message and no button to reset filters.
6. **Expected behavior:** Display a clean, helpful empty-state panel explaining that no courses/personas match the current filter, paired with a `"Clear search"` or `"Reset filters"` action button.
7. **Reproduction steps:**
   1. On `/library`, type `"zzzzz-no-match"` in the search input.
   2. On `/personas`, select Role `Caregiver` and Dynamic `Yandere`.
8. **Evidence:** Verified in `src/app/library/page.tsx:156` and `src/app/personas/page.tsx:380` and confirmed live in Desktop Pass 1.
9. **Recommended correction:** Conditionally render a themed empty-state card when `filtered.length === 0` with a one-click reset button.
10. **Status:** Confirmed (code + live browser).

---

### Finding B3D-06
1. **Unique finding ID:** `B3D-06`
2. **Severity:** `MEDIUM`
3. **Affected page/component:** Desktop resizable split-pane divider in `LessonPlayer`
4. **Exact file and line references:** `src/components/player/LessonPlayer.tsx:906-917`
5. **Current behavior:** The drag handle uses `hover:bg-white/10` and inner grip `bg-white/30` (virtually invisible against the light Academic Paper theme) and is a plain `<div>` with no `role="separator"`, `aria-orientation="vertical"`, `aria-label`, `tabIndex={0}`, or keyboard resizing.
6. **Expected behavior:** The split divider should be clearly visible on all 4 themes (including Academic Paper) and operable via keyboard (`ArrowLeft` / `ArrowRight` / `Home` / `End`) with proper separator ARIA attributes.
7. **Reproduction steps:** Open any lesson at `1440×900` in **Academic Paper** and inspect the vertical split between Whiteboard and Tutor Pane; attempt to focus it via `Tab`.
8. **Evidence:** Direct code inspection of `LessonPlayer.tsx:907-917` and visual verification in Academic Paper during Desktop Pass 1.
9. **Recommended correction:** Style the grip with `var(--fg-subtle)` / `var(--border-strong)`, add `role="separator"`, `aria-orientation="vertical"`, `aria-label="Resize whiteboard and tutor pane"`, `aria-valuenow`, `tabIndex={0}`, and Arrow-key resize handling.
10. **Status:** Confirmed (code + live browser).

---

### Finding B3D-07
1. **Unique finding ID:** `B3D-07`
2. **Severity:** `MEDIUM`
3. **Affected page/component:** `OptionsDrawer`, `ThemeAccentPopover`, `/library` subject pills, `ShortcutsModal`
4. **Exact file and line references:**
   - `src/components/player/OptionsDrawer.tsx:234, 342` (`className="w-full accent-rose-300"`)
   - `src/components/layout/ThemeAccentPopover.tsx:180` (`className="accent-rose-300 cursor-pointer"`)
   - `src/app/library/page.tsx:138-148` (active subject pill uses `activePersona.accentColor` instead of `resolvedAccent.primary`)
   - `src/components/player/ShortcutsModal.tsx:46, 66` (uses `var(--accent)` instead of `var(--accent-ink)`)
5. **Current behavior:** Even when the user selects a non-rose accent (e.g., Ocean Blue or custom `#1d4ed8`), range sliders in `OptionsDrawer` and the Reduced Motion checkbox in `ThemeAccentPopover` remain pink (`accent-rose-300`), `/library` active filter pills stay persona-colored (inconsistent with `/flashcards`, `/personas`, and `/settings`), and `ShortcutsModal` group headings use raw `var(--accent)` instead of contrast-safe `var(--accent-ink)`.
6. **Expected behavior:** Native range/checkbox controls, filter pills, and accent headings should consistently reflect the active resolved accent tokens.
7. **Reproduction steps:** Choose a blue custom accent (`#1d4ed8`), then open Theme popover (observe pink checkbox), `/library` (observe pink `"All"` filter pill), and a lesson's `OptionsDrawer` (observe pink sliders) + `ShortcutsModal`.
8. **Evidence:** Direct code references above and Desktop Pass 1 `#1d4ed8` sweep.
9. **Recommended correction:** Apply `style={{ accentColor: "var(--accent)" }}` to the range/checkbox inputs, switch `/library` active subject pills to `resolvedAccent.primary` + `resolvedAccent.onPrimary`, and update `ShortcutsModal` headings/icon to `var(--accent-ink)`.
10. **Status:** Confirmed (code + live browser).

---

### Finding B3D-08
1. **Unique finding ID:** `B3D-08`
2. **Severity:** `MEDIUM`
3. **Affected page/component:** `/library/[courseId]` top action bar, `Graph3DBlock` header, `CodeBlock` header (mobile `360×800` and `390×844`)
4. **Exact file and line references:**
   - `src/app/library/[courseId]/page.tsx:53-98` (`flex items-center justify-between gap-3`, no `flex-wrap`)
   - `src/components/player/primitives/Graph3DBlock.tsx:490-535` (title wraps to 3 lines beside `Orbiting` / `Reset`)
   - `src/components/player/primitives/CodeBlock.tsx:211-230` (header row lacks `flex-wrap` and title lacks `min-w-0 truncate`)
5. **Current behavior:**
   - At `360×800` on `/library/linear-algebra-vectors`, the 3 top action buttons cannot wrap, squeezing `"Export Course JSON"` into 3 lines (`h=62px`) beside `"All Courses"` and `"Build Flashcards"` (`h=46px`).
   - At `390×844` on `/library/multivariable-calculus-tangent-planes/lesson/tangent-planes-3d`, `Graph3DBlock`'s title `"Interactive 3D Paraboloid (Drag to Rotate)"` wraps into 3 cramped lines (`137.56×60px`), and `"Auto-orbit"` wraps to 2 lines when toggled.
   - In `CodeBlock.tsx:212`, the header bar uses `flex items-center justify-between gap-2` without `flex-wrap` or `min-w-0 truncate`, risking cramped title/button collision at `360px` on long filenames/titles.
6. **Expected behavior:** Action bars and primitive headers wrap cleanly onto balanced rows on mobile without uneven 3-line button distortion or squeezed titles.
7. **Reproduction steps:** Resize to `360×800` on `/library/linear-algebra-vectors` and `390×844` on `tangent-planes-3d`.
8. **Evidence:** Measured in Responsive Pass 2 (`360×800` `"Export Course JSON"` `h=62px` vs `46px`; `390×844` `Graph3DBlock` title `137.56×60px`) and confirmed in `src/app/library/[courseId]/page.tsx:53` and `src/components/player/primitives/CodeBlock.tsx:212`.
9. **Recommended correction:** Add `flex-wrap` to the `/library/[courseId]` action bar and `Graph3DBlock` header (with `whitespace-nowrap` on compact buttons), and add `flex-wrap` + `min-w-0` / `shrink-0` to `CodeBlock`'s header.
10. **Status:** Confirmed (`/library/[courseId]` and `Graph3DBlock` live + code; `CodeBlock` narrow-width squeeze suspected from code pending live `360×800` check).

---

## 6. Low-Severity Findings

### Finding B3D-09
1. **Unique finding ID:** `B3D-09`
2. **Severity:** `LOW`
3. **Affected page/component:** `ThemeAccentPopover`
4. **Exact file and line references:** `src/components/layout/ThemeAccentPopover.tsx:43-162` (`preferredWidth={320}`, `truncate`)
5. **Current behavior:** In the 2-column theme and accent grids, `"Academic Paper"` truncates to `"Academic Pap..."` and `"Match Persona"` truncates to `"Match Pers..."` (even on `1440×900` desktop).
6. **Expected behavior:** All 4 theme names and all 6 accent preset names should be fully readable without ellipsis truncation on desktop/tablet.
7. **Reproduction steps:** Click **Theme** in the top navigation bar at `1440×900`.
8. **Evidence:** Clearly visible in host-verified desktop screenshot (`final_step_155.png`).
9. **Recommended correction:** Increase `preferredWidth` from `320` to `352` (which `AnchoredPopover` still clamps to viewport width on `360px` mobile) and tighten inner swatch horizontal padding slightly (`px-2`).
10. **Status:** Confirmed (code + host-verified screenshot).

---

### Finding B3D-10
1. **Unique finding ID:** `B3D-10`
2. **Severity:** `LOW`
3. **Affected page/component:** Home page (`/`) feature copy and `/library/[courseId]` metadata & feedback banner
4. **Exact file and line references:**
   - `src/app/page.tsx:346` (`"with free in-browser neural TTS coming next."`)
   - `src/app/library/[courseId]/page.tsx:205` (`"{lesson.beats.length} interactive beats"`)
   - `src/app/library/[courseId]/page.tsx:106` (`cardNotice` banner lacks `role="status"` / `aria-live="polite"`)
5. **Current behavior:** The Home page copy advertises in-browser neural TTS as `"coming next"` even though Kokoro-82M WebGPU/WASM neural TTS is already shipped and working; single-beat lessons display `"1 interactive beats"`; and the flashcard-generation feedback banner on `/library/[courseId]` is not announced to screen readers.
6. **Expected behavior:** Accurate feature copy, grammatically correct singular/plural beat count (`"1 interactive beat"` vs `"N interactive beats"`), and polite live-region announcements on status notices.
7. **Reproduction steps:** Scroll to Feature Pillars on `/`; inspect a 1-beat lesson card or click `"Build Flashcards"` on `/library/[courseId]`.
8. **Evidence:** Direct code verification at the lines listed above.
9. **Recommended correction:** Update copy in `src/app/page.tsx:346`, pluralize `beat`/`beats` in `src/app/library/[courseId]/page.tsx:205`, and add `role="status" aria-live="polite"` at `src/app/library/[courseId]/page.tsx:106`.
10. **Status:** Confirmed (code).

---

### Finding B3D-11
1. **Unique finding ID:** `B3D-11`
2. **Severity:** `LOW`
3. **Affected page/component:** `WhiteboardCanvas` auto-scroll, `PersonaStudioModal` transition, Home card stagger
4. **Exact file and line references:**
   - `src/components/player/WhiteboardCanvas.tsx:95-97` (`scrollIntoView({ behavior: "smooth", block: "nearest" })`)
   - `src/components/personas/PersonaStudioModal.tsx:276-291`
   - `src/app/page.tsx` (staggered card entrance `delay: 0.08 + idx * 0.08`)
5. **Current behavior:**
   - `WhiteboardCanvas` always smooth-scrolls to new blocks even when Reduced Motion is active.
   - On `390×844` mobile, `PersonaStudioModal` took >450 ms before visually reaching full opacity (settled cleanly by ~1500 ms), creating a brief perceived lag on tap.
   - On initial Home load, staggered entrance delays leave lower cards briefly dimmed while scrolling immediately.
6. **Expected behavior:** Auto-scroll uses instant `"auto"` behavior under Reduced Motion; modal open feels crisp (~180–220 ms); Home cards appear promptly without sluggish stagger lag.
7. **Reproduction steps:** Enable Reduced Motion and step through beats in a lesson; open `PersonaStudioModal` at `390×844`.
8. **Evidence:** Direct code inspection in `WhiteboardCanvas.tsx:96` and live timing observation in Responsive Pass 2 (`390×844`).
9. **Recommended correction:** Read `effectiveReducedMotion` in `WhiteboardCanvas` for `behavior: effectiveReducedMotion ? "auto" : "smooth"`, tighten `PersonaStudioModal` backdrop/panel transition duration (`0.18s`), and cap Home stagger delay to `0.04s` per item.
10. **Status:** Confirmed (`WhiteboardCanvas` code; `PersonaStudioModal` timing observed live).

---

### Observation B3D-12 (Baseline Reference — Not a Regression)
1. **Unique finding ID:** `B3D-12`
2. **Severity:** `OBSERVATION`
3. **Affected page/component:** `PersonaStudioModal.tsx:204`, `SlideReferencePane.tsx:23`, `CodeBlock.tsx:144`
4. **Exact file and line references:**
   - `src/components/personas/PersonaStudioModal.tsx:204` (`react-hooks/purity`: `Date.now()` during render)
   - `src/components/player/SlideReferencePane.tsx:23` (`react-hooks/set-state-in-effect`)
   - `src/components/player/primitives/CodeBlock.tsx:144` (`react-hooks/set-state-in-effect`)
5. **Current behavior:** Exact same 3 ESLint errors carried forward unchanged from Batch 3C.
6. **Expected behavior:** Eventually resolve in a dedicated React 19 hooks cleanup pass if desired.
7. **Reproduction steps:** Run `npm run lint` in `openboard/`.
8. **Evidence:** `npm run lint` output (`3 errors, 0 warnings`).
9. **Recommended correction:** Keep out of UI polish unless explicitly approved for a React 19 lint cleanup pass.
10. **Status:** Confirmed (automated CLI).

---

## 7. Design and Visual Consistency Findings

- **Cohesion & visual identity:** Across **Cozy Espresso**, **Midnight City**, **Botanical Study**, and **Academic Paper**, the typography, card radii (`rounded-2xl` / `rounded-3xl`), spacing rhythm, and surface hierarchy feel genuinely cohesive and purposeful — not empty or over-crowded.
- **Primary CTAs & dark embedded surfaces:** Batch 3B/3C semantic accent foreground tokens (`--accent-fg`, `--accent-ink`, `--accent-on-dark`) keep primary CTAs, active nav pills, `CodeBlock` dark surface accents, and `PersonaStudioModal` buttons legible across all 4 themes and tested accents (including `#1d4ed8`).
- **Remaining consistency gaps:**
  - `B3D-03`: Unmigrated pastel inline colors on Academic Paper (FSRS buttons, `#68d391`/`#f0b892` badges, Home `resolvedAccent.primary` links/icons, persona/course/block labels).
  - `B3D-06`: Desktop split divider invisible on Academic Paper (`bg-white/30`).
  - `B3D-07`: Leftover `accent-rose-300` sliders/checkboxes and `/library` persona-colored subject filter pills.
  - `B3D-09`: Truncated labels in `ThemeAccentPopover`.

---

## 8. Animation and Motion Findings

- **What works well:**
  - Cursor-following desktop nav pill (`layoutId="ob-nav-pill"` spring) glides smoothly with no layout shift.
  - Batch 2B `MotionConfig` + `data-reduced-motion="true"` reliably halts decorative animations (`AmbientBackdrop`, `PersonaAvatar`, `.animate-ob-*` keyframes) and disables `Graph3DBlock` auto-orbit without breaking interactive controls.
  - Popover/drawer entrance animations are consistent and non-distracting.
- **Defects / refinements:**
  - `B3D-11`: `WhiteboardCanvas.tsx:96` hardcodes `scrollIntoView({ behavior: "smooth" })` without respecting `effectiveReducedMotion`.
  - `B3D-11`: `PersonaStudioModal` enter animation felt slow to reach full opacity on mobile (`390×844`), and Home card stagger delays briefly dim lower cards on fast scroll.

---

## 9. Responsive Design Findings

| Viewport | Pages / Components Inspected Live | Horizontal Overflow | Findings |
|---|---|---|---|
| **Desktop `1440×900`** | All 10 routes, all 4 themes, all popovers/modals, all 3 flagship lessons | **0 px** | `B3D-01` (backdrop scroll behind modal), `B3D-03` (Academic Paper pastels), `B3D-06` (light split divider), `B3D-09` (Theme label truncation). |
| **Laptop `1280×800`** | `/`, `vectors-and-dot-product` Lesson Player | **0 px** | Clean split pane and `PlaybackBar`; no regressions. |
| **Tablet `768×1024`** | `/`, mobile nav drawer, Sounds/Timer/Theme popovers, `/library/linear-algebra-vectors`, `tangent-planes-3d` | **0 px** | All 3 header popovers clamp cleanly inside `768px`; stacked whiteboard fills available width cleanly. |
| **Mobile `390×844`** | `/library/linear-algebra-vectors`, `/personas` + `PersonaStudioModal`, `tangent-planes-3d` | **0 px** | `B3D-01` (`PersonaStudioModal` trapped behind `65px` sticky header), `B3D-08` (`Graph3DBlock` 3-line title wrap), `B3D-11` (modal settle lag). |
| **Narrow Mobile `360×800`** | Live: `/`, Sounds popover, `/library/linear-algebra-vectors`. Static-only (live interrupted by host restart): Timer/Theme popover rects, `PlaybackBar`, `ShortcutsModal`, `OptionsDrawer`, `CodeBlock`. | **0 px** on live-tested routes | Live: `B3D-08` (`Export Course JSON` wraps to 3 lines, `h=62px`). Static: `B3D-02` (`ShortcutsModal` lacks `max-h`/`overflow-y-auto`, guaranteed vertical clip); `PlaybackBar` Row 1 (`248px`) and Row 2 (`294px`) fit cleanly inside `336px` inner width; `CodeBlock` header lacks `flex-wrap`/`truncate` (`B3D-08`). |

---

## 10. Accessibility Findings

- **Confirmed WCAG 2.2 AA / Keyboard Defects:**
  - `B3D-01` (**HIGH**): `PersonaStudioModal` sits under sticky header (`z-10` vs `z-40`) and does not lock background page scrolling.
  - `B3D-02` (**HIGH**): `ShortcutsModal` clips vertically off-screen on mobile with no scroll container.
  - `B3D-03` (**HIGH**): Academic Paper contrast failures (`~1.7:1–2.2:1`) on FSRS rating buttons, `#68d391`/`#f0b892` inline notices/badges, Home `resolvedAccent.primary` copy/links, and pastel persona/course/block labels.
  - `B3D-06` (**MEDIUM**): `LessonPlayer` desktop split divider lacks `role="separator"`, `aria-orientation`, `aria-label`, and keyboard support.
  - `B3D-10` (**LOW**): `/library/[courseId]` `cardNotice` banner lacks `role="status"` / `aria-live="polite"`.
  - `B3D-11` (**LOW**): `WhiteboardCanvas` smooth scroll ignores Reduced Motion.
- **Confirmed Working (No Regressions from Batch 2C):**
  - Global `:focus-visible` outlines visible across themes.
  - Escape layering closes nested `AnchoredPopover` before parent modal/drawer and restores focus to trigger.
  - Flashcard keyboard shortcuts (`Space`/`Enter`, `1`–`4`, `Left`/`Right`, `Escape`) work and ignore text inputs.
  - Form labels, `aria-invalid`, and `aria-describedby` validation associations remain intact.
- **Requires Manual Assistive-Technology Verification (Cannot Be Proven via Automation):**
  - Full NVDA / JAWS / VoiceOver announcement flow across live regions, KaTeX math formulas, and modal transitions.
  - OS-level `prefers-reduced-motion: reduce` setting in a real desktop/mobile browser.

---

## 11. Audio Mixer Regression Results

- **Status:** **PASS — No regressions.**
- **Verified (Live Desktop `1440×900` + Tablet `768×1024` + Narrow Mobile `360×800` + Vitest):**
  - 12-tile Soundboard layout preserved; individual channel toggles/sliders and master volume control operate independently with live percentage readouts.
  - Presets, Shuffle, Silence All, Pause/Resume, and floating mini bar operate consistently without covering `Ask Tutor` or playback controls.
  - Persistence and non-autoplay on reload remain covered by automated Batch 2A/2A.1 regression tests.
- **Manual checks retained:** Actual audible speaker output and playback of a real uploaded local MP3 file.

---

## 12. Pomodoro Timer Regression Results

- **Status:** **PASS — No regressions.**
- **Verified (Live Desktop `1440×900` + Tablet `768×1024` + Vitest):**
  - Start, Pause, Resume, Reset, preset switching, and live countdown operate smoothly.
  - Timer continues accurately across route navigation without resetting or duplicating notifications (global controller + wall-clock elapsed timing intact).
  - Theme and accent styling remain consistent.
- **Uncompleted live check:** Exact bounding-box measurement of the Timer popover at `360×800` (clamped by `AnchoredPopover`, verified at `768×1024` and via code, but not re-measured live at `360×800` after host restart).

---

## 13. Whiteboard Regression Results

- **Status:** **PASS — No regressions (1 minor motion polish item `B3D-11`).**
- **Verified (Live Desktop `1440×900` + Mobile `390×844` + Vitest):**
  - Freehand drawing (`D`), pen color/width selection, Undo/Clear (`C`), and Draw & Ask integration operate cleanly.
  - Batch 3A `boardSnapshot.ts` compositing (background, DOM cards, math, 2D canvas, 3D canvas, and annotation strokes) remains intact and covered by Vitest.
  - Live Tutor Call panel (`V`) opens, switches modes, and closes cleanly via Escape.
  - Mobile/tablet stacked whiteboard fills full content width cleanly.

---

## 14. Player and Lesson Regression Results

- **Status:** **PASS with defects logged (`B3D-02`, `B3D-03`, `B3D-06`, `B3D-07`, `B3D-08`).**
- **Verified across all 3 flagship lessons (`vectors-and-dot-product`, `tangent-planes-3d`, `recursion-and-call-stack`):**
  - Playback transport, beat timeline segments, replay (`R`), step-by-step mode (`S`), checkpoints, captions with word highlighting, `Graph2DBlock`, `Graph3DBlock` drag-rotate & reduced-motion orbit pause, and `CodeBlock` Edit/Run all function cleanly.
  - Changing theme/accent/visual options does not restart or desync narration (Batch 1 safeguard intact).
  - Known defects in player overlays/chrome are isolated to `ShortcutsModal` mobile overflow (`B3D-02`), `TranscriptDrawer`/`CalloutBlock`/`DiagramBlock`/`TutorPane` light-theme pastel text (`B3D-03`), desktop split divider (`B3D-06`), `OptionsDrawer` `accent-rose-300` sliders (`B3D-07`), and `Graph3DBlock`/`CodeBlock` narrow header wrapping (`B3D-08`).

---

## 15. Persona Studio Regression Results

- **Status:** **PARTIAL PASS — Functional core intact, modal stacking/scroll defect logged (`B3D-01`).**
- **Verified (Live Desktop `1440×900` + Mobile `390×844`):**
  - Opening `"Create Custom Persona"`, live avatar/card preview updates, Role × Dynamic selection, accent swatch picking, Auto-fill starter lines, empty-name validation error (`"Please enter a persona name."`), Escape dismissal, and theme compatibility (Batch 3C) all work properly.
  - Defect `B3D-01` (**HIGH**): Modal renders beneath the sticky `z-40` header because `<main>` is `z-10`, and page scrolls behind the backdrop.

---

## 16. Automated Test Results

- **Command:** `npm test` (read-only)
- **Result:** **PASS (`exit 0`) — 12/12 test files, 100/100 tests passed.**
- **Baseline comparison (Batch 3C):** Exact match (`100/100` passing; 0 regressions).

---

## 17. TypeScript Results

- **Command:** `npx tsc --noEmit` (read-only)
- **Result:** **PASS (`exit 0`) — 0 errors.**
- **Baseline comparison (Batch 3C):** Exact match (`0` errors).

---

## 18. ESLint Results and Baseline Comparison

- **Command:** `npm run lint` (read-only)
- **Result:** **3 errors, 0 warnings** — **0 new issues introduced.**
- **Exact baseline comparison against Batch 3C:**
  1. `src/components/personas/PersonaStudioModal.tsx:204` — `react-hooks/purity` (`Date.now()` during render) — *pre-existing*.
  2. `src/components/player/SlideReferencePane.tsx:23` — `react-hooks/set-state-in-effect` (`setPage(activePage)`) — *pre-existing*.
  3. `src/components/player/primitives/CodeBlock.tsx:144` — `react-hooks/set-state-in-effect` (`setSource(block.code)`) — *pre-existing*.

---

## 19. Production Build Results

- **Status:** Not re-run during this read-only Stage 1 audit to avoid mutating `.next/` artifacts or disrupting the live production server on port 3000.
- **Verified baseline:** Zero source, config, or dependency files have changed since Batch 3C's verified production build (`10/10` routes generated, `exit 0`), and the live production server (`next start`) is serving that exact build cleanly on `http://localhost:3000`.

---

## 20. Browser Console and Network Results

- **HTTP Network Failures (`>= 400`):** 0 across all tested routes, assets, and API/static fetches.
- **Broken Images / Assets:** 0.
- **React Warnings / Hydration Errors:** 0.
- **Application JavaScript Exceptions:** 0.
- **Third-Party Console Warnings Observed:** 2 upstream ONNX Runtime WebGPU informational warnings from `cdn.jsdelivr.net` when Kokoro-82M initialized during voice preview on `/settings` (expected upstream behavior, non-fatal, no impact on playback).

---

## 21. Recommended Fixes, Prioritized

### Tier 1 — Essential Fixes (HIGH)
1. **`B3D-01`:** Portal `PersonaStudioModal` (and any `<main>`-hosted modals) to `document.body` so they stack above `AppShell`'s `z-40` header, and add reference-counted `document.body` scroll locking in `focusTrap.ts`.
2. **`B3D-02`:** Add `max-h-[88vh] overflow-y-auto` (and `p-4 sm:p-6`) to `ShortcutsModal.tsx` so all 22 shortcuts and the Close button remain accessible on mobile viewports.
3. **`B3D-03`:** Fix all remaining Academic Paper / light-theme contrast failures (`flashcards/page.tsx`, `page.tsx`, `settings/page.tsx`, `personas/page.tsx`, `library/[courseId]/page.tsx`, `TranscriptDrawer.tsx`, `CalloutBlock.tsx`, `DiagramBlock.tsx`, `TutorPane.tsx`, `library/page.tsx`) using `resolvedAccent.ink`, semantic status color tokens, and `getAccessibleAccentInk`.

### Tier 2 — Functional & Consistency Fixes (MEDIUM)
4. **`B3D-05`:** Add 0-match empty states with `"Clear search"` / `"Reset filters"` recovery buttons on `/library` and `/personas`.
5. **`B3D-06`:** Make the desktop `LessonPlayer` split divider theme-visible and keyboard/ARIA accessible (`role="separator"`).
6. **`B3D-07`:** Replace leftover `accent-rose-300` controls in `OptionsDrawer` and `ThemeAccentPopover`, align `/library` subject pills with `resolvedAccent`, and switch `ShortcutsModal` headings to `var(--accent-ink)`.
7. **`B3D-08`:** Add clean mobile wrapping to `/library/[courseId]` action bar, `Graph3DBlock` header, and `CodeBlock` header.
8. **`B3D-04`:** Eliminate Academic Paper hard-reload theme flash (pending user decision).

### Tier 3 — Final Polish (LOW)
9. **`B3D-09`:** Widen `ThemeAccentPopover` `preferredWidth` to `352` so `"Academic Paper"` and `"Match Persona"` don't truncate.
10. **`B3D-10`:** Update outdated Kokoro-82M copy on `/`, singularize `"1 interactive beat"`, and add `role="status" aria-live="polite"` to `cardNotice`.
11. **`B3D-11`:** Honor `effectiveReducedMotion` in `WhiteboardCanvas` auto-scroll (`behavior: "auto"`), and tighten `PersonaStudioModal` / Home card entrance timings.

---

## 22. Optional Design Enhancements

*(Explicitly separate from defects — none of these are required for correctness, and none alter OpenBoard's established design language.)*

1. **Discoverable split-pane reset:** Double-clicking the `LessonPlayer` desktop divider could reset the board/tutor split back to its default width ratio.
2. **Active filter count badge:** On `/personas` and `/library`, show a subtle `"Showing X of Y"` counter next to the filter pills so users immediately see how filters narrow results.
3. **Subtle hover lift consistency:** Align hover elevation/border feedback across course cards (`/library`), persona cards (`/personas`), and featured cards (`/`) using a shared transition duration (`150ms–200ms`).
4. **Compact mobile Course Detail header:** On `< 480px`, pair `"Build Flashcards"` and `"Export JSON"` into equal-width side-by-side buttons below `"All Courses"` for cleaner thumb ergonomics.

---

## 23. Files That Would Need Modification in a Future Implementation Stage

*(No files in `openboard/` were modified in Stage 1. This list is strictly for planning Stage 2 approval.)*

- **Tier 1 (HIGH):** `PersonaStudioModal.tsx`, `focusTrap.ts`, `ShortcutsModal.tsx`, `globals.css`, `flashcards/page.tsx`, `page.tsx`, `settings/page.tsx`, `personas/page.tsx`, `library/page.tsx`, `library/[courseId]/page.tsx`, `TranscriptDrawer.tsx`, `TutorPane.tsx`, `CalloutBlock.tsx`, `DiagramBlock.tsx`
- **Tier 2 & 3 (MEDIUM / LOW):** `LessonPlayer.tsx`, `OptionsDrawer.tsx`, `ThemeAccentPopover.tsx`, `Graph3DBlock.tsx`, `CodeBlock.tsx`, `WhiteboardCanvas.tsx`
- **Conditional on `B3D-04`:** `layout.tsx`, `appContext.tsx`

---

## 24. Risks and Dependencies

- **Portal + Focus Trap interaction (`B3D-01`):** Portaling `PersonaStudioModal` to `document.body` must remain inside React's component tree so `AppState` context and `MotionConfig` continue to flow, and `document.body` scroll-lock must use a lock counter so closing a nested overlay does not prematurely unlock scroll while another modal is open.
- **SSR / Hydration safety (`B3D-04`):** Any pre-paint theme script in `layout.tsx` must only set `data-theme` / CSS variables on `<html>` (with `suppressHydrationWarning`) so it never triggers React hydration mismatches, and `resetAllLocalData()` must clear the mirrored `localStorage` key.
- **Pre-existing ESLint lines (`B3D-12`):** `PersonaStudioModal.tsx` (`B3D-01`) and `CodeBlock.tsx` (`B3D-08`) both contain one pre-existing React 19 lint error (`:204` and `:144`). Editing either file in Stage 2 must avoid shifting or compounding those errors (unless explicitly authorized to fix them).
- **Protected features:** None of the proposed fixes require touching the Audio Mixer engine, Pomodoro controller, Whiteboard compositing pipeline (`boardSnapshot.ts`), TTS playback/cancellation guards, or IndexedDB schemas.

---

## 25. Overall Batch 3D Readiness Assessment

OpenBoard is **very close to final release polish** — all core systems, Batch 1–3C safeguards, and 100/100 automated tests are healthy with **zero critical defects**. Resolving the **3 HIGH** defects (`B3D-01` modal stacking/scroll lock, `B3D-02` `ShortcutsModal` mobile overflow, `B3D-03` remaining Academic Paper contrast tokens) plus the targeted **MEDIUM/LOW** polish items (`B3D-05`–`B3D-11`) in a scoped **Batch 3D Stage 2** implementation pass will bring visual consistency, light-theme readability, modal ergonomics, and mobile responsiveness up to a cohesive final standard.

---

## Section 13 — Final Confirmation

- **Audit strictly read-only on `openboard/`:** Yes.
- **Any project files in `openboard/` modified, created, deleted, renamed, or moved:** No.
- **Any dependencies installed, removed, or updated:** No.
- **Any database schemas, migrations, or persistent user data modified:** No.
- **Any commits, pushes, or deployments occurred on `openboard/`:** No.
- **Batch 4 started:** No.
- **Production server still running:** Yes (`http://localhost:3000`).
- **Uncompleted live checks:** 3 live narrow-mobile (`360×800`) checks (Timer/Theme popover rects on `/`, LessonPlayer `PlaybackBar`/`ShortcutsModal`/`OptionsDrawer` on `vectors-and-dot-product`, and `CodeBlock` on `recursion-and-call-stack`) were interrupted by a host server restart and subsequent browser pane unavailability; static analysis of `PlaybackBar.tsx`, `ShortcutsModal.tsx`, and `CodeBlock.tsx` was completed. `npm run build` was intentionally not re-run over `.next/` (Batch 3C `10/10` baseline unchanged). Manual environment checks (physical speaker output, real uploaded MP3, native OS reduced-motion toggle, screen reader AT) remain manual.
