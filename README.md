# KaraokeHD

**KaraokeHD is an experimental, offline-first Android karaoke platform built with .NET MAUI.** It pairs a dedicated **KaraokeHD Player** with a separate **KaraokeHD Remote** companion app, and supports traditional MIDI/KAR karaoke, MP3-LRC playback, local AI-assisted karaoke creation, advanced audio controls, and performance tools.

> **Major update: THREE MIDI SYNTHESIZER ENGINES.** KaraokeHD now provides **MeltySynth, FluidSynth, and TiMidity++**, giving users three different sound-generation approaches: SF2-based controlled playback, SF2-based alternative synthesis, and classic GUS `.PAT` patch-based playback.
>
> **Laboratory project:** Functionality, reliable playback, architectural validation, and successful device testing take priority over cosmetic enhancements. Experimental gates are not automatically stable releases.

**[Development changelog](CHANGELOG.md)** · Gate history, validation status, and release notes.

## Highlights

- **Three MIDI engines:** MeltySynth, FluidSynth, and TiMidity++.
- **MIDI/KAR and MP3-LRC:** Progressive karaoke highlighting, including Enhanced LRC word timing.
- **Offline AI tools:** Vocal/instrumental separation and AI-assisted Enhanced LRC generation.
- **Advanced MIDI audio:** Multi-SF2 catalogs, 16-channel monitoring, mixer control, per-song instrument assignments, and configurable drum kits.
- **Microphone and performance:** Device-aware calibration, low-latency monitoring where supported, singing scores, and music-only or music-plus-vocal recording.
- **Visual stage:** Song-assigned video backgrounds, general rotating videos, photographs, cameras, and idle song presentation.
- **Player + Remote:** Song discovery, playback and queue control, MIDI/KAR repair, MusicXML scores, wireless microphone input, and media management.
- **Saved playlists:** Favorites and Recently Played with direct playback and queue actions. The latest Player-local manager is an experimental gate awaiting device validation.

## Download KaraokeHD

Prebuilt Player and Remote APKs, source packages, and device-testing releases are distributed through the project's Google Drive folder.

