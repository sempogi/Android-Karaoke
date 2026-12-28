# KaraokeHD Changelog

This document tracks meaningful **KaraokeHD Player and Remote development gates**, important architectural changes, and their validation status.

> **Laboratory release policy:** A prepared source gate is **not** automatically a compiled, device-tested, or stable release. Player and Remote are separate applications and may have different versions. Preserve the last validated APK and source archive before testing a new gate.

## Status legend

- **Device-tested:** The recorded behavior was tested on an actual device; scope may still be limited.
- **Prepared / unvalidated:** Source changes were made, but a successful Android build and/or device test has not been reported.
- **Under evaluation:** A build or feature exists, but testing has not established stability.
- **Historical checkpoint:** An earlier recorded gate; not necessarily the current recommended release.

## Current source snapshot

| Item | Value |
|---|---|
| Player source gate | **P.1.1** (Playlist Manager compile correction) |
| Player display version in inspected project | `0.3.8.35.470` |
| Android build number in inspected project | `38870` |
| Target | `.NET 10 / net10.0-android` |
| Latest package in this working sequence | `KaraokeHD-Gate-P1.1-Compile-Fix.zip` |
| Build/device validation | **Pending** for P.1.1 |
| Major engine architecture | **MeltySynth + FluidSynth + TiMidity++** |

> The version/build fields above reflect source metadata, not a claim that the newest APK was compiled or validated. Do not assign a new version number or SHA-256 without an actual build and hash calculation.

---

## Unreleased / pending validation

### Gate P.1.1 — Playlist Manager compiler correction
**Status:** Prepared / unvalidated

**Fixed**
- Corrected the `ClearCommand` constructor callback after `ClearCode` gained an optional `suppressPreview` argument.
- Changed the callback to a parameterless lambda, addressing reported `CS1503` and `CS1593` compiler errors at `KaraokePlayerViewModel.cs:110`.

**Preserved**
- Gate P.1's playlist manager.
- Gate OPT.1B's numeric-preview suppression after manual song startup.
- Existing Player and Remote authorization paths.

**Validation needed:** Rebuild the Android project, then test playlist UI, play/queue actions, and keypad CLEAR behavior.

### Gate P.1 — Player Favorites / Recently Played manager
**Status:** Prepared / unvalidated

**Added**
- Two launch buttons inside Karaoke Controls for **Favorites** and **Recently Played**.
- A shared modal manager with two tabs, search, saved-song rows, and direct actions.
- Add/remove Favorites, remove individual recent entries, clear recent history with confirmation, **PLAY NOW**, and **QUEUE**.
- A presentation-only row model; the existing Player JSON stores remain authoritative.

**Reused**
- `favorites.json` and `recently-played.json`.
- `ExecutePlaylistActionAsync` for existing play/queue and kiosk authorization behavior.

**Validation needed:** Modal layout on portrait/landscape devices, large lists, song availability, direct playback, queue, NFC/kiosk restrictions, and compatibility with the Remote.

### Gate OPT.1B — Opening title / `000000` overlay correction
**Status:** Prepared / unvalidated

**Fixed in source**
- Traced a specific manual-play path: `PlayCodeAsync` called `ClearCode()` after playback startup, which set `SongCode` to `000000` and reopened the numeric preview over the song title.
- Added a suppressed-preview clear path for post-start cleanup while retaining ordinary keypad CLEAR behavior.
- Made explicit local/Remote numeric preview and the opening title mutually exclusive during their display lifetimes.

**Validation needed:** Manual six-digit play, Controller keypad, long introductions, and overlay timing.

### Gate OPT.1A — Song transition presentation state
**Status:** Prepared / unvalidated

**Fixed in source**
- Added lyric-visibility notification after loading a new lyric document and used the last-notified state guard during presentation ticks.
- Prevented the opening title from reappearing after its 12-second dismissal timer.
- Hid the numeric preview during song transitions and guarded a queued preview-timeout callback against cancellation.

**Validation needed:** Auto Next, invisible lyrics, double title appearance, seek/restart, pause/resume, and remote numeric preview.

---

## Major synthesizer milestone: three MIDI engines

### TiMidity++ integration — third MIDI synthesis engine
**Status:** Present in inspected source; individual device-validation status not established here

**Added / present**
- Native TiMidity++ MIDI playback alongside **MeltySynth** and **FluidSynth**.
- GUS `.PAT` patch-based synthesis and EAWPATS-oriented bank-0 configuration.
- Bundled `gus.zip` asset handling and runtime configuration using `default.cfg`, `gravis.cfg`, `gsdrums.cfg`, `gssfx.cfg`, and `xgmap2.cfg`.
- Dedicated **TiMidity++ Tuner** with patch-level gain, pan, detune, release-rate, and loop/envelope controls, plus reset-to-default functionality.
- Engine selection and playback-position/completion integration in the Android audio service.

**Architectural note:** MeltySynth and FluidSynth use SF2 SoundFonts; TiMidity++ uses GUS patch assets. Engine-specific instrument mapping and mixer behavior should be validated independently.

---

## Recorded Player checkpoints

