<h1 align="center">Xln Audio Ds 10 Drum Shaper - Transient Shaping Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-2563eb?style=flat" alt="Release 2026"></p>

<p align="center"><i>Xln Audio Ds 10 Drum Shaper - drum bus transient shaper, attack sustain control, VST3 plugin, drum punch processor</i></p>

<p align="center"><img src="./assets/cover.png" alt="Xln Audio Ds 10 Drum Shaper on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">▶️ Get Started on Windows</h2>

<p align="center">
  <a href="https://vishals7889.github.io/xln-audio-ds-10-drum-shaper/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a per-band transient offset control so attack and sustain can be shaped independently on the low and high bands of the drum bus.
* Fixed a case where the attack envelope reset early when the plugin was loaded at buffer sizes below 64 samples.
* Improved real-time CPU usage on multi-core hosts by moving envelope detection to a dedicated audio worker thread.
* Removed the legacy 32-bit VST2 target and dropped the remaining DX shell entries from the installer.
* Updated the bundled VST3 SDK and hardened preset loading against malformed `.dssp` files.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 4.2.0 | 2026-02-10 | Per-band transient offset, CPU optimization, 32-bit VST2 removed |
| 4.1.3 | 2025-12-18 | Envelope reset fix, preset browser filter, installer refinements |
| 4.1.0 | 2025-10-29 | Sidechain input support, undo history for knob moves, UI scaling |
| 4.0.2 | 2025-08-07 | Crash fix on offline render, meter ballistics corrected |
| 4.0.0 | 2025-06-21 | New DSP engine, 4-band mode, redesigned panel |

## Core features

* Single attack and sustain knobs reshape drum bus transients without a full compressor chain.
* Four-band mode isolates kick, snare, and cymbal energy for independent transient shaping.
* Real-time attack and sustain meters show gain change over the incoming signal.
* Internal and external sidechain inputs drive envelope detection from a separate track.
* Host tempo sync links the envelope release to project tempo for consistent grooves.
* A/B compare and full undo history for attack, sustain, and band gain moves.
* Preset browser with tags and a filter field, saving to `.dssp` files.
* VST3 and AAX builds with install targets for 64-bit Windows first.

## Migration from previous versions

Version 4.2 drops the 32-bit VST2 target and the DX shell entries, so hosts that still scan `Program Files (x86)\VstPlugins` will no longer see a DS-10 instance there. Preset files from 4.0 and 4.1 remain readable, but the legacy 32-bit preset folder is no longer scanned at startup. The multitrack sidechain bus and the old four-band mode are gone, replaced by the per-band transient offset control, which covers less ground than the old multitrack bus.

Before upgrading, back up `Documents\XLN Audio\DS-10\Presets` so existing `.dssp` files are preserved, then run the 4.2 installer, which removes the old VST2 and DX entries from the host scan paths. Import your backed-up presets from the plugin's preset browser using the "Import" button. Optionally, copy the host scan path cache to restore it if your DAW still reports stale plugin entries.

## FAQ

### Does DS-10 write automation for the new per-band transient offset to the host?

Yes. The per-band transient offset exposes its own automation lanes for each band in VST3 and AAX hosts, and existing attack and sustain automation lanes keep their parameters unchanged.

### Where does DS-10 store its presets and settings on Windows?

Presets are `.dssp` files under `Documents\XLN Audio\DS-10\Presets`, and global settings are in `%APPDATA%\XLN Audio\DS-10\settings.xml`. Both locations can be moved from the plugin's preferences panel.
​
### Can I run DS-10 on a drum bus that is also feeding another transient shaper?

Yes. The internal sidechain detector reads the input without summing with the output, so chaining a second transient shaper after DS-10 does not cause double counting of the same attack.

### Does the installer roll back the 32-bit VST2 and DX entries if I downgrade?

No. Reinstalling an earlier version does not restore the removed 32-bit VST2 or DX entries; you must re-run the older installer itself, which restores them.

## Notes

XLN Audio and DS-10 are trademarks of XLN Audio AB. This page describes the current Windows build of the plugin. Windows is a trademark of Microsoft Corporation. Preset files remain compatible with the version shown here.

<!-- m:6d6377bf6a -->

