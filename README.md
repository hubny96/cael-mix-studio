# Cael Mix Studio

A mobile-friendly web prototype for mixing local audio files you own or are licensed to use.

## Features
- Two local audio decks with play/stop
- Deck volume and equal-power crossfader
- Shared 3-band EQ and master volume
- Responsive layout and installable PWA foundation

## Run it
Open the GitHub Pages URL over HTTPS on your iPhone, then use Safari Share → Add to Home Screen. Load audio files from Files.

## Limitations
This is an early prototype, not a finished professional DJ system. BPM is a display control only; beat detection/sync, pitch shifting, cue points, loops, waveform analysis, recording, and performance effects are not implemented. Apple Music connection is not enabled. Protected Apple Music streams cannot simply be routed through this custom audio mixer; MusicKit support must follow Apple's authorization and playback rules and requires secure developer-token configuration.

## Hosting
Static files are served from the repository root. GitHub Pages can host the web edition. Native iOS distribution and Apple MusicKit require separate Apple developer setup.
