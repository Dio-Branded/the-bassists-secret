# The Bassist's Secret — Bass Tab Studio Pro

**Drop in any song. Get the bass tab back.**

A desktop app that isolates the bassline from a full mix with AI source separation, detects every note, and turns it into playable tablature — with an interactive visualizer and practice mode.

---

## See it in action

![Live tab visualizer — bass isolated and transcribed in real time](docs/demo.gif)

*The visualizer during playback: detected notes flow across the 5-string fretboard timeline while the song plays. Bass-only, no-bass and original tracks have independent volume — practice with the band, without the bassist.*

🔊 **[Watch the same demo with audio](https://dio-branded.github.io/the-bassists-secret/)** — hear the isolated bass over the mix while the tab scrolls.

## Sample output

Real, unedited output from the transcription pipeline — *Billie Jean* (Michael Jackson), opening riff, detected from the original audio and auto-fingered onto a 5-string bass:

```
      F#  C#  E   F#  E   C#  B   C#
G |---------------------------------|
D |---------2-------2---------------|
A |-----4---------------4---2---4---|
E |-2-----------2-------------------|
B |---------------------------------|
```

The same pipeline scored **857 detected notes** across the full song, each with timing, pitch, and an automatically chosen string/fret position.

## How it works

```
audio (mp3/wav/YouTube) → AI source separation (bass stem)
  → pitch detection (5 ms resolution) → note filtering
  → automatic fingering → interactive tab visualizer
```

- **Runs 100 % locally** — your audio never leaves your machine
- **GPU-accelerated** (NVIDIA CUDA) with automatic CPU fallback
- Tuning-aware fingering (4/5-string, standard & drop tunings)
- Practice mode: playback with moving cursor, speed control, and section looping

## About this repository

The application's source code is private.
This repository hosts the **optional GPU acceleration pack** (CUDA runtime DLLs) that the app downloads on demand — see [Releases](../../releases).
