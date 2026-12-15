<h1 align="center">Serato Scratch Live - Timecode Vinyl DJ Software on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-1f6feb?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Serato Scratch Live - timecode vinyl, DVS controller, digital DJ software, vinyl emulation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Serato Scratch Live on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Setup and Launch</h2>

<p align="center">
  <a href="https://pallavimurphy.github.io/serato-scratch-live/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added 96 kHz audio engine support for Rane SL interfaces, reducing latency on high sample rate drivers.
* Fixed cue point drift that occurred when switching between REL and ABS playback modes mid-track.
* Improved waveform rendering performance for libraries over 40,000 tracks in the Browse panel.
* Removed the legacy ID3v1 tag writer; track metadata now writes exclusively to ID3v2.3 and ID3v2.4 frames.
* Updated the bundled ASIO driver installer to version 3.4.2, resolving driver conflicts with Windows 11 24H2.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.1 | 2026-02-10 | 96 kHz engine, waveform performance, ID3v1 writer removed |
| 2025.4 | 2025-11-18 | FLAC cue import, ASIO driver 3.4.0, crash on sleep fixed |
| 2025.3 | 2025-08-05 | REL/ABS mode fix, browse search rewrite, DPI scaling |
| 2025.2 | 2025-05-21 | Hot cue quantize, overview thumbnails, tag cache rebuild |
| 2025.1 | 2025-02-14 | New cue engine, SL 4 driver update, loop recorder fixes |

## Core features

* Control digital music files from vinyl records and CDJs through a timecode interface.
* Play, scratch, and cue tracks using a timecode vinyl record or timecode CD.
* Support Rane SL interfaces and compatible audio hardware through ASIO and Core Audio style drivers.
* Analyze track tempo and build beat grids for automatic looping and sync.
* Set and recall hot cues, loop points, and cue points stored per track in the library.
* Browse and search local libraries with smart crates, album art, and BPM tags.
* Record mixes to WAV and AIFF files directly from the software.
* Use REL and ABS playback modes to switch between relative and absolute timecode control.

## Migration from previous versions

Serato Scratch Live 2026.1 changes how track metadata is written on Windows: the ID3v1 writer is gone, so tags are stored in ID3v2.3 or ID3v2.4 frames only, and cues saved by versions before 2025.1 are converted to the new cue engine on first load. The library database moves from the Documents folder to `AppData\Roaming\Serato\ScratchLive` and the old database file is not read in place.
​
Before upgrading, back up the existing library database file and your crates folder to a separate drive. After installing 2026.1, launch the software once and let the cue conversion finish before connecting an SL interface; then reopen the Backup Cues dialog to confirm cue points and loops carried over for each crate.

## FAQ
​
### Can I use Scratch Live with timecode CDs instead of vinyl?

Yes. Switch the input to CD mode in the Setup screen and use any supported timecode CD. The same relative and absolute playback controls apply to both CD and vinyl timecode.

### Why does my SL interface show as offline after a Windows update?

Check the ASIO driver version in Device Manager and reinstall the bundled driver from the Serato Scratch Live folder. Version 3.4.2 resolves the 24H2 device enumeration issue that leaves the interface unlisted.

### Where are my cue points and loops stored?

Cue points and loops live in the library database and are written back to the track file's ID3v2 frames when you save. Backing up the database folder preserves cue data across reinstallations.

### Can I record a mix while playing from timecode?

Yes. Open the Record panel, choose WAV or AIFF, and start recording from the Sessions screen. Recording runs alongside timecode playback and stops automatically when the input signal drops out.

## Notes

Serato, Scratch Live, and Rane are trademarks of their respective owners. This page covers the Windows release of Serato Scratch Live and its interaction with supported timecode hardware; interface availability depends on the Rane SL driver line.

<!-- m:96675b693f -->

