# OpenBoard — Batch 3D Stage 2.5: Pomodoro Chime Defect Investigation & Fix Decision Packet

**Date:** 2026-12-28  
**Status:** **DECISION PACKET ONLY — NOT IMPLEMENTED (Awaiting Explicit User Approval)**  
**Trigger:** Stage 2.4 Manual QA **MQA-4 FAIL** (`reports/batch-3d-stage-2-4-manual-qa-results.md`, commit `3925a1828242f2d276e81a5ec759368458f4fbae`) — Pomodoro completion toast appeared on schedule, but the completion chime produced no audio.

---

## 1. Confirmed Automated Baseline (Unchanged)

- **Application Repository:** `D:\New folder\Miscellaneous\Projects\openboard` (`main`, `HEAD 313af6f`) — zero application files modified in Stage 2.5.
- **Vitest:** `15/15` files, `126/126` tests passing.
- **TypeScript (`npx tsc --noEmit`):** `0` errors.
- **ESLint (`npm run lint`):** `3` pre-existing React 19 errors (`PersonaStudioModal.tsx:205`, `SlideReferencePane.tsx:23`, `CodeBlock.tsx:144`), `0` warnings.
- **Production Build:** `10/10` routes compiled cleanly.
- **Deferred items untouched:** `B3D-04` (theme hydration flash) and `B3D-12` (3 pre-existing ESLint errors).

---

## 2. Independent Root-Cause Verification

Inspection of `src/lib/study/pomodoroController.ts` (`L138-L195`), `src/lib/store/appContext.tsx` (`L175-L202`), and `tests/batch2a_audio_timer.test.ts` (`L438-L522`) **confirms the reported root cause** and identifies three compounding factors:

1. **Un-unlocked `AudioContext` created outside a user gesture (`pomodoroController.ts:144-152`):**
   - `AppProvider` drives `pomodoroController.sync()` from `window.setInterval(..., 250)` and `document.addEventListener("visibilitychange", ...)`.
   - When the timer finishes 5–25 minutes after the user clicked **Start**, no transient user activation exists.
   - `sync()` invokes `onChime()` → `playSoftPomodoroChime()`, which instantiates a **brand-new `new AudioContext()`**.
   - Under Chromium / Edge / Electron / WebKit autoplay policies, a fresh `AudioContext` created outside a direct user gesture starts in `ctx.state === "suspended"`, and `playSoftPomodoroChime()` **never checks `ctx.state` and never calls `ctx.resume()`**.
2. **Premature scheduling on frozen `currentTime` + 1600 ms forced close (`pomodoroController.ts:154-190`):**
   - While `ctx.state === "suspended"`, `ctx.currentTime` stays frozen at `0`.
   - `playSoftPomodoroChime()` immediately calls `osc.start(0)` .. `osc.stop(1.23)` on the suspended context and schedules `window.setTimeout(closeOnce, 1600)`, closing the suspended context before any audio frame ever renders.
3. **Why existing tests missed it (`tests/batch2a_audio_timer.test.ts:513`):**
   - Existing unit test `7.` mocks `makeFakeWebAudioContext({ initialState: "running" })`, never exercising the real browser `"suspended"` state.
4. **Low peak gain (`pomodoroController.ts:171`):**
   - Even when running, the chime peaks at `0.12` on a pure sine wave, which can be hard to hear over ambient audio or low speaker volume (gently raising to `~0.24` with a clean decay keeps it soft yet clearly audible).

---

## 3. Lifecycle Safety Analysis — Priming `AudioContext` During `start()`

