# 3D Composer Studio — Gemini Helium

Real-time, voice-controlled music studio and 3D audio-reactive visualizer powered by **Tone.js**, **Three.js**, and the **Gemini Helium API** (`gemini-helium`).

## Features
- **Blank-Slate Start**: Opens clean and quiet at `120 BPM` so you can build *any* genre or mood from scratch — via voice, humming, typing, or one-tap optional starters (**Lo-Fi Chill**, **Ambient**, **Neo-Soul**, **House**, **Funk / Disco**). Tap **Reset** anytime to clear back to blank (previous states stay in **History**).
- **Dynamic 3D Visualizer** (Three.js): Calm twilight indigo palette by default that shifts colors and energy automatically to match whatever style you create.
- **Real Sampled Instruments** (Tone.js + FluidR3 GM + Oramics LM-2 / TR-909 / TR-505): Grand piano, electric piano (Rhodes), Wurlitzer, Hammond B3 rotary organ (contextual **Leslie** fast/slow control appears when an organ is selected), string ensemble, brass section, clavinet, vibraphone, marimba, muted guitar, tenor sax, trumpet, slap/finger/pick/upright bass, and studio/electronic drum kits with percussion.
- **`// REALTIME_JSON_STREAM` Overlay**: Live syntax-highlighted event log showing voice prompts, intents, and note telemetry.
- **Voice / Hum Control**: Hold or tap **Listen** (`M` on desktop) to record audio and send it directly to `gemini-helium` via the Interactions API (with local pitch detection and starter-style preview when no API key is set).
- **Phone-Ready PWA**: Installable Home Screen app (`manifest.webmanifest`, `sw.js`, icons, safe-area insets, Wake Lock while playing).

## Setup
1. Open the deployed HTTPS URL (on desktop or phone): `https://whosyounc.github.io/helium-disco/`
2. Tap **API Key** (key icon) and paste your Google AI Studio Gemini API key from `https://aistudio.google.com/apikey`. The key is saved strictly in your browser's `localStorage`.
3. Hold or tap **Listen** (`M`) to speak, hum, or beatbox — or pick a starter style along the top.
