<h1 align="center">Native Instruments Driver - Distortion Effect Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0969da?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><i>Native Instruments Driver - distortion plugin, mid/side processing, tone controls, Windows VST3</i></p>

<p align="center"><img src="./assets/cover.png" alt="Native Instruments Driver on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Install Wizard for Windows</h2>

<p align="center">
  <a href="https://mahesh-soft16.github.io/native-instruments-driver/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a mid/side balance slider to the Tone panel so bass and drum buses can be driven independently without a separate instance.
* Fixed an issue where the envelope follower reset to zero when the host transport was stopped mid-loop, causing a level jump on playback resume.
* Improved CPU efficiency of the oversampling stage by roughly 18 percent at 4x on multi-core systems.
* Removed the legacy 32-bit VST2 build from the installer; only VST3 and AAX are installed on Windows 10/11.
* Updated the bundled preset library to 120 presets, with new folders for drum bus and full mix chains.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2.4.0 | 2026-02-10 | Mid/side balance slider, envelope reset fix, preset library update |
| 2.3.2 | 2025-11-18 | Oversampling CPU fix, installer cleanup, AAX stability |
| 2.3.1 | 2025-09-02 | Tone knob taper correction, preset browser search |
| 2.3.0 | 2025-06-24 | New envelope modes, VST3 sidechain input, UI scaling |
| 2.2.4 | 2025-03-11 | Crash fix on project reload, license check retry |

## Core features

* Distortion engine with drive, tone, and output controls for shaping harmonic content.
* Envelope follower with attack and release settings that track input level in real time.
* Mid/side processing that lets you apply distortion to the center and sides separately.
* Tone section with low and high shelving plus a tilt filter for balancing bass and treble.
* Mix knob for parallel distortion without routing a second track in the host.
* Preset browser with tagging and search across factory and user folders.
* VST3 and AAX plugin formats with sidechain input support.
* Automatic gain compensation that keeps output level consistent as drive increases.

## Migration from previous versions

Version 2.4 drops the 32-bit VST2 plugin and moves user presets from the old Documents folder to the Native Instruments user content directory. Existing projects that referenced the VST2 build will need the plugin swapped to the VST3 version, and any saved mid/side settings from 2.3 carry over unchanged. Envelope mode names were renamed in 2.3.0, so older presets map to the closest equivalent automatically.

Before upgrading, open Native Instruments Native Access and run a content backup, or copy your preset folder to a separate drive. After installing 2.4, launch Native Access once so it can re-scan the plugin path and import presets from the previous location. Hosts that cached the old plugin ID should be rescanned from their plugin manager before reopening projects.
​
## FAQ

### Why did my VST2 plugin disappear after updating to 2.4?

The 32-bit VST2 build was removed in 2.4. Install the VST3 version and replace the plugin in any project that still points at the old format.

### Can I run Driver on a single drum bus and still affect only the sides?
​
Yes. Set the mid/side balance slider fully toward the side channel, then adjust drive and tone as usual. The center signal passes through unprocessed.

### Does the envelope follower respond to the sidechain input?

Yes, when sidechain input is enabled in the VST3 or AAX build, the envelope follower tracks the sidechain signal instead of the main input.

### Where are my user presets stored after the 2.4 update?

They now live in the Native Instruments user content directory under Documents. Native Access imports them automatically on first launch after the update.
​
## Notes

Native Instruments and Driver are trademarks of Native Instruments GmbH. Windows is a trademark of Microsoft Corporation. Plugin formats VST3 and AAX are properties of their respective owners.

<!-- m:95c8ae99b1 -->
