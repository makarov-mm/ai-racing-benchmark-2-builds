# AI Racing Benchmark · Round 2 Builds

Play five 3D racing games from the second round of the AI Racing Benchmark. Five AI models continued their own games from Round 1 using the same brief. In each game, you start fourth on a coastal circuit and race three computer-controlled opponents for two laps. A solo time trial is also available.

[Source code](https://github.com/makarov-mm/ai-racing-benchmark-2) · [Round 2 prompt](https://github.com/makarov-mm/ai-racing-benchmark-2/blob/main/Prompt.md) · [Benchmark results](https://github.com/makarov-mm/ai-racing-benchmark-2/blob/main/RESULTS.md)

## Download

| Game | Model | Windows x64 build | Open after extracting |
| --- | --- | --- | --- |
| Costa Sol | OpenAI GPT-6.3 Astra | [Astra.zip](./Astra.zip?raw=1) | `Astra\Astra.exe` |
| Halcyon Ridge | Anthropic Claude Fable 5.2 | [Fable.zip](./Fable.zip?raw=1) | `Fable\HalcyonRidge.exe` |
| Kromka | Anthropic Claude Opus 5.6 | [Opus.zip](./Opus.zip?raw=1) | `Opus\Kromka.exe` |
| Costa Veloce | Google Gemini Carbon | [Gemini.zip](./Gemini.zip?raw=1) | `Gemini\CostaVeloce.exe` |
| Solaris Corsa | Google Gemini Neon | [Neon.zip](./Neon.zip?raw=1) | `Neon\SolarisCorsa.exe` |

## How to play

1. Download a ZIP and extract it to a folder you can write to.
2. Open the extracted game folder and run the `.exe`. Keep the `shaders` folder beside it.
3. Use **WASD** to drive, **Space** for the handbrake, **C** to switch cameras, **R** to recover and **Esc** to pause.

The builds target **Windows 11 x64** and require a GPU and driver that support **Vulkan 1.3**. The shaders are included, so you can play without Visual Studio or the Vulkan SDK. The games use raster reflections when hardware ray tracing is unavailable.

To play solo, pass `--time-trial` to the game's executable. To force raster reflections, pass `--rt off`.

## Screenshots

| Costa Sol · Astra | Halcyon Ridge · Fable |
| :---: | :---: |
| [![Costa Sol on the cliff road](./screenshots/astra.jpg)](./screenshots/astra.jpg) | [![Halcyon Ridge on the opening straight](./screenshots/fable.jpg)](./screenshots/fable.jpg) |
| **Kromka · Opus** | **Costa Veloce · Carbon** |
| [![Kromka approaching the pack](./screenshots/opus.jpg)](./screenshots/opus.jpg) | [![Costa Veloce in the afternoon sun](./screenshots/carbon.jpg)](./screenshots/carbon.jpg) |
| **Solaris Corsa · Neon** | **All five games** |
| [![Solaris Corsa passing the grandstand](./screenshots/neon.jpg)](./screenshots/neon.jpg) | [![Round 2 comparison showing all five games side by side](./screenshots/racing-comparison.jpg)](./screenshots/racing-comparison.jpg) |

[MIT License](./LICENSE)
