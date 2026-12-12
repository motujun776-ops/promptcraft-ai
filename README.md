# PromptCraft AI

A lightweight, bilingual-ready prompt-building studio for image creators. This MVP runs entirely in the browser and requires no API key, account, backend, or build step.

## Features
- Turn a Chinese creative brief into a structured English image prompt.
- Configure visual style, aspect ratio, camera framing, and lighting.
- One-click example presets (blue satin gown, tatami room, snowy coast) that fill the brief and settings for you to tweak.
- Toggle reusable detail modifiers on and off with a clear selected state.
- Copy the result or download it as a `.txt` file.
- Responsive layout; works on desktop and mobile.
- No external dependencies and no network calls.

## Run locally
Open `index.html` in a modern browser. For a local server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Scope and limitations
This is a functional front-end MVP, not a generative AI service. Prompt assembly is deterministic and happens locally. It does not call an image-generation model or transmit user input to a server. A future version can add optional model connectors, prompt presets, saved projects, and multilingual exports.

## Project
- Name: PromptCraft AI
- Version: 0.2.0
- Type: Creative productivity / prompt engineering tool
