---
name: audacity-hip-hop-mixing
description: Mix hip-hop and rap vocal takes, beats, drum and 808 stems, and complete multitrack songs using only free built-in Audacity effects. Use for vocal cleanup, EQ, compression, manual de-essing, parallel processing, beat balance, vocal effects and automation, mix review, troubleshooting, and preparing a stereo premaster for mastering.
---

# Hip-Hop Mixing in Audacity

## Operating principles

- Preserve the performance, groove, producer's sound and rough mix identity. Establish levels and hierarchy before processing.
- Build around the lead vocal, drums and bass; listen in the full mix instead of perfecting each element in solo.
- Correct only audible problems before adding character. Use the smallest effective adjustment, compare bypassed at matched loudness, and skip unnecessary effects.
- Treat every numerical setting below as a research-derived Audacity starting point, not a named engineer's actual preset or a required target.
- Use only built-in effects in Audacity. The research baseline is stable 4.0.2, with the modern Compressor and Limiter introduced in 3.6. Do not assume Echo, Distortion or Auto Duck are available in 4.0.2; they are reported as returning in 4.1. Avoid these disputed effects for this baseline. Do not invent equivalents for dynamic EQ, multiband compression, dedicated de-essing, analog saturation, automated sidechains or advanced send routing.
- Compressor, Limiter and Reverb support realtime operation in Audacity 4; most other effects are destructive. Save project versions and duplicate important tracks before major destructive edits.

## Workflow

### 1. Prepare and balance

1. Import the vocal and beat/stems. Keep the rough mix on a muted track as a reference; compare periodically at matched perceived level.
2. Edit mouth clicks, bad punch-ins and unwanted silence. Check layered drums for timing and phase; inspect waveforms and nudge clips when needed. Do not EQ away phase cancellation.
3. Use Clip Gain, track Volume and envelopes to set the raw balance. Reduce excessively loud syllables about 2–5 dB before compression. Ordinary vocal peaks around -12 to -6 dBFS provide practical headroom.
4. Establish the vocal and then the kick/808/snare relationship; bring in other instruments around them. Never independently peak-normalize every stem to the same level.
5. Separate verse and hook takes when their performance intensity calls for different processing. Use distinct clips or tracks with different settings.

### 2. Lead vocal

Work through the following in order, using only necessary steps.

| Problem or objective | Built-in procedure and starting values |
|---|---|
| Steady background hiss/fan noise | Get a noise-only profile, then Noise Reduction: reduction 4–6 dB, sensitivity 4–6, smoothing 3–6 bands. Use the lowest effective setting; one research workflow starts smoothing at 0–3 bands for music. |
| Rumble | High-pass 70–90 Hz, 12 dB/octave. Deep voice 65–80 Hz; lighter voice 80–100 Hz. Raise only until rumble disappears; retain chest/body. |
| Mud/boxiness | Filter Curve EQ: start -2 dB at 200–350 Hz; a broader 1–3 dB cut across 200–500 Hz may suit the source. |
| Harshness | Filter Curve EQ: -1 to -3 dB around 2.5–4.5 kHz if aggressive; search 700 Hz–2 kHz for nasal resonances and cut minimally. |
| Inconsistent dynamics | Compressor: threshold -18 dB, ratio 3:1, knee 6 dB, attack 10 ms, release 80 ms, lookahead 3 ms, make-up 0 dB. Adjust threshold for roughly 3–5 dB gain reduction on louder phrases. |
| Sibilance | Select only offending s/sh/t events; reduce local Clip Gain 2–4 dB or use Filter Curve EQ around the actual sibilant band, typically 5–9 kHz, with a broad -3 dB starting cut (range -2 to -5 dB). Do not dull the whole vocal for a few consonants. |
| Missing presence or air | Only after cleanup: try +1 to +2 dB at 3–5 kHz or a broad +1 dB at 8–12 kHz if needed. Reconsider HPF if thin. |
| Local words still buried | Use Clip Gain or envelope rides about 0.5–2 dB. |

Audition manual de-essing before heavy compression or brightening if harsh sibilance is already apparent; reassess after compression.

For an aggressive rap vocal, audition HPF 70 Hz, corrective EQ (-2 dB mud, -1 dB harsh resonance), Compressor -20 dB threshold, 4:1 ratio, 15 ms attack, 70 ms release, then manual de-essing. If required, add a second lighter Compressor at 2:1, 25 ms attack, 120 ms release, 1–2 dB gain reduction. Preserve articulation.

For extra density without flattening the dry lead, duplicate the vocal, compress the duplicate around 6:1 at a lower threshold, and blend about 10–18 dB below the lead by ear.

### 3. Ambience and vocal throws

