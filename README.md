<img src="./assets/header-banner.svg" width="100%" alt="Strixeon" />

<p align="center">
  <a href="https://strixeon.pages.dev">Website</a> · <a href="https://github.com/strixeon/kinetix">Kinetix on GitHub</a> · <a href="mailto:slv.scelta@gmail.com">slv.scelta@gmail.com</a>
</p>

<br>

Strixeon builds local-first AI. Our product is [**Kinetix**](https://github.com/strixeon/kinetix), an open-source engine that turns speech and vocal stress into tasks, deadlines and ready-to-send drafts, on your own computer.

| Kinetix | Spec |
| :--- | :--- |
| **Runs on** | Your own Mac, about 8 GB of free memory |
| **Models** | Whisper small.en for speech · Gemma 4 through Ollama for sorting |
| **Accounts and API keys** | 0 |
| **Saved recordings** | 0 |
| **Language** | English |
| **License** | MIT |

<br>

## How it works

```mermaid
graph LR
    A["Mic / 30s<br/>RAM loop"] --> B["Whisper +<br/>acoustic stress"]
    B --> C["Gemma 4<br/>locked to a schema"]
    C --> D["Validation<br/>and dates"]
    D --> E["Action deck"]
```

- **It hears how you say it.** Kinetix measures each word's loudness, pitch and length against the rest of the sentence. Lean on a word and its task moves up.
- **Memory without surveillance.** Rewind keeps the last 30 seconds of sound in memory, in a loop that overwrites itself. It is never written to disk.
- **Deterministic guardrails.** Gemma 4 fills in a strict JSON schema. Ordinary code then checks the reply, works out the dates and settles which city you meant.

<br>

## Measured, not promised

On an Apple M5 with 16 GB of memory and the model already loaded:

| | |
| :--- | :--- |
| **~0.5s** | Speech to text, for a short request |
| **0.8–1.6s** | First card, from text. About 3s after you stop talking |
| **95%** | City names heard correctly, 801 of 840 across 420 cities |

City names were tested with two synthetic voices. Real people haven't been measured yet. [Full method and numbers](https://github.com/strixeon/kinetix#performance)

<br>

## What goes online

Only live lookups, such as flights or weather, and only when you ask for one. If neither Whisper nor Gemma can transcribe, your browser's own speech recognition steps in and may send your voice to its maker. The status bar says so when that happens.

<br>

## Run it

You need [Node 22](https://nodejs.org), [Ollama](https://ollama.com) and [Homebrew](https://brew.sh).

```bash
brew install whisper-cpp ffmpeg
curl -L --create-dirs -o ~/.whisper/ggml-small.en.bin \
  https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-small.en.bin
ollama pull gemma4:12b
git clone https://github.com/strixeon/kinetix
cd kinetix && npm start
```

Then open `localhost:3305` and allow the microphone.

<br>

## Founder

**Salvatore Scelta**<br>
Founder, Lead Developer & CEO — Strixeon · Miami, FL

Building on-device AI that turns voice into action. Currently developing [Kinetix](https://github.com/strixeon/kinetix).

- **Website:** [strixeon.pages.dev](https://strixeon.pages.dev)
- **Contact:** [slv.scelta@gmail.com](mailto:slv.scelta@gmail.com)
