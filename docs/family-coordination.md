# Coordinating Schedules with Family

Shift work makes family calendars feel impossible. Your partner works 9-5. You work nights. The kids have soccer at 4pm on Tuesday. This chapter shows you how to use AI to build a shared family schedule that actually works — without constant texting.

## The Problem

You work 7pm-7am three nights a week. Your partner leaves at 7:30am and gets home at 6pm. Your kids need dinner, baths, and bedtime. You're asleep when they wake up. Your partner doesn't know if you'll be home tomorrow because mandatory overtime might hit. Someone always feels left out or forgotten.

## The AI Solution

Use AI to design an **Availability Window system** — blocks of time when you're reliably available — instead of trying to sync exact minute-by-minute schedules.

### Prompt 8: Build your family availability windows

```
My work schedule:
- Mon: Off (sleep 8am-4pm, awake 4pm-11pm)
- Tue: Night shift 7pm-7am (sleep 9am-4pm)
- Wed: Day shift 7am-3pm (sleep 11pm-7am)
- Thu: Off (sleep 11pm-7am)
- Fri: Off
- Sat: Off
- Sun: Off

My partner works 9-5 Mon-Fri, leaves home 7:30am, returns 6pm.
Kids: ages 4 and 8. School 8:30am-3:00pm. Bedtime 7:30pm.
Partner drops kids at school 8:00am, picks up 3:00pm.

Generate a weekly "Family Availability Window" table showing:
1. Blocks when I AM available for family (awake, not working, not sleeping)
2. Blocks when I am NOT available (sleeping, working, commuting)
3. Blocks when partner is available (evenings, weekends)
4. Blocks when neither of us is available (kids need care, both busy)

Output as a simple table. Use morning/afternoon/evening/night labels. Output ONLY the table, no analysis.
```

**What you'll get:** A clear weekly map showing, for example, "Tuesday 4pm-7pm: Dad available (awake before night shift), Mom at work" and "Wednesday 7am-3pm: Mom available (Dad at day shift)."

### Prompt 9: Generate the weekly family text update

```
Using my availability windows from above, draft a short text message I can send my partner every Sunday night with next week's schedule. Include:
- Days I'm working nights (so they know I'll be asleep during days)
- Days I'm working days (so they know I'll be home evenings)
- Days I'm off (family time)
- Any known childcare gaps where neither of us is available

Keep it under 160 characters if possible. Friendly tone. Output ONLY the message text, no analysis.
```

### Prompt 10: Build a "what if" plan for last-minute changes

```
My partner and I need a pre-agreed plan for when I get mandatory overtime or a shift swap. Generate a simple decision tree:

IF [I get called in on my day off] THEN [who watches kids, what happens to dinner, how do we communicate]

IF [my shift gets cancelled] THEN [what do we do with the unexpected free time]

IF [I'm too tired after a night shift to drive kids to school] THEN [backup plan]

Output as IF/THEN bullet points, 3-5 items max. Output ONLY the list, no analysis.
```

## Putting It All Together

Create a shared family calendar (Google Calendar shared with your partner). Add:

1. **Recurring events** for your work shifts (color-code: red = night shift, blue = day shift, green = off)
2. **Availability blocks** from Prompt 8 output
3. **"Dad awake / Dad sleeping"** events so your partner knows when you're reachable

Share the AI-generated weekly text (Prompt 9) every Sunday night. Review the what-if plan (Prompt 10) once a month.

## Immediate Actions

1. **Tonight**: Paste Prompt 8 with your real schedule. Save the table.
2. **This Sunday**: Send Prompt 9 output to your partner.
3. **This month**: Review Prompt 10 with your partner so you both know the backup plan.