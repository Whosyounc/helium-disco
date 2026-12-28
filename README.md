# 3D Composer Studio — Gemini Helium (Disco Edition)

Real-time, voice-controlled music synthesizer and 3D perspective disco tunnel visualizer powered by **Tone.js**, **Three.js**, and the **Gemini Helium API** (`gemini-helium`).

## Features
- **3D Disco Perspective Tunnel** (Three.js): Magenta-to-violet gradient sky dome, glowing cyan perspective runway, radar HUD rings, and flying chord/melody/bass/arp ribbons.
- **Real Sampled Instruments** (Tone.js + FluidR3 GM + Oramics LinnDrum LM-2 / TR-909 / TR-505): Electric piano (Rhodes), Wurlitzer, rotary Hammond B3 organ with dual-speed **Leslie** speaker DSP, slap bass, finger/pick/upright bass, disco strings, brass, muted funk guitar, vibraphone, tenor sax, and acoustic disco drums with tambourine.
- **`// REALTIME_JSON_STREAM` Overlay**: Live syntax-highlighted VJ console showing `voice.prompt` intents and blue-dot `.transcribe_notes` events (`dur`, `beat`, `hz`, `note`).
- **Voice / Hum Control**: Hold or tap **Listen** (`M` on desktop) to record 16 kHz mono WAV audio and send it directly to `gemini-helium` via the Interactions API (with local pitch-detection fallback when no API key is set).
- **Phone-Ready PWA**: Installable Home Screen app (`manifest.webmanifest`, `sw.js`, icons, safe-area insets, Wake Lock while playing).

## Setup
1. Open the deployed HTTPS URL (on desktop or phone).
2. Tap **API Key** (key icon) and paste your Google AI Studio Gemini API key from `https://aistudio.google.com/apikey`. The key is saved strictly in your browser's `localStorage`.
3. Tap **Play** (or `Space`), then hold or tap **Listen** (`M`) to speak, hum, or beatbox.

## Deploy to Netlify
- **Build command:** *(leave blank)*
- **Publish directory:** `.`