**[Download KaraokeHD Player, Remote, and test releases](https://drive.google.com/drive/folders/1uzKgq8kEgkySe327vFV9i20q6Q9_ZzFi?usp=sharing)**

> The folder may contain experimental builds. Preserve your current validated APK, source archive, and user data before trying a newer gate.

## Screenshots

These are existing screenshot files from the original [Android-Karaoke GitHub repository](https://github.com/sempogi/Android-Karaoke). They are linked using their actual repository filenames rather than the uncommitted `docs/images/` placeholders.

### KaraokeHD Player

![KaraokeHD Player screenshot 1](Screenshot_2026-11-14-02-22-22-837_com.functional.mauikaraoke.jpg)

![KaraokeHD Player screenshot 2](Screenshot_2026-11-18-01-23-05-062_com.functional.mauikaraoke.jpg)

![KaraokeHD Player screenshot 3](Screenshot_2026-11-18-01-23-16-113_com.functional.mauikaraoke.jpg)

![KaraokeHD Player screenshot 4](Screenshot_2026-11-18-01-24-16-493_com.functional.mauikaraoke.jpg)

![KaraokeHD Player screenshot 5](Screenshot_2026-11-18-01-39-11-142_com.functional.mauikaraoke.jpg)

![KaraokeHD Player screenshot 6](Screenshot_2026-11-18-01-42-43-965_com.functional.mauikaraoke.jpg)

![KaraokeHD Player screenshot 7](Screenshot_2026-11-18-01-45-38-549_com.functional.mauikaraoke.jpg)

![KaraokeHD Player screenshot 8](Screenshot_2026-11-18-01-47-33-003_com.functional.mauikaraoke.jpg)

### KaraokeHD Remote

![KaraokeHD Remote screenshot 1](Screenshot_2026-11-18-01-48-52-846_com.functional.karaokehd.controller.jpg)

![KaraokeHD Remote screenshot 2](Screenshot_2026-11-18-01-49-05-468_com.functional.karaokehd.controller.jpg)

![KaraokeHD Remote screenshot 3](Screenshot_2026-11-18-01-52-27-212_com.functional.karaokehd.controller.jpg)

> Screenshot links are relative to the GitHub repository root. Keep the existing JPG filenames and their capitalization unchanged.

---

# Three MIDI Synthesizer Engines

**This is a major architectural expansion:** KaraokeHD is no longer limited to two synthesis engines. The current Player source exposes three engine selections through its Android audio service.

| Engine | Sound source | Main character | Typical use |
|---|---|---|---|
| **MeltySynth** | User-supplied SF2 SoundFonts | KaraokeHD-controlled MIDI compatibility and instrument behavior | Predictable playback, custom assignments, expressive MIDI handling |
| **FluidSynth** | User-supplied SF2 SoundFonts | Alternative native synthesis and SoundFont rendering | Broad SF2 experimentation and a different synthesis character |
| **TiMidity++** | GUS `.PAT` patch sets, including the configured EAWPATS workflow | Classic patch-based sample synthesis | Comparing legacy-style MIDI playback against the SF2 engines |

The engines are alternatives, not three simultaneous layers that must all be active. Their audio output, instrument mapping, and available controls may differ. Results depend on the selected engine, sound library, MIDI file, and Android device.

## 1. MeltySynth

MeltySynth is the carefully controlled KaraokeHD synthesis path. It integrates the Player's MIDI compatibility handling, SoundFont selection, channel authority, and mixer workflow. Special handling for expressive guitar parts, including pitch bends, is part of the project's playback experiments.

Choose MeltySynth when you want:

- Controlled instrument selection and per-song overrides.
- Multi-SF2 experimentation.
- Predictable behavior with KaraokeHD's MIDI compatibility logic.
- Direct integration with channel controls.

## 2. FluidSynth

FluidSynth provides an alternative native SF2 synthesis path. It supports SoundFont-based playback and the Player's FluidSynth-specific channel/mixer authority mechanisms.

Choose FluidSynth when you want:

- Another rendering character for the same MIDI song.
- Broad SF2 compatibility experiments.
- Multi-SF2 instrument selection.
- A less manually tuned starting point for some SoundFont collections.

## 3. TiMidity++ — New Major Engine

**TiMidity++ adds classic GUS `.PAT` patch-based MIDI playback to KaraokeHD.** The current source includes a native TiMidity++ playback path, configuration handling, and a dedicated tuner page.

The bundled configuration workflow includes `gus.zip` and a patch configuration set with files such as `default.cfg`, `gravis.cfg`, `gsdrums.cfg`, `gssfx.cfg`, and `xgmap2.cfg`. The runtime configuration gives the EAWPATS bank-0 mapping priority in the inspected implementation.

Capabilities represented in the current code include:

- Native TiMidity++ MIDI rendering with Android audio output.
- GUS `.PAT` patch inventory and configuration.
- EAWPATS-oriented General MIDI instrument mapping.
- Drum-bank and percussion-patch configuration.
- A dedicated **TiMidity++ Tuner** for patch-level experimentation.
- Tuner adjustments for gain, pan, detune, release rate, and loop/envelope options, with a reset-to-default workflow.
- Playback position and completion integration with the KaraokeHD Player.

**Important:** TiMidity++ uses GUS patch assets rather than treating the SF2 catalog as its native sound source. Do not assume SF2 bank/program settings apply identically to this engine. Some mixer or instrument-management behaviors are engine-specific and should be validated separately.

### Comparing the three engines

1. Load the same MIDI/KAR song.
2. Select one engine and its compatible sound source.
3. Keep the output route and volume conditions as consistent as practical.
4. Compare instrument mapping, percussion, timing, expression, and CPU usage.
5. Repeat with the other engines without assuming identical patch or preset names.

---

# Why Is the APK More Than 300 MB?

KaraokeHD is not an ordinary karaoke player. Large experimental Player APKs include substantial offline AI model assets, particularly for:

1. **Vocal and instrumental separation** from MP3 audio.
2. **AI-assisted lyric creation** and Enhanced LRC synchronization.

The current source also includes native audio components and assets for multiple playback engines. Actual APK size varies by build, architecture, packaging settings, and included models.

### Offline MP3-to-karaoke workflow

1. Select an MP3 that you legally own or are authorized to use.
2. Separate vocals from accompaniment locally.
3. Analyze the isolated vocal track.
4. Generate synchronized Enhanced LRC lyrics.
5. Review or correct words and timing.
6. Play the instrumental track with progressive highlighting.

The intended AI processing workflow runs locally rather than requiring an online transcription or stem-separation service. Processing time depends on song length, CPU, memory, storage, and thermal conditions. Generated lyrics may still need human correction.

---

# Main Components

## KaraokeHD Player

The Player is the primary Android playback and library authority. Its capabilities include:

- MIDI/KAR playback using **MeltySynth, FluidSynth, or TiMidity++**.
- MP3 playback with standard or Enhanced LRC lyrics.
- Offline AI vocal/instrumental splitting and Enhanced LRC creation.
- Multi-SF2 catalog and per-song instrument assignments.
- Real-time 16-channel MIDI monitoring, mute/solo, instrument control, and master EQ.
- Local song catalog, numeric selection, queue, and Auto Queue.
- Saved Favorites and Recently Played history.
- Experimental Player-local playlist manager with search, editing, PLAY NOW, and QUEUE.
- Microphone calibration, monitoring, singing-score capture, and performance recording.
- Background image, camera, and song-assigned video management.
- Remote-control endpoints and protected MIDI/KAR replacement.

## KaraokeHD Remote

The separate Remote companion app extends the Player with:

- Automatic Player discovery and manual address setup.
- Local SQLite-backed song search and catalog synchronization.
- Numeric song selection and play/pause/stop/seek/queue commands.
- Auto Queue and queue-clearing controls.
- MIDI channel monitoring and instrument-related controls.
- Lyric color and background dimmer settings.
- Media/photo upload and camera background management.
- Integrated MIDI/KAR lyric repair and protected return to the Player.
- MusicXML score display, playback, part selection, and active-measure following.
- Wireless microphone input and advanced audio/display controls.

The Player remains authoritative for library data, kiosk authorization, and supported remote operations.

---

# MIDI, KAR, and MP3-LRC Karaoke

## MIDI/KAR playback

- Local MIDI/KAR loading and indexed six-digit song codes.
- Pause, resume, stop, seek, and automatic transition to the next queued song.
- Playback-position reporting and Android foreground playback support.
- Multiple compatible SoundFonts for SF2 engines; GUS patches for TiMidity++.
- Per-song instrument overrides and real-time 16-channel manipulation where supported.
- Guide-channel detection and mute/solo options.

## MP3-LRC playback

- Standard line-timed LRC and Enhanced LRC.
- Word-level progressive highlighting and synchronized scrolling.
- Existing or downloaded LRC files, or locally generated replacements.
- Manual lyric review and correction for transcription/timing errors.
- Instrumental playback using locally separated accompaniment tracks.

## Progressive lyrics and stage presentation

KaraokeHD supports uppercase lyrics, token/word highlighting, line and screen-break markers, instrumental/interlude banners, countdowns, configurable lyric-fill colors, and compact portrait/landscape presentation. Timing and visual behavior may vary by playback mode.

---

# Multi-SF2 and Real-Time MIDI Mixer

The SF2 engines can work with multiple user-supplied `.sf2` files. The Player catalogs instruments by SoundFont, bank, and program, allowing different channels to draw instruments from different SF2 files.

The 16-channel mixer can expose channel number, detected instrument, SF2/bank/program where applicable, guide-channel confidence, mute, solo, percussion, and manual assignment state. Manual assignments may remain authoritative rather than being immediately replaced by subsequent MIDI program events.

### Drum-kit inventory

For SF2 playback, KaraokeHD can inspect percussion presets in bank 128 instead of relying only on a fixed list. Examples may include Standard, Room, Power, Electronic, TR-808, Jazz, Brush, Orchestra, and custom kits, depending on the SoundFont.

General MIDI convention uses Channel 10 for percussion. TiMidity++ has its own GUS patch/drum mapping, so its configuration should be evaluated separately from SF2 preset inventory.

---

# Microphone, Scoring, and Recording

## Microphone and automatic calibration

KaraokeHD evaluates the active audio route to compensate for device-specific timing. On supported devices, native low-latency monitoring can provide very small perceived delay. Actual results depend on Android audio implementation, USB/wired/Bluetooth routing, buffering, and device load. Wired or suitable low-latency USB input is generally preferable for live monitoring.

## Singing score

The scoring architecture collects a lightweight timestamped microphone performance trace during playback, including detected note, frequency, confidence, input level, timing, and silence. After the song, it can compare that trace against MIDI reference notes and chords, considering pitch, octave equivalence, timing, partial and sustained matches, confidence, and missing input. This avoids running the full score comparison continuously in the audio playback path.

## Performance recorder

The Player supports music-only recording when microphone functions are off, and music-plus-vocal recording when microphone capture is active. The current design uses separate PCM stems and offline final mixing rather than relying on uncontrolled speaker-loopback capture.

---

# Saved Playlists and Auto Queue

KaraokeHD maintains **Favorites** and **Recently Played** data in Player-managed JSON files (`favorites.json` and `recently-played.json`). Recent history records play counts and timestamps.

The latest **Gate P.1/P.1.1** source adds an experimental Player-local manager accessible through Karaoke Controls, with Favorites and Recently Played tabs:

- Search by song code or title.
- Add/remove Favorites.
- Review and remove recent entries, or clear history with confirmation.
- Play a saved song directly or add it to the queue.
- Use the existing Player playlist action and authorization path.

**Status:** This UI gate is prepared in source and has received a reported compiler correction, but it is **not described here as device-tested or stable**. Remote and Player releases can advance independently; verify the corresponding APK before claiming parity.

Auto Queue and kiosk/NFC authorization remain separate responsibilities. Automated filler behavior should not be confused with manually requested playback or queue actions.

---

# Background Video Manager

Videos in the designated `background` folder can be scanned and used as:

- **General:** Available for background rotation across songs.
- **Assigned Only:** Restricted to linked songs.

Many-to-many assignment is supported: one video may serve multiple songs, and one song may have multiple videos. Song-specific assignments can take priority over general rotation. Camera and photographic backgrounds are also available in supported Player modes.

---

# MIDI/KAR Lyrics Editor and Protected Replacement

The Remote's integrated editor supports a practical repair workflow inspired by Karakan:

1. Find the song in the Remote catalog.
2. Download the authoritative Player MIDI/KAR file.
3. Preserve the six-digit code and expected filename.
4. Edit text, line/screen markers, and token timing.
5. Preview locally using supported playback controls.
6. Save, reparse, and perform round-trip validation.
7. Upload the validated replacement.

The Player verifies catalog association, expected filename, file structure, staged readability, and final integrity, and preserves rollback protection around supported replacements. Editing does not change copyright ownership or licensing requirements.

---

# MusicXML and Wireless Microphone

The Remote can open MusicXML as a musical score with part selection, SF2-based playback, percussion, seeking, playback-speed control, active-measure highlighting, and automatic score following.

The Remote may also act as a wireless microphone source for the Player. Network quality and buffering influence latency; local wired or low-latency USB microphones remain preferable for the tightest live-monitoring response.

---

# Song Catalog and Initial Installation

The Player uses a local SQLite song catalog with six-digit codes, filename-derived title/artist display, cursor-paged searching, synchronization, rebuild, and supported import/export/update operations.

## 1. Select a storage location

On first setup, choose the main KaraokeHD storage location. The expected library structure is:

```text
KaraokeHD/
└── karaoke/
    ├── sf2/         # User-supplied SF2 SoundFonts
    ├── background/  # Background videos
    └── karaoke/     # MIDI/KAR library and subfolders
```

## 2. Add MIDI/KAR songs

Place at least one valid MIDI or KAR file in the inner `karaoke` library (including supported subfolders or ZIP-based organization). Initial catalog creation needs a valid song and may create `karaokeHD.db`. If no valid song is found, add one and rerun setup.

## 3. Allow initial setup restarts

Directory creation, storage checks, catalog initialization, and sound-library verification may require restarts in experimental builds.

## 4. Configure the selected MIDI engine

- **MeltySynth / FluidSynth:** Add legally obtained `.sf2` files under `KaraokeHD/karaoke/sf2/`, then select/verify them through the Player's SF2 workflow (for example, `System > Technical Info > Select SF2`, where available).
- **TiMidity++:** Use the dedicated TiMidity++ configuration/tuner workflow. Its native playback source is the GUS `.PAT` patch configuration, not the SF2 folder. The current code prepares its GUS assets from `gus.zip` into the runtime configuration area.

## 5. Scan background videos

Put videos in `KaraokeHD/karaoke/background/`, then run the Player's video scan (for example, `System > Video > Scan`). A black video stage before the initial scan may simply indicate that no background source has been initialized.

---

# Building from Source

### Requirements

- Windows and a compatible .NET SDK with the Android/.NET MAUI workload.
- Android SDK and an ARM64 Android test device or compatible environment.
- Sufficient space for native libraries, AI models, temporary stems, and recordings.
- User-supplied media and SoundFonts where required.

The source project targets **`net10.0-android`**. The inspected source metadata reports display version **`0.3.8.35.470`**, Android build **`38870`**. These are **source-package identifiers, not proof of a validated APK release**.

Preferred laboratory APK build process:

1. Clear `bin` and `obj`.
2. Force package restore.
3. Publish `net10.0-android` for `android-arm64` in Debug APK mode when appropriate.
4. Disable fast deployment and embed required managed assemblies.
5. Find the newest APK and copy it beside the build script with a release-specific filename.
6. Compile and device-test before promoting the gate.

The source includes `build.ps1` and `build-x86_64.ps1`; use the appropriate target for the test device and validate the scripts in your Windows environment.

---

# Media, Copyright, and SoundFont Notice

KaraokeHD does **not** grant ownership or redistribution rights to media processed or played through the application. Users must provide legally obtained or authorized MP3, MIDI, KAR, SF2, LRC, MusicXML, images, and videos, and comply with their licenses and applicable laws.

KaraokeHD does not distribute third-party commercial song collections, copyrighted karaoke lyrics, or third-party SF2 SoundFont libraries as a music bundle. **The TiMidity++ implementation includes GUS patch assets/configuration in the inspected source; those assets have their own provenance and licensing considerations and should not be conflated with the absence of third-party SF2 files.**

Vocal separation, transcription, recording, editing, and format conversion do not alter ownership, public-performance rights, or redistribution restrictions.

---

# Release and Gate Information

KaraokeHD evolves through protected, device-tested development gates. Player and Remote versions may advance independently, and the newest source archive is not necessarily the most stable APK.

For each published gate, record:

- Gate name and scope.
- Display version and Android build number.
- Architecture, source package, and source SHA-256.
- APK filename and SHA-256.
- Compilation and device-test status.
- Preserved behavior, known limitations, and rollback checkpoint.

Maintain detailed gate histories in GitHub Releases, `CHANGELOG.md`, and release-specific notes. The latest inspected **P.1.1** package contains the Player playlist manager and a compiler-delegate correction; its device validation remains pending.

---

# Project Philosophy and History

KaraokeHD is a long-running personal laboratory project. Its lineage includes VB6 karaoke experiments beginning around 2004, PSP/TiMidity work, Java phones, Symbian, Python/Termux terminal playback, portable HTML karaoke, PHP karaoke servers, browser-based playback, and modern Android Player/Remote applications.

Earlier experiments appeared under names including `sempogi`, `noobdou`, `codex45`, `doggy`, `axlrose`, `spartacute`, `spartacus`, and `kentoterror`.

Development principles:

- Functionality and playback reliability before decoration.
- Proof of concept before architectural escalation.
- One scoped gate and device validation at a time.
- Preserve working behavior and stable rollback points.
- Local-first processing and controlled information sharing.
- Controlled file replacement and protected user data.
- Build features to solve observed problems, not merely to expand scope.

---

# Software Disclaimer

KaraokeHD is provided **as is** for software development, interoperability testing, personal experimentation, MIDI/KAR research, offline audio-processing research, and legitimate karaoke use. No warranty is made for compatibility with every device, song, SF2/GUS patch set, AI model, audio route, or experimental feature.

Before testing a new gate, back up the validated APK and source package, SQLite catalogs, songs, SF2 files, GUS configuration/patch assets where applicable, MP3/LRC files, AI stems, recordings, editing workspaces, settings, and background media.

Third-party libraries, models, patch assets, and Android components remain subject to their respective licenses and attribution requirements.

**Development status:** Active laboratory development. A feature is considered stable only after the relevant compilation and device tests pass.
