# Bity — Lity Companion

Minecraft Java 1.20.1 / Forge 47.4.10 / Java 17. Requires GeckoLib Forge 1.20.1 (4.4.9).

## Version 1.0.1

- Reworked the orb geometry into seven symmetric horizontal slices, with a front expression tile mapped on both viewing sides.
- Rebuilt the cardboard box as a complete cube with dedicated UV tiles for all six faces.
- Rebuilt orb and box textures as opaque RGB images (no alpha channel or transparency chunk).
- Increased Lity's entity bounds to reduce renderer culling/clipping.
- Replaced local eSpeak with Groq Orpheus text-to-speech.
- Text to speech has a separate Provider row (Groq only) and a separate, masked Groq TTS API Key field. The AI chat key is independent.
- Voice presets: Daniel (Groq Daniel), Apro (Groq Austin), and Yanto (Groq Troy).

## Groq TTS

Bity uses `POST https://api.groq.com/openai/v1/audio/speech` with model `canopylabs/orpheus-v1-english` and WAV output. The speech API key is entered in **Mods > Bity > Config > Text to speech** and saved separately from the AI chat key. Daniel, Austin, and Troy are Groq's documented voice IDs. Apro and Yanto are Bity's display names for the Austin and Troy voice presets.

The Orpheus English model is documented for English output and accepts at most 200 characters per request. Bity splits longer strings into shorter requests. Indonesian speech may sound accented or be pronounced imperfectly; test it in-game before relying on spoken responses. Usage is subject to Groq account access, rate limits, and pricing.

API keys are stored locally in the Forge config file as plain configuration values. The in-game field is masked, but the config file itself is not encrypted. Never publish or share it.

## Install

1. Install Forge 1.20.1 and GeckoLib 4.4.9 for Forge 1.20.1.
2. Put `bity-1.0.1.jar` into the Forge `mods` folder.
3. Open **Mods > Bity > Config** and enter separate AI and TTS API keys.

## Build and validation

GitHub Actions rebuilds the source, applies the Bity 1.0.1 overlay, checks geometry/UV bounds and opaque RGB textures, compiles with Java 17 / Gradle 8.1.1, verifies the JAR, and publishes the JAR and source snapshot as workflow artifacts.

A successful build verifies compilation and packaged assets, not the appearance inside the running game. In-game testing is still required.

## World scan limits

World awareness searches only chunks already loaded by the client and never force-loads chunks. Item grants remain single-player only and restricted by the mod's item allowlist/denylist.
