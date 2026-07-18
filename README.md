# 🏟️ PitchLink

**Understand every gate, every sign, every second — in your language.**

Built for **Hack2Skill PromptWars — Challenge 4: Smart Stadiums & Tournament Operations**, targeting the FIFA World Cup 2026.

🔗 **Live demo:** https://siddhiraut811.github.io/PitchLink/

---

## The problem

At a stadium hosting 80,000+ fans from around the world, three things go wrong constantly:

- **Language barriers** — international fans can't read local signage or communicate with staff, especially in an emergency
- **No real-time crowd visibility** — organizers don't know a gate or exit is overcrowded until it's already a safety risk
- **Slow help** — when something *is* wrong, fans have no fast way to reach a coordinator who understands them

PitchLink is a GenAI-enabled companion that solves all three, for fans, volunteers, and organizers alike.

## What it does

### 🌐 Translate (Gate A)
Point at any stadium sign — gate numbers, exits, first aid points, restroom directions — and get it translated instantly into your language, with a plain-language explanation of what it actually means for you right now. Every translation can also be **read aloud**, so you don't even need to read a screen.

### 🆘 Get Help
One tap shares your location and language with the **nearest coordinator** — no typing, no searching for someone who speaks your language. Includes a live, editable **coordinator directory** with names, roles, and one-tap call buttons.

### 🗺️ Find Your Way (Gate C)
A live stadium map showing **crowd density by zone**, color-coded from calm to critical, powered by simulated thermal + acoustic + motion sensors. PitchLink always surfaces the least-crowded gate so fans and staff can route around congestion before it becomes dangerous.

## Tech stack

- **Frontend:** HTML, CSS, vanilla JavaScript (fully self-contained, no build step)
- **Voice:** Web Speech API (`SpeechSynthesis`) for multilingual audio playback
- **Design system:** Custom stadium-inspired palette (turf green + floodlight amber), Fraunces + Inter + IBM Plex Mono typefaces
- **Hosting:** GitHub Pages

## Why this approach

Built specifically to demo cleanly end-to-end: login → scan a sign → hear the translation → get help → check crowd density — all working live, with no external API keys or backend required to run the demo.

## Roadmap (post-hackathon)

- Real camera OCR (on-device or vision model) instead of pre-set sample signs
- Live GenAI translation via the Anthropic API (currently simulated for demo reliability)
- Real sensor integration (ultrasonic, thermal, motion) replacing simulated crowd data
- Persistent coordinator directory shared across devices

## Team

Siddhi Raut Dattatray — [@siddhiraut811](https://github.com/siddhiraut811)

