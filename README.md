# Auriren — Adaptive Living for Every Ability

Auriren is an AI-powered inclusive home assistance ecosystem designed to help people with sensory, mobility, and cognitive challenges live independently, safely, and confidently at home.

This repository contains the early dashboard prototypes — pure HTML/CSS/JS, no build step required.

## Prototypes

| File | Audience | Description |
|---|---|---|
| `index.html` | All users (overview) | Main Auriren dashboard. KPIs, sub-product modules (Sense, Pulse, Glide, Remind), schedule, alerts, AI suggestion, marketplace, daily assist. |
| `sense.html` | Blind / low-vision users | Aura Sense dashboard. Voice-first, high-contrast, Web Speech API text-to-speech + recognition, full keyboard navigation, ARIA live regions, large touch targets. |

## Run locally

No dependencies. Open either file directly in a modern browser:

```bash
open index.html
open sense.html
```

Or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

For the voice-recognition microphone in `sense.html`, use Chrome or Safari and allow microphone access when prompted.

## Aura Sense — accessibility features

- **Auto-narrate on load** via the Web Speech API (`speechSynthesis`).
- **Voice command microphone** (`SpeechRecognition`) understands *read*, *schedule*, *alerts*, *time*, *emergency*.
- **Keyboard shortcuts**: `Space` next item, `R` read screen, `S` stop, `M` mic, `1–7` jump to section, `0` emergency, `H` help.
- **ARIA live region** (`role="status"`, `aria-live="polite"`) for external screen readers.
- **Semantic landmarks**: `<header role="banner">`, `<main>`, `<section aria-labelledby>`, skip link.
- **Visual hierarchy**: single-column layout, 20px base font, ≥56px touch targets, 4px focus rings, maximum-contrast palette.
- **Toggles**: larger text, light mode (black-on-white), speech-rate up/down.
- **Respects `prefers-reduced-motion`**.

## Product ecosystem (per PRD)

- **Aura Rhythm** — core AI routine + scheduling layer
- **Aura Sense** — blind / visually impaired users
- **Aura Pulse** — deaf / hard-of-hearing users
- **Aura Glide** — mobility-challenged users
- **Aura Remind** — cognitive / memory support
- **Auriren Marketplace** — accessibility hardware + installer matching
- **Auriren Daily Assist** — wellbeing check-ins, voice companion, telehealth

## Status

Prototype. UI only — no live data, no backend, no auth.

## License

MIT — see `LICENSE`.
