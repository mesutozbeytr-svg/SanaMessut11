# Project memory

## Product intent & audience

- **Sanasto9** by Zehradgnozby Ux — vocabulary/word-learning app (Finnish "sanasto" = vocabulary list), Vite + React, running via Bolt/StackBlitz.
- App includes a game list, playable game sessions, a settings screen, listening settings, signup/account creation, and an onboarding/repair flow.
- Backend: remote Supabase server + database; server URL and anon key are embedded in app code (`src/lib/supabase.ts`), verified healthy.
- User communicates in Turkish; assistant responds in Turkish.
- User frequently transfers the project Bolt → GitHub → a new Bolt account, so cross-account portability is a core requirement.
- User consistently demands scoped changes: nothing outside the requested edits may be altered or broken ("değiştirmeden ve bozmadan").

## Brand personality & voice

- Not yet explicitly established; awaiting further design requests.
- User values non-breaking fixes, clear root-cause explanations, and avoiding wasted tokens on repeat debugging.

## Visual design & UX direction

- App shell: **top header bar** + **bottom navigation** on normal pages; both fully hidden during active game sessions for immersion, restored on completion/exit.
- Top/bottom bars are sized to the **same height as the game bar** (visual consistency across shell and game screens).
- **Bottom nav selection style:** blue is the default color for all tabs; the selected tab is distinguished via a darker tone plus light-blue background highlight.
- **Back button styling (finalized):** all back buttons app-wide — including "Tüm Kelimeler" header and the import screen's "Geri dön" — share the same translucent light-blue background with a thin blue border; the previous stronger/solid blue exception for "Tüm Kelimeler" was removed per user request.
- "Listeler ve kelimeler" menu: **"Tüm Kelimeler"** and **"Favoriler"** cards have icons to the left of the title and reduced vertical height to match other word-list cards.
- Listening settings button on game screen: **smaller, less prominent text, thinner styling**; the selected word-list names box uses the same light-blue background.
- Login screen has a **"Bağlantıyı test et"** button that self-diagnoses mismatched server URL/key with an actionable message.
- A **repair (onarım) button** appears only when a service worker controls the page; `index.html` has a startup script for SW/cache cleanup.
- Writing games show blue/green feedback flashes that auto-fade shortly.

## Decisions, constraints & rationale

- Stack: **Vite + React**, Tailwind CSS, Lucide React icons, JSX, `@/` path alias → `src/`. No additional UI packages (per `.bolt/prompt`).
- **"Failed to fetch" root cause (resolved):** `.env`-based Supabase URL/key don't transfer via GitHub, so bundles got `void 0`. Fix: values embedded in app code (browser-safe anon key). New account = new database project, so old data doesn't auto-transfer; fix message stored in transfer guide.
- **Speech speed persistence (fixed, latest):** root cause of speed resetting was (a) remote/server copy of settings overwriting the newer local setting at session start, and (b) auto voice selection rewriting the speed record even when speed was unchanged. Fix: **local device settings always take priority** — remote copy used only when no local record exists; auto voice selection never touches speed. Set speed (e.g. 1.5) survives app restarts and applies globally across all games.
- **Voice selection (latest):** voice dropdowns show **all device voices without language filtering**; each voice's language is shown in parentheses next to its name. Any chosen voice is used as-is in games (`matchesLanguage` filter removed from the panel).
- **Listening settings apply globally:** pronunciation speed/voice from listening settings is used in **all** games, reading latest saved values at each utterance.
- **Batch selection UX:** "Tümünü seç" text auto-selection fixed in the bulk-select flow.
- **Filter behavior:** filters that would match zero visual-free words are disabled/pasif when no such words exist.
- Builds and type checks verified after changes; hard refresh (Ctrl+Shift+R) may be needed after cache issues. Known pre-existing lint: 3 errors in the service worker file, unrelated to recent changes.

## Open questions & assumptions

- Full feature set beyond games, settings, signup unconfirmed; app UI language is Turkish (user's language), name is Finnish-derived.
- No explicit brand/design preferences yet beyond specific card/bar/nav adjustments.
- Service worker residue may still surface; repair button unverified in practice.
- Assumption: user will keep the transfer guide updated if server URL/key ever change; guide effectiveness on a fresh account untested.
- Assumption: unified light-blue back-button styling and speed-priority fix match user expectations; confirmation pending after user testing.