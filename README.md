<h1 align="center">8dio Lacrimosa Choirs - Syllable Choir Phrase Library on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-8957e5?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><i>8dio Lacrimosa Choirs - syllable choir phrases, legato articulations, poly-syllabic phrases, ostinato patterns</i></p>

<p align="center"><img src="./assets/cover.png" alt="8dio Lacrimosa Choirs on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Download Button</h2>

<p align="center">
  <a href="https://bayusite284.github.io/8dio-lacrimosa-choirs/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a Legato Mode selector in the Articulation panel that switches phrase playback between sustained vowel tails and re-triggered syllables without reloading the patch.
* Fixed an issue where Poly-Syllabic phrases in the Ostinato slot lost their phrase-start marker after a host tempo change.
* Improved voice-count handling so 40-voice ensemble patches release their samples cleanly when a MIDI note is cut by the host's transport stop.
* Removed the legacy 32-bit wrapper from the Windows installer, which now installs only the 64-bit VST3 at the standard Program Files path.
* Updated the phrase browser's search index so filtering by syllable count and vowel type returns matches within the first keystroke.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 3.4.0 | 2026-02-18 | Legato Mode selector, phrase browser search index, 64-bit only installer |
| 3.3.2 | 2025-11-04 | Fixed ostinato tempo drift, cleaner voice release |
| 3.3.1 | 2025-08-21 | Poly-syllabic marker fix, reduced RAM on ensemble mic |
| 3.3.0 | 2025-03-12 | New ostinato phrase set, mic balance presets |
| 3.2.4 | 2024-10-30 | Fixed legato crossfade, installer path cleanup |

## Core features

* Loads syllable-based choir phrases as playable patches with legato transitions between held notes.
* Provides poly-syllabic articulations for multi-syllable word cycling under a single note.
* Includes ostinato phrase banks that lock to host tempo and follow transport position.
* Maps ensemble sections across keyboard ranges with adjustable voice-count patches.
* Offers close, room, and hall microphone positions with per-position level and pan controls.
* Synchronizes phrase start and release behavior to the host's MIDI transport and note-off events.
* Supports VST3 hosting on 64-bit Windows, with phrase browser filtering by syllable and vowel.

## Migration from previous versions

Version 3.4.0 drops the 32-bit plugin wrapper, so projects that still reference the 32-bit build will show a missing plugin on load and must be pointed at the 64-bit VST3. The phrase library format is unchanged, but the articulation settings file moved from the old per-patch folder into the shared Lacrimosa settings directory, and the Legato Mode control is new, so existing patches default to the previous sustained-tail behavior until it is changed.

Before upgrading, copy your articulation presets folder to a backup location outside the 8Dio directory. After installing 3.4.0, open the plugin's Settings page on Windows and use Import Legacy Presets to pull your backed-up articulation settings into the new shared directory. Verify that your DAW scan path includes the 64-bit VST3 folder, then resave any projects that referenced the 32-bit plugin.

## FAQ

### Why did my articulation settings disappear after updating?

Version 3.4.0 relocates articulation presets to a shared settings directory. Use the Import Legacy Presets button on the Settings page and point it at your old per-patch folder or a backup copy.
​
### Can I keep the 32-bit plugin alongside the new version?

No. The 3.4.0 installer removes the 32-bit wrapper. Projects that used it need to be reassigned to the 64-bit VST3, which reads the same phrase library.

### How does the Legato Mode selector affect existing ostinato phrases?

Ostinato phrases keep their tempo-locked behavior. Legato Mode applies only to sustained and poly-syllabic phrase playback, so tempo-locked ostinato patterns are unaffected by the selector.

### Where does the phrase browser read its search index from?

The browser builds its index from the installed phrase library on first launch and refreshes when the library is re-scanned from the Settings page. Clearing the plugin's cache folder forces a full rebuild.

## Notes

8Dio Lacrimosa Choirs is a registered trademark of 8Dio. Windows 10 and Windows 11 are trademarks of Microsoft Corporation. Phrase library content and plugin binaries remain the property of their respective owners, and all referenced vendor names are used for identification only.

<!-- m:010d613d75 -->
