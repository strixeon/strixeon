<p align="center">
  <img src="./assets/header-banner.svg" width="100%" alt="STRIXEON: Applied Mobile AI &amp; Privacy-First Software Studio">
</p>

<p align="center">
  <a href="https://strixeon.com"><img src="https://img.shields.io/badge/STUDIO-strixeon.com-F4F4F5?style=for-the-badge&labelColor=18181B" alt="Studio: strixeon.com"></a>
  <a href="https://ingestas.app"><img src="https://img.shields.io/badge/01-ingestas.app-A1A1AA?style=for-the-badge&labelColor=18181B" alt="Product 01: ingestas.app"></a>
  <a href="https://synapsequit.app"><img src="https://img.shields.io/badge/02-synapsequit.app-71717A?style=for-the-badge&labelColor=18181B" alt="Product 02: synapsequit.app"></a>
</p>

<p align="center">
  Strixeon builds small, exact mobile apps that use AI where it removes work,<br>and keep your data on your phone.
</p>

---

## Studio telemetry

| Signal | Reading |
| :--- | :--- |
| **Active products** | [Ingestas](https://ingestas.app) · [SynapseQuit](https://synapsequit.app) |
| **In stealth** | Project 03 |
| **Supported locales** | `45 languages` |
| **Audio capture** | `48.0 kHz` |
| **Inference engine** | `Groq` |
| **Privacy model** | `Zero-account, local-first storage` |
| **Platforms** | iOS · Android |

---

## 01 // Ingestas

**Voice-first macro and protein tracking.** Hold one button, say what you ate, and get protein, calories, carbs, fat and fiber. → [ingestas.app](https://ingestas.app)

```mermaid
graph LR
    A["48.0 kHz<br/>Acoustic Capture"] --> B["Edge Relay"]
    B --> C["Groq Low-Latency<br/>Inference"]
    C --> D["Macro & Fiber<br/>Parser"]
    D --> E["On-Device<br/>Local Storage"]

    classDef steel fill:#18181B,stroke:#71717A,color:#F4F4F5
    classDef silver fill:#F4F4F5,stroke:#71717A,color:#18181B
    class A,B,C,D steel
    class E silver
```

<details>
<summary><b>Meal corrections in plain language</b></summary>
<br>

Say or type what changed, and the meal is worked out again. There is no form to reopen.

```text
YOU   Two eggs, two slices of toast and a black coffee
APP   Logged · 18 g protein · 295 kcal · 28 g carbs · 11 g fat

YOU   Actually, it was three eggs
APP   Meal recalculated
```

Each food keeps its own weight, protein and calories, so you can see where a total came from.

</details>

<details>
<summary><b>iPhone Duo dual-screen support</b></summary>
<br>

Unfold the phone and your day sits beside your meals: totals on one side, the log on the other.

</details>

<details>
<summary><b>Five physical finishes</b></summary>
<br>

Two are included. Three are earned by hitting your protein target several days in a row.

| Finish | Unlock |
| :--- | :--- |
| **Studio Silver** | Included |
| **Stealth Titanium** | Included |
| **Cobalt Night** | 3-day streak |
| **Brushed Steel** | 7-day streak |
| **Crimson Spec** | 14-day streak |

</details>

<details>
<summary><b>What leaves the phone</b></summary>
<br>

Your meal log lives on your device. To read a new meal, the app sends the recording or text, along with today's food context, through our relay to Groq. The relay does not save the recording. Cloud backup is optional and off by default. Full detail: [privacy policy](https://ingestas.app/privacy).

</details>

<sub>Nutrition values are estimates, not medical advice.</sub>

---

## 02 // SynapseQuit

**Behavioral reset and late-night companion.** One tap when an urge hits, and a calm plan for the hours that are hardest. → [synapsequit.app](https://synapsequit.app)

```mermaid
graph LR
    A["Urge hits"] --> B["One tap"]
    B --> C["Box Breathing<br/>up to 5 min"]
    C --> D["Grounding Steps<br/>+ Your Reason"]
    D --> E["Progress saved<br/>On Device"]
    D -. optional .-> F["AI Coach"]

    classDef steel fill:#18181B,stroke:#71717A,color:#F4F4F5
    classDef silver fill:#F4F4F5,stroke:#71717A,color:#18181B
    class A,B,C,D,F steel
    class E silver
```

<details>
<summary><b>5-minute instant reset</b></summary>
<br>

Box breathing starts right away, with your own reason on screen. Choose 1, 2, 3 or 5 minutes, then pick a next step.

</details>

<details>
<summary><b>Ambient soundscapes</b></summary>
<br>

`Rain` · `Waves` · `Brown Noise`

</details>

<details>
<summary><b>Stealth lock-screen check-ins</b></summary>
<br>

Reminders are scheduled on the device around your hardest window. Lock-screen notifications never name the habit.

</details>

<details>
<summary><b>AI coach</b></summary>
<br>

Optional, and it asks before anything is sent. Messages go through our server to Groq to write a reply, with zero data retention turned on. The coach is an AI, not a therapist.

</details>

<details>
<summary><b>Zero-account local storage</b></summary>
<br>

Choose "Continue on this device" and start. Answers, streaks and check-ins stay on the phone unless you turn on optional backup. No ads, tracking or analytics. Full detail: [privacy policy](https://synapsequit.app/privacy).

</details>

<details>
<summary><b>45-language localization</b></summary>
<br>

English · Español · Français · Deutsch · Português · Italiano · Türkçe · Русский · العربية · עברית · हिन्दी · ไทย · 日本語 · 한국어 · 中文 · and 30 more

</details>

<sub>For self-improvement and educational purposes only. Not medical advice.</sub>

---

## 03 // Project 03

```text
┌──────────────────────────────────────────────────────┐
│  $ strixeon status --project 03                      │
│                                                      │
│  NAME            [REDACTED // IN STEALTH]            │
│  STATUS          ACTIVE R&D                          │
│  TARGET LAUNCH   2027                                │
└──────────────────────────────────────────────────────┘
```

---

## Core engineering principles

| Principle | In practice |
| :--- | :--- |
| **Local-First Privacy** | The phone holds the record. Network calls exist to answer a request, and backup is a choice. |
| **Sub-Second Inference** | The latency target we design for: short pipelines, small payloads, and fast models on Groq. |
| **Tactile Industrial Design** | Interfaces built like instruments, with one primary control, clear readouts and finishes that feel like materials. |

## Shipping dispatch

**Dec 2026**
- Launched the [ingestas.app](https://ingestas.app) and [synapsequit.app](https://synapsequit.app) websites
- SynapseQuit: moved the AI coach to Groq with zero data retention
- SynapseQuit: added optional account backup
- Opened this studio profile

**Nov 2026**
- Continued development of Ingestas and SynapseQuit

---

<p align="center">
  <a href="mailto:hello@strixeon.com"><b>hello@strixeon.com</b></a><br>
  <sub>© 2026 Strixeon</sub>
</p>
