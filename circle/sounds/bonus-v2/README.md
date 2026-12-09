# Circle Prototype V2 bonus audio — Vanja handoff

Exported 9 December 2026. This is the recorded-audio pass after the completed V1 synthesized-audio integration.

## Delivery

- 14 selected bonus cues, each provided as WAV 48 kHz, Ogg Opus 96 kbps, and AAC/M4A 128 kbps.
- WAVs were downloaded using ElevenLabs Sound Effects history's **WAV 48kHz** action. No local MP3-to-WAV conversion or new generation was used.
- Opus and M4A were encoded directly from those downloaded WAVs. Service export does not independently establish that the service's stored master was uncompressed.
- Each WAV was checked against the exact existing prototype MP3 by decoded waveform correlation (>0.9999 for every cue). The selected shield is V3 variation #4, generation `qNWRGZa42DNCargaAdHY`.
- `manifest.json` records generation IDs, durations, source attribution, SHA-256 hashes, and the prototype's gain, rate, jitter and tail limits. Gain values are before the game's master gain.
- Use Opus when supported, M4A otherwise. If Opus fails to fetch or decode, retry M4A. Prefix URLs with the deployed game base path.

## Cue mapping

| Cue | Trigger |
| --- | --- |
| collect | Orb arrives at the Collector; not the ordinary 1x arc hit or a Collector state upgrade. |
| star-travel | Collector-to-star intro flight; aligned to the hand-over and trimmed to the visible flight duration. |
| star-pop | Intro star lands / first star is handed over at the journey intro boundary. |
| star-tick | Each unprotected star-to-ring contact, including contacts which also collect a prize. No bonus-dud fallback. |
| milestone | All refill marks collected: spent stars are revived. Not a normal base-game hit. |
| bonus-win | V2 finale burst when the multiplier-to-money count starts, once per result. No count tick/end ding over this finale. |
| shield-loop | Sustained loop while at least one live star has an actual active shield grant. V3 variation #4. Fade in 150 ms; stop with 300 ms fade (source stops after 320 ms). |
| fx-shield | Shield/power grant event. |
| fx-save | Protected star contact; also used on slingshot save. Preserve existing event semantics. |
| fx-expire | Transition from some live shielded star to none, while bonus is still running; short bubble pop. |
| fx-mark | Each refill arc collected; milestone plays separately when the full set is complete. |
| fx-out | Individual star uses up its hits and exits/explodes; not only the final star. |
| fx-clear | Ring shatter/clear transition, including hand-over to the next ring. |
| fx-extra | Retrigger grants additional balls, when that feature is present. |

## Preserve production behaviour

Leave Vanja's base-game cashout, death, multiplier notes, original rebound, background loops and 12x bonus-prize note unchanged. They are not replacement assets in this package. The 12x prize and rebound are existing Gamio sprite regions, not fx-prize or fx-rebound recordings.

No bonus-dud, tension, tension-final, milestone-grand, title stomp, or other-mode-only cue is included. Intro flight must not trigger a shield loop merely because simulation time is negative. Reset, dismissal, mute and master volume must control the bonus through the game-owned audio context.

## Local check

Open `/audio-preview` to compare downloaded WAV with the two delivered formats; shield repeats until paused. The embedded main-game bonus loads this delivery set through the existing sample API. Base-game audio sources are unchanged.

The standalone Bonus Lab now uses that same sample API and master context. All menu clicks use the Gamio production sprite. Mute and volume are shared across in-app menu navigation; leaving a game stops its background loop. The preview's base references use the real production sprite regions, including rebound rather than the launch pop.

Validate at game speed: intro hand-over, ordinary and protected contacts, shield expiry, refill, individual star exit, ring clear and the once-only finale. Check repeated bonuses, interruption/reset and mute/unmute. Listening in the final production mix remains part of QA.

Prototype references: commits `72226bb`, `b56ad23`, `296983a`, followed by the agreed local cue removals and this delivery pass. Do not copy those commits wholesale: this package intentionally keeps only the approved bonus set.