### Gate W.3.1 — Isolated dead-field cleanup
**Recorded version:** `0.3.8.35.451`, build `38851`  
**Status:** Source cleanup gate; Android build validation not established in the inspected notes

- Removed two verified unused fields: `KaraokePlayerViewModel.lastHudUiTickMs` and `MainPage.youTubeLyricsPollBusy` in that gate's documented baseline.
- Explicitly preserved kiosk/NFC role state, Remote Controller integration, playback, lyrics, and XAML command bindings.
- Subsequent source may differ; do not treat the old README as proof of the present warning count.

### Gate M.4.7.1 — Automatic music-only recording
**Recorded version:** `0.3.8.35.309`, build `38699`  
**Status:** Device-tested

- Confirmed **Scoring OFF + Speaker Monitor OFF** records **music only**, without a microphone stem.
- Confirmed either microphone function enabled records **music + vocal**.
- Preserved prior sequential PCM recording, microphone hardening, and stereo monitoring behavior.

### Gate N.7.1G — Persisted scoring microphone auto-start
**Recorded version:** `0.3.8.35.179`, build `38559`  
**Status:** Historical device-tested checkpoint

- Native AAudio low-latency microphone capture.
- Scoring automatically starts silent native capture without requiring manual MIC ON.
- Optional speaker monitoring.
- Follow-up investigation was planned for distinguishing voice from environmental noise.

### Gate N.5.3.2 — Microphone confidence indicator
**Recorded version:** `0.3.8.35.103`, build `38483`  
**Status:** Under device evaluation at the recorded checkpoint

- Reused local microphone PCM capture to display note, frequency, input level, and detector confidence.
- Retained the last valid detected note during silence.

### Gate N.5.2f — Background Manager compact hide tab
**Recorded version:** `0.3.8.35.100`, build `38480`  
**Status:** Historical device-tested checkpoint

- Preserved the virtualized Background Video Manager, persistent JSON index, rescanning, manual import/editing, GENERAL and ASSIGNED ONLY modes, many-to-many song assignments, and song-specific video overrides.
- Added a compact hide tab for Karaoke Controls.

### Gate N.4.4 — Unified remote song authorization
**Recorded version:** `0.3.8.35.71`, build `38451`  
**Status:** Initial device testing passed; retained for further evaluation

- Kiosk Mode ON requires selected-card authorization and token deductions for manual local/Controller song requests.
- Kiosk Mode OFF remains unrestricted; Auto Queue filler remains token-free.

### Gate N.2.2.5 — NFC role visibility
**Recorded version:** `0.3.8.35.62`, build `38442`  
**Status:** Historical working proof of concept

- Player-authoritative NFC database and Controller input-client behavior.
- Admin card shows/unlocks Settings; non-Admin card hides Settings.
- Kiosk & NFC Manager requires Admin authorization per access.

### Gate M.2.3.8.13E.4 — Complete automatic channel ownership
**Recorded version:** `0.3.8.35.47`, build `38427`  
**Status:** Under evaluation; **not marked stable**

- Targeted full-song MIDI channel assignment, including Program 0 and late-entry channels.
- Built on multi-SF2 playback, exact bank/program selection, and manual assignment recall.

---

## Recorded Remote checkpoints

### Gate 3.8.19N.4.7C.1 — MusicXML stream compile fix
**Recorded Remote version:** `0.3.8.25.8`, build `38268`  
**Status:** Device-tested working checkpoint

- Standalone MusicXML opening/rendering, part selection, playback, SF2/MeltySynth with fallback, percussion, seeking, speed control, active-measure highlighting, and auto-follow.

### Gate 3.8.19N.3.1 — Section visibility fix
**Recorded Remote version:** `0.3.8.23.1`, build `38241`  
**Status:** Historical stable UI checkpoint

- Six-section Controller interface: HOME, SONGBOOK, PLAYLISTS, AUDIO, DISPLAY, MORE.
- Preserved numeric keypad, synchronized Auto Queue controls, nested feature visibility, playlists, lyrics alignment, camera controls, and wireless microphone functionality.

---

## Historical project evolution

- **VB6 era (around 2004 onward):** Early karaoke player and lyrics-editing experiments.
- **PSP / TiMidity experiments:** Legacy sample-based MIDI playback exploration.
- **Java phone and Symbian:** Mobile karaoke prototypes.
- **Python / Termux:** Terminal-based playback experiments.
- **HTML and PHP:** Portable browser karaoke, lyrics tools, and server-based catalog workflows.
- **Android / .NET MAUI:** Dedicated Player and Remote, SF2 engines, offline AI processing, native microphone, recording, scoring, video backgrounds, protected file replacement, and now three MIDI engines.

## Release checklist

Before calling any future gate stable:

1. Record the exact Player or Remote baseline and changed files.
2. Compile the intended architecture (`android-arm64` or separately tested x86_64).
3. Record APK filename, version/build, and source/APK SHA-256 hashes.
4. Validate the targeted change on the actual device.
5. Regression-test playback, Auto Next, lyrics, queue, Controller, and kiosk/NFC as relevant.
6. Preserve a known-good rollback package.
7. Mark the gate **device-tested** only after the checks pass.

For project overview and installation instructions, see [README.md](README.md).
