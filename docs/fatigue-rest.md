# Managing Fatigue and Planning Rest Between Shifts

Shift work destroys sleep hygiene if you don't have a system. This chapter gives you a repeatable method to use AI for fatigue management.

## The Problem

You work 12-hour night shifts (7pm-7am), three days a week. On your days off, you often get mandatory overtime. Your body has no predictable rhythm. You crash at 3pm on shift days, wake up at 5am unable to fall back asleep, and feel guilty when you sleep through your kids' soccer games.

## The AI Solution

Use AI to design a **Fatigue Recovery Plan** that's tied to your actual roster, not a generic "8 hours a night" ideal.

### Prompt 1: Generate your personal sleep-wake schedule

Copy this exact prompt and paste it into ChatGPT, Claude, or Gemini:

```
I am a shift worker. Here is my typical weekly roster:

- Mon: 7pm-7pm (12hr night shift)
- Tue: 7pm-7am (12hr night shift)  
- Wed: 7am-7pm (12hr day shift) - off
- Thu: 7pm-7am (12hr night shift) - off
- Fri: 7am-3pm (8hr day shift) - off
- Sat: Off
- Sun: Off

I have two kids (ages 4 and 8) and a partner who works 9-5 Mon-Fri. I often get mandatory overtime on my days off.

Using ONLY this roster, generate a personalized sleep-wake schedule for me that:
1. Prioritizes 7-9 hours of sleep across a 24hr period
2. Accounts for the "sleep inertia" period after night shifts (minimum 2hrs post-shift before driving/activities)
3. Blocks family time that my partner can plan around
4. Marks "do not schedule" windows for recovery sleep before/after night shifts
5. Suggests optimal caffeine timing (max 2 cups, before 2am after night shift)
6. Output in a simple table format I can paste into my phone calendar

Be specific with times. Do not give generic advice. Output ONLY the table, no analysis or extra text.
```

**What you'll get:** A table like:

| Day | Wake | Sleep | Notes |
|-----|------|-------|-------|
| Mon | 8am | 10pm | 2hr post-shift recovery before activities |
| Tue | 9am | 8pm | Block: family dinner 6-7pm |
| Wed | 8am | 11pm | Recovery sleep before night shift |
| ... | ... | ... | ... |

### Prompt 2: Calculate your "fatigue score" for each shift

```
Using my roster from the previous prompt, calculate a fatigue score for each shift from 1-10, where:
- 1 = easiest shift (day shift, 8hrs, regular hours)
- 10 = hardest shift (consecutive nights, 12hrs, mandatory overtime)

Factor in: shift length, time of day, consecutive days, commute time (1hr each way), days since last 24hr off, and whether it's a weekend (family pressure higher).

Output a table mapping each shift day to a fatigue score, followed by a one-sentence reason for the highest-score shift. Output ONLY the table + one sentence, no extra text.
```

### Prompt 3: Build a pre-shift readiness checklist

```
Based on my fatigue scores, generate a 3-minute pre-shift checklist I can run through on my phone before clocking in. Include:
1. Hours of continuous wakefulness
2. Last sleep block duration
3. Caffeine status (yes/no, last cup time)
4. "Am I fit to drive?" yes/no with brief reasoning
5. One critical thing I need to remember today (hand-off, task, family need)

Keep it to 5 bullet points max. Output ONLY the bullet list, no surrounding text.
```

## Putting It All Together: Your Weekly Fatigue Plan

At the start of each week (Sunday evening), run this composite prompt:

```
Here is my weekly roster and the prompts I've already used:
[paste your roster and any previous AI output]

Generate a single-page "Weekly Fatigue Plan" that shows:
- Each day with wake time, sleep time, and fatigue score 1-10
- Pre-shift checklist for each shift
- Family availability blocks (when I'm reliably home/available)
- One "attention flag" per day (e.g., "Tue: mandatory overtime possible, expect 12hr")

Format as markdown table. Output ONLY the table, no analysis.
```

Run this once, print it, tape it to your fridge. Update it each Sunday.

## Immediate Actions

1. **Tonight**: Paste Prompt 1 into your AI of choice with your actual roster. Save the output.
2. **This weekend**: Paste Prompt 3 and print the result.
3. **Monday morning**: Run through the pre-shift checklist before clocking in. Note what's accurate, what's wrong, and adapt the prompts next week.