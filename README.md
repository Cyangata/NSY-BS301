# NSY BS301 Easy Effects Preset

This repository contains a custom audio equalization and limiting preset for the **NSY BS301** compact desktop speakers, designed for use with **Easy Effects** on Linux.

## Overview

The NSY BS301 are compact 2.0 desktop speakers with 3-inch drivers. Out of the box, small enclosures like these can lack low-end punch, sound slightly boxy in the lower midrange, or push vocals into the background. 

This preset uses a lightweight, two-plugin chain to improve clarity, presence, and bass weight without causing distortion or clipping at higher volumes:

1. **Equalizer:** Shapes the frequency response by cutting unusable sub-bass frequencies below 55 Hz, adding warmth and punch to the upper bass, reducing lower-midrange boxiness, and lifting vocal presence and treble clarity.
2. **Limiter:** Acts as a transparent safety ceiling at -1.0 dB to prevent digital clipping and protect the drivers during sudden volume spikes.

## Installation and Usage

1. Download or clone this repository to your computer.
2. Open **Easy Effects** and make sure you are on the **Output** tab.
3. Click the **Presets** button in the bottom-left corner of the window.
4. Click **Import** and select the `.json` preset file from this repository.
5. Click **Load** next to the imported preset to apply it to your audio output.

## Customization

Feel free to adjust the equalizer bands to match your room acoustics or personal preference. If you make changes and want to keep them, open the **Presets** menu and click the save icon next to the active preset.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.