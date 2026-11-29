# Bity — Lity Companion

A small client-side companion mod for Minecraft Java 1.20.1 (Forge 47.4.10).

- Mod id: `bity`
- Companion: `Lity`
- Java: 17
- Required library: GeckoLib Forge 1.20.1 (4.4.9)

## Build

Every push to `main` assembles the source archive and builds the mod with GitHub Actions. When the workflow succeeds, download the **Bity-Forge-1.20.1** artifact from the Actions run. The source zip is uploaded as **Bity-Source**.

The source tree is stored in the `Bity-project.tar.gz.b64.*` text chunks so it can be committed without binary Git blobs. The workflow verifies and extracts the archive before running Gradle.

## Features in this initial implementation

- Forge Mods config screen: AI Settings and Text to speech.
- Providers: Groq, OpenAI, Gemini, OpenRouter and 9Router; editable model ID and local API-key configuration.
- Animated cardboard-box-to-orange-orb Lity companion, built with GeckoLib.
- Box knocks and the three-line callout loop; local TTS presets Daniel, Apro and Yanto (requires eSpeak NG or eSpeak installed on the client).
- Mood meter and mood-dependent expression.
- Sneak + right-click stores Lity in a Lity Orb; use the orb to summon Lity again.
- Single-player chat integration; multiplayer chat uses `@lity your message`.
- Current player coordinates, dimension and biome; bounded nearby ore and structure searches over already-loaded chunks only.
- Direct single-player item drops for supported non-restricted vanilla items (maximum 64).

## Important limitations

This is an initial source build and still requires in-game testing. Lity does not search unloaded chunks or the entire world seed. TTS profiles are synthetic voice presets rather than recordings and rely on a local speech executable. AI requests require the player's own provider API key and internet access. API keys are stored in the local Forge config file; never publish or share it.

Install GeckoLib 4.4.9 for Forge 1.20.1 alongside Bity.
