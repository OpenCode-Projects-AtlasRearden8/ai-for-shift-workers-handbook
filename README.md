# The Shift Worker's AI Handbook

A friendly, plain-English beginner manual for shift workers in healthcare and service industries who want to use AI to manage fatigue, plan rest between shifts, automate shift notes, coordinate schedules with family, and handle last-minute changes — no coding required.

Written "like a friend would": clear, warm, step by step, never condescending. Created by **Asdale Dynamics, LLC** (Dylan Asdale, registered nurse turned AI author, Indiana).

---

## What this is

This handbook is for anyone working rotating, night, or irregular shifts — nurses, CNAs, respiratory therapists, EMTs, restaurant workers, retail staff, warehouse workers, and more. It shows you how to use free AI tools (ChatGPT, Claude, Gemini, or a local model like Ollama) to:

- Build a sleep-wake schedule tied to your *actual* roster
- Create clean, structured shift handoffs so nothing falls through the cracks
- Coordinate with your family using availability windows that actually work
- Handle mandatory overtime, shift swaps, and sick calls without panic

Everything is copy-paste ready. No coding. No paid tools required. Local-first by default.

---

## What's inside

| Guide | What it covers |
|-------|---------------|
| `docs/introduction.md` | Welcome and how to use this handbook |
| `docs/quick-start.md` | Your first 30 minutes — pick a tool, run your first two prompts |
| `docs/fatigue-rest.md` | Managing fatigue and planning rest between shifts |
| `docs/shift-notes.md` | Automating shift notes and handoffs (education only, never medical advice) |
| `docs/family-coordination.md` | Coordinating schedules with family |
| `docs/last-minute-changes.md` | Handling last-minute schedule changes |
| `docs/prompt-library.md` | All 14 copy-paste prompts in one place |
| `site/index.html` | Static HTML version — open in any browser |

---

## Usage

### Option 1: Read the Markdown guides

Open any file in `docs/` with a text editor or Markdown viewer. Start with `docs/quick-start.md`.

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

Open `docs/prompt-library.md`. Copy any prompt block and paste it into ChatGPT, Claude, Gemini, or a local AI like Ollama. Replace the bracketed sections with your own schedule.

---

## Your first 30 minutes (the short version)

1. **Pick an AI tool** — ChatGPT, Claude, Gemini (free) or Ollama (local, most private).
2. **Run Prompt 1** — paste your roster, get a sleep-wake schedule.
3. **Run Prompt 8** — paste your schedule and family info, get availability windows.
4. **Send your partner the Sunday text** — use Prompt 9 output.

Full details: `docs/quick-start.md`.

---

## Tools you need

- A phone or computer with internet access.
- Free AI account: [ChatGPT](https://chat.openai.com), [Claude](https://claude.ai), or [Gemini](https://gemini.google.com).
- Optional local AI (private, no account): install [Ollama](https://ollama.com), run `ollama pull mistral`, then `ollama run mistral`.

---

## Privacy and safety

- This handbook is educational only. It is **not medical advice**. If you have a health condition affecting your sleep or shift work, consult a qualified healthcare professional.
- Never paste patient names, birthdates, MRNs, room numbers, or identifying health information into any AI tool. Use placeholders like `[Patient A]`, `[Room X]`, `[MRN XXXX]`.
- For maximum privacy with work notes, use local AI via Ollama — data stays on your device.

---

## License

MIT License. Copyright (c) 2026 Asdale Dynamics, LLC.

---

## About Asdale Dynamics, LLC

Asdale Dynamics, LLC (Indiana, formed October 2026) is founded by Dylan Asdale, a registered nurse turned AI author. The LLC publishes beginner-friendly AI education, books, and practical tools — including *The Massive AI Manual* and the hub site dylanasdale.github.io — explaining AI "like a friend would": plain English, step by step, never condescending.
