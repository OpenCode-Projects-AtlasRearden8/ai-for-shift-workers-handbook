# The Shift Worker's AI Handbook

A substantive beginner manual for shift workers in healthcare and service industries who want to use AI to manage fatigue, plan rest between shifts, automate shift notes, coordinate schedules with family, and handle last-minute changes.

Written in plain English, step by step — no coding required. Created by **Asdale Dynamics, LLC** (Dylan Asdale, registered nurse turned AI author, Indiana).

## What this is

- 6 Markdown guides in `docs/` covering fatigue management, shift notes/handoffs, family coordination, last-minute changes, quick start, and a full copy-paste prompt library.
- A static HTML site in `site/` you can open in any browser or host on GitHub Pages.
- All prompts are copy-paste ready. No coding. No paid tools required.

## Contents

- `docs/introduction.md` — Welcome and how to use this handbook
- `docs/quick-start.md` — Your first 30 minutes
- `docs/fatigue-rest.md` — Managing fatigue and planning rest between shifts
- `docs/shift-notes.md` — Automating shift notes and handoffs
- `docs/family-coordination.md` — Coordinating schedules with family
- `docs/last-minute-changes.md` — Handling last-minute schedule changes
- `docs/prompt-library.md` — Copy-paste prompt library (14 prompts)
- `site/index.html` — Static HTML version of the handbook

## Usage

### Option 1: Read the Markdown guides

Open any file in `docs/` with a text editor or Markdown viewer.

### Option 2: Open the static HTML site

Copy-paste commands:

```bash
# From the project root, open the site in your default browser
open site/index.html          # macOS
xdg-open site/index.html      # Linux
start site/index.html         # Windows
```

Or simply double-click `site/index.html` in your file explorer.

### Option 3: Serve locally with Python

Copy-paste commands:

```bash
# From the project root
python3 -m http.server 8000 --directory site
```

Then visit http://localhost:8000 in your browser.

### Option 4: Use the prompts

Open `docs/prompt-library.md`. Copy any prompt block (the code blocks starting with triple backticks) and paste it into ChatGPT, Claude, Gemini, or a local AI like Ollama. Replace the bracketed sections with your own schedule.

## Tools you need

- A phone or computer with internet access.
- Free AI account: ChatGPT (chat.openai.com), Claude (claude.ai), or Gemini (gemini.google.com).
- Optional local AI (private, no account): install Ollama (ollama.com), run `ollama pull mistral`, then `ollama run mistral`.

## Privacy and safety

- This handbook is educational only. It is not medical advice.
- Never paste patient names, birthdates, MRNs, room numbers, or identifying health information into any AI tool. Use placeholders like `[Patient A]`, `[Room X]`, `[MRN XXXX]`.
- For maximum privacy with work notes, use local AI via Ollama — data stays on your device.

## License

MIT License. Copyright (c) 2026 Asdale Dynamics, LLC.

## About Asdale Dynamics, LLC

Asdale Dynamics, LLC (Indiana, formed October 2026) is founded by Dylan Asdale, a registered nurse turned AI author. The LLC publishes beginner-friendly AI education, books, and practical tools — including The Massive AI Manual and the hub site dylanasdale.github.io — explaining AI "like a friend would": plain English, step by step, never condescending.