- Reverb return: duplicate the vocal; enable Wet Only. Start room 25–35%, stereo width 100%, pre-delay 25–40 ms, damping 55–70%, reverberance 20–35%, low tone 25–40%, high tone 45–65%. Set return roughly 15–22 dB below lead. Filter unwanted low end on the return.
- Manual delay: duplicate the vocal or selected words, shift later and lower the duplicate's volume. Quarter-note seconds = 60 / BPM; eighth note is half that, dotted eighth is three quarters. At 120 BPM: 500, 250 and 375 ms respectively. At 140 BPM: quarter 428.6 ms, eighth 214.3 ms. Duplicate for successive repeats, reducing each by 4–8 dB.
- Make selected-word throws momentary and subtle rather than washing the entire performance. Filter the effect copy and ride its level manually; do not rely on automatic ducking.
- If words smear, increase pre-delay, lower return or shorten reverberance.

### 4. Drums, bass and beat

- **Kick:** if needed, +1 dB around 50–80 Hz for body, -1 to -2 dB at 250–400 Hz for cardboard tone, +1 dB at 2–4 kHz for definition. Optional compression 2:1, 20–30 ms attack, 60–100 ms release.
- **808/bass:** remove subsonic energy below roughly 25–30 Hz only if it wastes headroom. Do not automatically roll off the fundamental at 40–50 Hz. If kick and bass compete, decide which owns the deepest octave, adjust levels/EQ/timing or dip the 808 envelope manually around major kicks.
- **Snare:** if needed, -2 dB near 800 Hz–1.2 kHz; +1–2 dB at 5–8 kHz for presence; gentle -1 dB above 9–10 kHz only if piercing. Slight cuts at 6–10 kHz may help overly harsh hats/snare.
- **Parallel drums:** render a temporary stereo drum stem, re-import and duplicate. Compress the duplicate at -24 dB threshold, 8:1 ratio, 10 ms attack, 80 ms release, 6 dB knee, 0 dB make-up. Bring up quietly underneath the clean drums for density without replacing impact. If low end disappears, check alignment and mono.
- **Stereo instrumental/two-track:** treat an already processed beat conservatively; preserve the rough's character. If the vocal is masked, try a broad -1 dB around 2–3 kHz (or 1–2 dB across 1.5–4 kHz at the actual conflict) in the beat before raising the voice. When stems exist, correct the particular competing stem instead.
- Use group/track gain changes to retain section contrast; a chorus may benefit from 0.5–1 dB lifts on selected groups rather than more compression.

### 5. Full mix and review

1. In the densest section, ensure the lead, kick, snare and 808 can all be distinguished. Compare hook and verse. Confirm the vocal remains intelligible at low listening volume.
2. Inspect kick/808 overlaps, low-frequency consistency and mono translation. Check that the parallel drum layer adds size without audible pumping.
3. Fix an individual track before applying master EQ. Use master Filter Curve EQ only for an issue shared by the entire mix; begin with moves under 1 dB.
4. Add optional master compression only if the mix feels disjointed: 1.5:1 ratio, 30 ms attack, 120 ms release, 6 dB knee, 0 dB make-up; set threshold for about 1 dB, occasionally 2 dB, reduction on loud sections. Bypass if kick, groove or clarity suffer.
5. If using Limiter for peak protection during mixing, start threshold -3 dB, Output -1 dB, knee 2 dB, lookahead 1–3 ms, release 50–100 ms. Do not drive for mastering loudness.
6. Troubleshoot and repeat affected steps until the full mix translates. Compare matched-loudness with the rough and bypass effects to preserve the performance.
7. Deliver a stereo 24-bit WAV premaster at the original session sample rate, bypassing any last-stage limiter used solely for loudness. Do not repeatedly encode/decode MP3.

## Troubleshooting

- Dull consonants or lost punch: raise threshold, lower ratio or lengthen attack toward 15–25 ms on vocals.
- Breaths/noise pumping: lengthen release, lower ratio or do more pre-compression gain editing.
- Metallic/watery noise artifacts: reduce Noise Reduction or sensitivity; listen to removed noise and back off if recognizable performance appears.
- Thin vocal: lower HPF cutoff before boosting lows.
- EQ sounds unnatural or clips: reduce boosts, preserve headroom and compare at matched loudness.
- Buried lyrics: remove competing midrange and ride individual phrases before raising the entire vocal.
- Low-end cancellation: inspect timing/phase and mono; do not compensate with boosts.
- Kick shortening, gritty cymbals or audible swells: reduce limiter drive or address the headroom-consuming source upstream.

For testing, use 20–30 seconds of dry verse with quiet/loud lines, sibilance and breathing; 8–16 bars with repeated kick/808 overlaps; and verse, chorus and densest section for translation checks.

## Research basis

These instructions synthesize *Hip-Hop Mixing and Mastering in Audacity Using Only Free Built-In Effects* and *Hip-Hop Mixing and Mastering in Audacity: Translating Elite Engineer Workflows to Stock Effects*. The reports translate documented practices rather than reproduce proprietary chains: Young Guru (gain, subtractive EQ and phase), MixedByAli (drum clarity and parallel density), Alex Tumay (preserving vocal character and creative delay), Leslie Brathwaite (vocal-first balance, space and automation), Jaycen Joshua (parallel processing and section dynamics), Bainz (vocal editing, rough identity and throws), and Stuart White (fix upstream rather than overload limiting). Use the stable-release-specific availability guidance where the two reports conflict. The reports are documentation-verified, not controlled Audacity listening tests.
