---
name: audacity-hip-hop-mastering
description: Master finished hip-hop and rap stereo mixes with Audacity's free built-in effects. Use for premaster evaluation, level-matched reference listening, restrained mastering EQ and compression, limiting, loudness checks, translation, troubleshooting, and lossless final export.
---

# Hip-Hop Mastering in Audacity

## Operating principles

- Preserve the incoming mix's musical feel, groove, vocal clarity, transients and focused low end.
- Listen first. Make small corrections to real problems and do as little processing as the mix requires.
- Treat every numerical setting below as an Audacity starting point from the research, not a named engineer's actual setting or a mandatory target.
- Use only free built-in Audacity effects. The research baseline is stable 4.0.2 with modern Compressor/Limiter controls introduced in 3.6. Do not rely on Echo, Distortion or Auto Duck in 4.0.2; the release-specific report identifies them as returning in 4.1. Skip saturation rather than claiming a faithful stock substitute.
- Do not imitate advanced dynamic EQ, multiband processing, analog color, true-peak/oversampled limiting or stereo widening when no faithful built-in equivalent is available. Audacity's peak ceiling is not proof of true-peak compliance.
- Save project versions; duplicate important audio before destructive processing. Compressor and Limiter can run realtime in Audacity 4.

## Mastering workflow

### 1. Evaluate the incoming premaster

1. Start with a stereo mix comfortably below clipping. Prefer a 24- or 32-bit WAV at the native mix sample rate, without a final limiter used only to make it louder.
2. Do not normalize to 0 dBFS just to make its waveform large.
3. Listen from beginning to end without touching controls. Identify the two or three largest issues; prioritize musical feel and balance.
4. Import at least one commercially mastered reference. Create temporary copies of the reference and mix and apply Loudness Normalization to a common monitoring level, e.g. -18 LUFS. Compare these copies, not the unmatched original levels; discard the temporary copies after comparison. This is a comparison level, not the final mastering target.
5. If the defect belongs to a specific vocal, drum or bass element, return to the mix instead of forcing stereo mastering to compensate. If broad correction repeatedly requires more than about 2–3 dB, revisit the mix if possible.

### 2. Correct tone if needed

Use Filter Curve EQ, one broad move at a time. Start within about ±0.5–1 dB (up to ±1.5 dB for initial adjustments).

| Audible issue | Audition this starting adjustment |
|---|---|
| Low-mid cloudiness | -0.5 to -1 dB around 200–300 Hz; example -0.75 dB at 250 Hz |
| Excessive bite | -0.5 to -1 dB around 2.5–4 kHz |
| Genuine lack of openness | +0.5 dB around 8–12 kHz |

Compare each adjustment at matched perceived loudness. Skip EQ when the mix already sounds right. Keep headroom before boosts.

### 3. Compress only if it improves cohesion

If the mix already has appropriate dynamics, bypass compression completely. If it needs cohesion, audition:

| Compressor setting | Starting position |
|---|---|
| Ratio | 1.5:1 |
| Attack | 40 ms (30–50 ms range) |
| Release | 150 ms (120–200 ms range) |
| Knee | 8 dB (6–10 dB range) |
| Make-up | 0 dB |
| Threshold | Adjust for roughly 0.5–1.5 dB of gain reduction, normally around 1 dB |

Retain kick/snare transients and the bass relationship. If the signal becomes smaller, duller or less rhythmic at matched loudness, use less compression or skip it. Where needed, recheck tone after compression and make another small EQ adjustment. Do not add compression or widening out of habit.

### 4. Limit last

Use the modern built-in Limiter after any necessary EQ and compression.

| Limiter setting | Starting position |
|---|---|
| Threshold | Approximately -3 dB; adjust by ear |
| Output (called Make-up Target in older documentation) | -1 dB |
| Knee | 2 dB |
| Lookahead | 2 ms |
| Release | 75 ms |

Initially allow only around 1–2 dB of peak reduction. Lower threshold only as far as necessary without sacrificing low end, kick attack, vocal smoothness or groove. A -1 dB sample ceiling is a conservative starting margin, not a true-peak measurement.

If the limiter pumps/distorts or the kick becomes short, back off. If the problem recurs, identify the element consuming headroom and return to the mix. Do not force the master limiter to repair a poor balance.

### 5. Loudness and quality review

- Use Loudness Normalization only for a specified delivery target or temporary A/B copies. Do not chase a universal streaming LUFS figure or assume a loudness number proves quality.
- Compare the master and premaster at matched perceived loudness, and compare against the level-matched reference.
- Listen to the entire song; check verse, chorus and densest final section (about 20 seconds each for focused comparison).
- Check headphones, small speakers, low playback volume and mono. Verify that vocals remain clear, low-end pitch and rhythm translate, and kick/snare retain punch.
- Listen for flattening, 808 fuzz or altered sustain, cymbal grit, sibilance, audible swells and pumping. Verify that any loudness increase has not degraded the song.
- If review reveals a problem, return to the specific affected EQ, dynamics, limiter or mix stage and recheck at matched level. Repeat until the master is musical and consistent throughout.
- Audacity lacks the complete metering infrastructure of dedicated mastering software. Do not claim exact true-peak or advanced metering verification from a sample-peak limiter or Loudness Normalization alone.

For a diagnostic headroom test, the research suggests comparing a 60 Hz sine and a 1 kHz sine at approximately -18 dBFS to reveal unintended level change, clipping or distortion. These diagnostic tones are not musical references.

### 6. Export

- Export stereo 24-bit WAV at the native session sample rate unless the destination specifies another format. Export 16-bit only when specifically required.
- FLAC at 24-bit is a lossless archival/delivery alternative.
- Make an optional listening MP3 only after the lossless master exists; use 256 kbps VBR or 320 kbps for high-quality music. Avoid repeated lossy conversion.

## Troubleshooting guide

| Symptom | Corrective action |
|---|---|
| Kick loses weight or shortens | Reduce limiting or compression; use less gain reduction and revisit low-end balance in the mix. |
| 808 becomes fuzzy or inconsistent | Ease limiter drive; examine bass/headroom upstream. |
| Entire master swells after transients | Reduce excessive dynamics processing; return to the mix if low-frequency imbalance is causing it. |
| Cymbals gritty or vocal harsh | Back off limiting; audition small EQ corrections only for a whole-mix issue, otherwise revisit the mix. |
| Master is louder but less open | Match playback loudness and bypass unnecessary processors. |
| Master sounds good on chorus only | Recheck verse, chorus and densest ending; revise the affected stage and audition again. |

## Research basis

These instructions synthesize *Hip-Hop Mixing and Mastering in Audacity Using Only Free Built-In Effects* and *Hip-Hop Mixing and Mastering in Audacity: Translating Elite Engineer Workflows to Stock Effects*. The documented practices are Mike Bozzi's restrained EQ, level-matched A/B and minimal dynamics/widening; Colin Leonard's full-song listening, small EQ moves and native-rate premaster delivery; Chris Athens' focused low end, small processing stages and avoidance of aggressive limiting; and Stuart White's upstream correction when limiter testing exposes headroom problems. Use the stable-release-specific availability guidance where the two reports conflict. The settings are research-derived Audacity adaptations; the reports are documentation-verified rather than controlled Audacity listening tests.
