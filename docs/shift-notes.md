# Automating Shift Notes and Handoffs

Clear handoffs save lives. Messy handoffs cause errors. This chapter teaches you to use AI to create consistent, professional shift notes that you can copy-paste into your patient-care system, hospital EMR notes, or shift-log text.

## The Problem

You finish a 12-hour ICU shift exhausted. You need to hand off to the night nurse. You text them patient vitals, pending labs, "Mr. Jones in Room 312 — check blood sugar at 2am," but you forget to mention he's on isolation precautions because you're too tired to write it clearly. Or you work in retail and need to leave the closing manager a note about the broken register and the restock delivery arriving at 6am — you scribble it on a sticky note that gets lost.

## The AI Solution

Use AI to structure your notes so nothing falls through the cracks. Never include patient names, room numbers, medical record numbers, or any identifying health information in AI prompts (HIPAA/privacy best practice — see below).

### Prompt 4: Nurse shift handoff template (education only)

```
Create a structured shift handoff template for a 12-hour ICU night shift handoff between day nurse and night nurse. Include sections for:
- Patient census/acuity summary
- Code status
- Active drips/infusions (generic, no patient names)
- Pending procedures/tests
- Isolation precautions flags
- Family updates needed
- Tasks for next shift

Use checkboxes [ ] for action items. Keep language plain. Output ONLY the template, no analysis.
```

**Never paste real patient data into AI.** Use placeholders like `[Patient A]`, `[Room X]`, `[MRN XXXX]`. This keeps you HIPAA-compliant.

### Prompt 5: Turn your rough notes into a handoff

```
I worked a 12-hour shift. Here are my rough notes in plain, messy language:

Rough notes:
- Ms Johnson stable overnight vitals ok
- Mr Smith needs wound check at 0600
- pain meds due at 0400 for room 12
- family called about discharge date
- drain output 50ml last shift
- stat lab from early this morning came back pending still

Turn these into a structured handoff using this format:
[Patient identifier placeholder] | [Status] | [Tasks due] | [Flags/follow-up]

Do NOT invent patient names, room numbers, or medical details. Use [Patient A], [Patient B] placeholders for any names I mentioned. Output ONLY the table, no analysis.
```

### Prompt 6: Service/retail shift handoff template

```
Create a shift handoff template for a closing retail associate to hand off to the opening manager. Include sections for:
- Register status / cash drawer
- Restock items arrived vs pending
- Customer complaints/holds
- Equipment issues (broken scanner, register down)
- Staffing notes
- Open/close checklist items

Use checkboxes [ ] for action items. Output ONLY the template, no analysis.
```

### Prompt 7: Automate "what happened today" summary for family

```
I'm exhausted after a 12-hour shift and need to send my partner a 2-sentence summary of my day. Write a template I can fill in quickly:

"Hi [name], [one sentence about shift length/type]. [one sentence about how I'm feeling / what I need]. I'll be home around [time]. Love you."

Output ONLY the template with bracketed placeholders, no extra text.
```

## Privacy Rules for AI Shift Notes

- **Never** paste patient names, birthdates, MRNs, room numbers, or exact diagnosis details into any AI tool.
- **Never** paste your employer's confidential schedules, patient lists, or internal documents.
- Use placeholders: `[Patient A]`, `[Room X]`, `[MRN XXXX]`.
- If using local AI via Ollama, data stays on your device — safest option for sensitive work notes.

## Putting It All Together

Create a "Shift Notes" folder on your phone (Notes app, Google Keep, or Obsidian). Keep these three templates handy:

1. **Pre-shift** — what you need from the previous shift (Prompt 5 output)
2. **During-shift** — running list of tasks as they come up (your own messy notes)
3. **Post-shift handoff** — clean table from Prompt 4/5 that you show the next nurse

At the end of each shift, spend 5 minutes converting your messy notes into the structured template. You'll thank yourself at 3am when you're tired and someone asks, "What about Mr. Smith's wound check?"

## Immediate Actions

1. **Today**: Copy Prompt 4 into your AI and save the handoff template to your phone notes.
2. **Next shift**: Use Prompt 5 format to convert your end-of-shift notes into a clean handoff.
3. **This week**: Try Prompt 7 with your partner and see if it reduces end-of-day stress.