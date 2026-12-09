# Circle FE — Integrate Circle Prototype V2 bonus sounds

New follow-up task for completed V1 sound task [Circle FE — Use Circle prototype sounds in the game bonus](https://app.clickup.com/t/1an2tzqv5qg). Do not edit the unrelated Collector-upgrade task.

List: Product Backlog (`901214446369`)
Status: to do
Assignee: Vanja Legac (`60360970`)
Game: Circle
Component: Frontend
Item Type: Task
Custom priority: Medium
Built-in priority: Normal
Epic: [Epic] Circle Game — Post-MVP (`869fj5qkv`)
Related task: completed V1 sound task above
Attachment: `circle-bonus-v2-vanja-2026-12-09.zip` (WAV 48 kHz originals + Opus/M4A delivery copies, manifest, and README)

## Overview

The completed V1 task integrated synthesized bonus sounds. Port the selected recorded sound pass from Circle Prototype V2 into Circle-B, following its event timing and playback behavior. The handoff includes 14 WAV 48 kHz exports and Opus/M4A delivery copies, including the approved protective-star shield loop variation #4.

## Prototype implementation map

- `src/hooks/useAudio.ts`: prototype audio sample registry, per-cue gain/trim settings, shared sample playback API, and shield-loop fade/stop behavior.
- `src/lib/bonusAudio.ts`: approved V2 cue allowlist and Opus-first/M4A-fallback URL selection and decode retry.
- `src/components/game/RingBreakCanvas.tsx`: event triggers and timing for star travel/pop/tick, shield grant/save/expiry loop, refill marks/milestone, individual star exits, ring clear, retrigger, and finale.
- `src/components/game/CircleAudioProvider.tsx`, `src/components/game/GameRoot.tsx`, and `src/components/game/LabNav.tsx`: shared audio context, master mute/volume, menu click cue, and navigation behavior.
- Use `README.md` and `manifest.json` in the attached package for cue meanings, gain/trim settings, exact file paths, generation IDs, and hashes. Treat the prototype as the behavioral reference; do not copy its base-game assets.

## Included cues

`collect`, `star-travel`, `star-pop`, `star-tick`, `milestone`, `bonus-win`, `shield-loop`, `fx-extra`, `fx-shield`, `fx-expire`, `fx-mark`, `fx-save`, `fx-out`, `fx-clear`.

## Acceptance Criteria

- Integrate all 14 bonus cues at the matching Circle-B events using the attached cue map and playback settings.
- Use Opus when supported and M4A otherwise; retry M4A after an Opus fetch/decode failure, and support the deployed base path. Both delivery copies come from the supplied WAV export.
- Align `star-travel` and `star-pop` with Collector hand-over and intro landing. Do not play a stomp under the title.
- Play `star-tick` for each unprotected star contact, including prize contacts. Do not load or play `bonus-dud`.
- Start `shield-loop` only after a real shield grant, keep it active while any live star is protected, then fade/stop when none remain. Intro negative time must not activate it.
- Play `fx-shield`, `fx-save`, and `fx-expire` on grant, protected contact/save, and shield expiry respectively.
- Play `fx-mark` for each refill mark and `milestone` when the complete refill set revives spent stars.
- Play `fx-out` for each individual star exit, `fx-clear` for ring clears, and `fx-extra` when a retrigger grants additional balls.
- Play `bonus-win` once at the V2 finale burst; do not layer count ticks/end dings over it.
- Exclude `tension`, `tension-final`, `milestone-grand`, `bonus-dud`, `fx-prize`, and `fx-rebound`.
- Keep production base-game cashout, death, multiplier notes, rebound, backgrounds, menus, and the existing 12x prize note unchanged; those are not replacement assets in this task.
- Route bonus sounds through the game-owned audio context so mute/master volume apply immediately. Reset, bonus dismissal, and return to base play leave no bonus audio running.
- Compare the production integration with the Prototype V2 preview at actual game speed, including repeat bonus, reset, and mute/unmute.

The completed V1 sound task remains Done. This V2 task draft has not been written to ClickUp.