| Scenario | Safe Behavior Under Proposed Design |
|---|---|
| **Start and immediate pause** | `start()` creates/primes a dedicated chime `AudioContext`, calls `ctx.resume()` inside the user click gesture to unlock autoplay, and suspends it (`ctx.suspend()`) once unlocked so it uses **0% idle CPU**. Immediate `pause()` leaves the unlocked context suspended with zero audio glitch or leak. |
| **Pause and resume** | While paused, the context remains suspended (idle). Resuming (`start()`) re-confirms unlocked state cleanly (or re-creates if previously closed). Completion at `00:00` resumes cleanly. |
| **Reset / mode switch (`reset`, `switchMode`, `resetAll`)** | Immediately closes any primed chime `AudioContext` and clears its reference so cancelling a timer never holds an unused OS audio handle. Starting a new session later primes a fresh context inside that new user click. |
| **Repeated sessions** | After the 3-note completion chime finishes (`~1.25s`), oscillators/gains disconnect, the `AudioContext` closes, and the reference clears. Starting the next session primes a fresh context — at most **1** chime `AudioContext` ever exists at a time. |
| **Component unmount (`AppProvider`)** | A new `dispose()` method on `PomodoroController` (called from `AppProvider`'s unmount cleanup effect) cancels any pending safety timeout and closes any primed/playing chime `AudioContext`. |
| **Browser tab backgrounding** | Wall-clock `endAtMs - now()` triggers `sync()` on a throttled interval or immediately on `visibilitychange`. Because the chime `AudioContext` was already unlocked on the user's `Start` gesture, `await ctx.resume()` succeeds without needing a new gesture; if a strict browser blocks background audio, the rejected promise is caught gracefully and never blocks `PomodoroCompletionToast`. |
| **AudioContext suspension & cleanup** | Idle state = `suspended` (0% CPU); post-chime / reset / unmount state = `closed` (0 leaked contexts); all `resume()` / `suspend()` / `close()` errors are caught safely. |

---

## 4. Alternative Fixes Evaluated

| Option | Approach | Pros | Cons / Trade-Offs | Verdict |
|---|---|---|---|---|
| **Option A (Recommended)** | **Dedicated Gesture-Primed Chime `AudioContext` in `pomodoroController.ts`** — unlock on `start()`, suspend while counting down, `await ctx.resume()` before scheduling notes on completion, close immediately after last note / on `reset` / on `dispose()`. | Zero coupling to Audio Mixer; solves Chromium autoplay policy cleanly; 0% idle CPU; 0 leaked `AudioContext`s; preserves existing `playSoftPomodoroChime()` signature & tests; clean jsdom testability. | Small async state-machine coordination (sequence token to avoid `start()` suspend racing with an immediate completion). | **RECOMMENDED** |
| **Option B** | **Persistent Singleton Chime `AudioContext`** (keep open forever, never close between sessions, only suspend). | Only creates 1 `AudioContext` per page lifetime. | Holds an OS/browser `AudioContext` handle open indefinitely even after timer stops; weaker resource cleanup than Option A. | Not recommended |
| **Option C** | **Data-URI WAV in `HTMLAudioElement`** unlocked via muted `play()`/`pause()` on `start()`. | Avoids Web Audio oscillators. | Can emit an audible micro-click on unlock in some browsers; embeds static base64 WAV bytes; noisier mocking in jsdom; less flexible than Web Audio chime. | Not recommended |
| **Option D** | **Reuse `AmbientSoundEngine`'s `AudioContext`** | Reuses an existing context. | **Violates strict boundary** ("Do not modify the Audio Mixer"); couples chime behavior to ambient `masterGain`, mixer mute/suspend timers, and could accidentally wake/silence ambient audio. | **REJECTED** |

---

## 5. Narrow Implementation Proposal (Option A)

### Exact Files to Modify (2 source files + 1 test file)
1. **`src/lib/study/pomodoroController.ts`**
   - Add an internal `createPomodoroChimePlayer(createAudioContext?)` helper supporting `prime()`, `play()`, and `dispose()`, guarded by a monotonic lifecycle token:
     - `prime()` (invoked inside `start()`): creates `AudioContext` if none/closed, calls `ctx.resume()` synchronously inside the user gesture, and once resolved suspends it (`ctx.suspend()`) if `play()` has not started yet.
     - `play()` (invoked on completion): reuses the primed `AudioContext` (or creates one if unprimed), awaits `ctx.resume()` if `ctx.state === "suspended"`, reads `now = ctx.currentTime` **after** resume completes, schedules the 3 soft notes (`523.25 Hz`, `659.25 Hz`, `783.99 Hz`, peak gain `0.24`), disconnects nodes on `onended`, and closes + clears the context after the final note (with a 2000 ms safety close fallback).
     - `dispose()` (invoked on `reset()`, `switchMode()`, `resetAll()`, and controller `dispose()`): invalidates token, clears safety timer, and closes any open chime context.
   - Preserve exported `playSoftPomodoroChime(createAudioContext?)` with full backward compatibility: when `ctx.state === "running"`, schedule synchronously (zero breakage to existing tests); when `ctx.state === "suspended"`, call `ctx.resume()` and schedule once running.
   - Add `dispose(): void` to `PomodoroController`.
2. **`src/lib/store/appContext.tsx`**
   - Add a 3-line unmount cleanup `useEffect(() => () => pomodoroController.dispose(), [pomodoroController])`. Zero changes to Audio Mixer, IndexedDB, or themes.
3. **`tests/batch3d_stage2_5_pomodoro_chime.test.ts`** (new targeted test file)
   - Verify:
     1. Standalone `playSoftPomodoroChime()` resumes a `"suspended"` `AudioContext` before scheduling oscillators and closes it after the final `onended`.
     2. `pomodoroController.start()` primes & unlocks the `AudioContext` inside the gesture and suspends it while counting down.
     3. `start()` → immediate `pause()` leaves context suspended without playing sound or throwing.
     4. `pause()` → `start()` (resume) → completion plays chime cleanly once and closes context.
     5. `reset()`, `switchMode()`, `resetAll()`, and `dispose()` close any primed context and clear pending timers cleanly.
     6. Repeated sessions create & close cleanly with at most 1 active chime context at a time.
     7. Rejected `ctx.resume()` fails gracefully without throwing or blocking `toastMessage` / `sessionsToday`.

### Verification Plan After Approval
1. Run full Vitest (`npm test` — `126` existing + new chime tests), `npx tsc --noEmit`, `npm run lint` (verify exact 3 pre-existing errors unchanged), and `npm run build` (`10/10` routes).
2. Restart production server on `http://localhost:3000`.
3. Re-run **MQA-4** live (5-minute `Short Break` completion in Academic Paper + toggle to Cozy Espresso) with human speaker confirmation that the 3-note chime now plays audibly once alongside the toast.

### Risks & Rollback Strategy
- **Risks:**
  - *Race between `prime()`'s post-unlock `suspend()` and a very fast completion:* Mitigated by a monotonic `chimeToken` — `play()` increments the token before calling `resume()`, so any pending `suspend()` from `prime()` checks the token and aborts.
  - *Browser blocking background-tab audio even with an unlocked context:* Mitigated by catching `resume()` rejections cleanly so toast/session transition always succeed and audio resumes cleanly when focused.
- **Rollback:** Isolated to `pomodoroController.ts`, a 3-line unmount effect in `appContext.tsx`, and a standalone test file; trivial 1-step revert without touching Audio Mixer, Whiteboard, Player, or IndexedDB.

---

## 6. User Approval Question

**Do you approve implementing Option A (the narrow gesture-primed `AudioContext` chime fix in `src/lib/study/pomodoroController.ts`, unmount `dispose()` in `src/lib/store/appContext.tsx`, and targeted Vitest regression tests) so we can re-verify MQA-4 and close Batch 3D?**
