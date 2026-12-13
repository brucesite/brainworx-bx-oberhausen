<h1 align="center">Brainworx Bx Oberhausen - Analog Synth Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0a65c2?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Brainworx Bx Oberhausen - Oberheim SEM emulation, VST3 plugin, polyphonic synthesizer, TMT modeling</i></p>

<p align="center"><img src="./assets/cover.png" alt="Brainworx Bx Oberhausen on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://brucesite.github.io/brainworx-bx-oberhausen/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Brainworx Bx Oberhausen

Brainworx Bx Oberhausen is a software synthesizer from Brainworx that recreates the Oberheim SEM polysynth, combining the original two-pole multimode filter with TMT component modeling. It runs as a VST3, VST2, or AAX instrument inside a DAW on Windows.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i5 or AMD equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 4 GB | 8 GB or more |
| GPU or network | No GPU requirement, activation needs internet | Internet connection for license manager |
| Storage | 500 MB free space | 1 GB free space on SSD |
| Product-specific | VST3, VST2, or AAX host (DAW) | DAW with MIDI keyboard controller attached |

## Recipes

### Recipe 1: Load Bx Oberhausen as an instrument track

Get the synth running inside your DAW so you can start playing.

1. Open your DAW and create a new instrument track.
2. In the plugin browser, open the Brainworx folder and select bx_oberhausen.
3. Wait for the plugin window to appear, then confirm the license prompt if shown.
4. Arm the track and play a few notes on your MIDI keyboard.

**Gotcha:** Bx Oberhausen is an instrument, so loading it on an audio or effects track will produce no sound.

### Recipe 2: Dial in a classic SEM filter sweep

Shape the two-pole multimode filter for the signature Oberheim sweep.

1. In the Filter section, set the mode switch to Low Pass.
2. Lower the Cutoff knob to about 30 percent.
3. Raise Resonance to around 50 percent.
4. Assign Modulation to Cutoff and push the mod amount up, then play held notes.

**Gotcha:** High resonance with low cutoff can self-oscillate, so trim Resonance if the output clips.

### Recipe 3: Build a polyphonic pad with unison detune

Create a wide pad using multiple voices and slight detuning.

1. Set Polyphony to 8 voices in the Voice section.
2. Enable Unison and set the voice count to 4.
3. Increase Detune until the voices spread audibly.
4. Add a slow attack on the Amp Envelope and hold a chord.

**Gotcha:** Unison multiplies CPU load per note, so reduce polyphony if playback stutters.

### Recipe 4: Save a custom preset to your user bank

Store a patch you want to reuse across projects.

1. Tweak the sound until it matches what you want.
2. Click the preset menu at the top of the plugin window.
3. Choose Save As and enter a name for the patch.
4. Select your User bank as the destination and confirm.

**Gotcha:** Factory bank presets are read-only, so save custom sounds to the User bank instead.

### Recipe 5: Map a hardware MIDI knob to Cutoff

Control the filter from a physical controller while you play.

1. Right-click the Cutoff knob and choose MIDI Learn.
2. Move the target knob on your MIDI controller.
3. Confirm the assignment when the plugin registers the CC number.
4. Play and turn the hardware knob to verify the cutoff follows.

**Gotcha:** If the CC is already used by your DAW, the assignment may conflict, so pick an unused controller number.

### Recipe 6: Freeze the track to reduce CPU during mixing

Keep the sound but cut the synth's processor cost in a busy session.

1. Finish editing the MIDI part and the patch.
2. Right-click the instrument track in your DAW.
3. Choose Freeze or Render in Place, depending on your DAW.
4. Disable the Bx Oberhausen plugin instance after rendering.

**Gotcha:** Freezing captures the current patch, so any later preset change requires unfreezing first.

## FAQ

### Does Bx Oberhausen support MPE or polyphonic aftertouch?

It responds to standard MIDI note and controller data. Check the plugin's MIDI settings panel for the modulation sources your controller sends before relying on per-note expression.

### Can I run multiple instances of Bx Oberhausen in one project?
​
Yes. Each instance loads its own patch and settings, but stacking many instances raises CPU use, so freeze finished parts.

### Where are user presets stored on Windows?

User presets are saved through the plugin's preset menu into its user bank, stored in the Brainworx plugin data folder under your user profile.

### Does Bx Oberhausen work as a standalone application?

It is a plugin only, so it needs a VST3, VST2, or AAX host such as a DAW to load and produce sound.

## Notes
​
Brainworx, bx_oberhausen, and Oberheim are trademarks of their respective owners. Bx Oberhausen is a Brainworx product; this page provides usage guidance for Windows users and is not an official Brainworx publication.

<!-- m:56544a5827 -->

