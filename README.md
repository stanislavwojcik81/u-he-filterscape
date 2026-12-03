<h1 align="center">U He Filterscape - Spectral Filter and Morphing Plugin on Windows 10/11</h1>

<p align="center"><i>U He Filterscape is a spectral filter and morphing plugin built for sound design and electronic music production. It combines a multi-band filter bank, spectral freeze, drawable filter curves and modulated morphing into a single instrument-friendly tool. Producers, sound designers and electronic musicians reach for it when they want their filters to move, breathe and reshape a sound rather than simply cut it.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-4c9a2a?style=flat&labelColor=161b22" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="U He Filterscape on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://stanislavwojcik81.github.io/u-he-filterscape/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About U He Filterscape

U He Filterscape is a spectral filtering and morphing plugin made by U He, a vendor known for detailed software synthesizers and effects. Unlike a conventional subtractive filter that carves away highs or lows with a fixed slope, Filterscape works across the frequency spectrum in bands and lets you draw the response by hand before modulating it over time. The morphing engine is what separates it from a plain EQ or filter: you can store different filter states and blend between them as the music plays.

The plugin was built for people working in a DAW on Windows 10 or 11, where it loads as a VST or similar plugin inside the host rather than running as a standalone app. It handles audio in real time, so it sits alongside your synths, samplers and other effects in a project. Sound designers use it on individual tracks, on buses and on full mixes when they want a filter that changes character across a section instead of staying put.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | Any DirectX-compatible display adapter | Dedicated GPU for larger sessions |
| Storage | 200 MB free for plugin files and presets | SSD with room for sample libraries |
| Host | VST2 or VST3 compatible DAW | 64-bit DAW with sidechain support |

## What It Does

* Splits incoming audio into multiple frequency bands you can filter independently.
* Draws custom filter curves directly in the plugin window so the response matches what you hear in your head.
* Freezes the spectral content of a sound, holding a moment in place while the source keeps playing.
* Morphs between stored filter states over time, driven by an LFO, envelope or manual control.
* Modulates filter parameters so the tone shifts continuously instead of sitting still.
* Loads and saves presets so a filter setup can be recalled across projects and shared with collaborators.
* Processes audio in real time inside the DAW, so changes are audible as you make them.

## Why It's Useful

If you have ever tried to get a filter to sweep in a way that feels musical, you know the limits of a standard cutoff knob. Filterscape lets you shape the whole response curve and then move it, which means a single plugin can produce a slow, evolving texture across an entire breakdown without you drawing automation lane by lane. That saves a lot of clicking and keeps the result sounding deliberate.

Spectral freeze is the other reason people keep it around. Grabbing a slice of a vocal, a guitar chord or a noise wash and holding it as a pad is the kind of thing that normally needs a sampler and a lot of editing. Filterscape does it in place, so you can turn a transient into a drone and then filter that drone with the same curve you were already using.

The morphing side helps when a track needs to change over its length. You set up two or three filter characters, assign a modulator, and the sound travels between them as the song moves. It is the difference between a static effect and one that feels like part of the arrangement.

## Getting Started

1. Download the Filterscape installer for Windows and run it, then let it place the plugin in your VST2 or VST3 folder.
2. Open your DAW and rescan plugins, then add Filterscape to an audio track or bus.
3. Open the filter display and draw a curve by clicking and dragging across the frequency range.
4. Set the morph control to a slow LFO so the curve begins to move on its own.
5. Play audio through the track and confirm the filter is responding, then save the patch as a preset.

## Common Tasks

**Design a sweeping filter for a synth lead.** Add Filterscape to the lead track, draw a band-pass style curve, then assign the morph knob to an envelope follower so the filter opens with each note.

**Freeze a vocal into a pad.** Load Filterscape on a vocal bus, enable spectral freeze during a sustained note, and lower the mix so the frozen layer sits behind the dry vocal.

**Morph between two filter characters across a section.** Save one curve as state A and a brighter curve as state B, then automate the morph control from A to B over the build-up.

**Tame a harsh bus without dulling it.** Use the multi-band section to pull down only the problem band, leaving the rest of the spectrum intact, and confirm the change by bypassing and re-enabling the plugin.

## FAQ

### Does Filterscape run as a standalone application?

No, it loads as a plugin inside a VST2 or VST3 compatible DAW on Windows. You will need a host program to open and use it.

### Can I use my own drawn curves as presets?

Yes, curves you draw can be saved within a preset so you can recall them in other projects or share them with other users of the plugin.

### Does spectral freeze work on live input?

It works on whatever audio is passing through the plugin, including live input routed through your DAW, though the result depends on how your host handles monitoring.

### Which DAWs support the morphing modulation?

Any host that passes modulation and automation to plugins should work, since the morph control is exposed as an automatable parameter.

## Notes

U He Filterscape is a commercial plugin developed by U He. Windows, VST and the names of other products mentioned here are trademarks of their respective owners. Feature availability and system behavior may differ between plugin versions.