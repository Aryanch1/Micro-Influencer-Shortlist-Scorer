---
name: Micro Influencer Shortlist Scorer
description: "Scores micro-influencer candidates for a campaign on audience fit, engagement quality, brand safety, and cost per expected view."
author: Aryanmouli Cherupalli
---

# Micro Influencer Shortlist Scorer

Author: Aryanmouli Cherupalli

Theme: AI Answer Brand Visibility and Influencer Campaign Agents

Scores micro-influencer candidates for a campaign on audience fit, engagement quality, brand safety, and cost per expected view.

## How to trigger this skill

**Command style**

- `/micro-influencer-shortlist-scorer`
- `/micro-influencer-shortlist-scorer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Micro Influencer Shortlist Scorer for this"
- "Scores micro-influencer candidates for a campaign on audience fit, engagement quality, brand safety, and cost per expected view."
- "Run /micro-influencer-shortlist-scorer on my details"

**Help style** - hear what this skill does without running it:

- `/micro-influencer-shortlist-scorer help`
- "What does /micro-influencer-shortlist-scorer do?"
- "Explain the Micro Influencer Shortlist Scorer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. candidate creators with stats
2. campaign goal and budget
3. brand safety exclusions

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Score fit, engagement quality, safety, cost separately.
2. Flag fake-engagement signals to verify manually.
3. Rank shortlist with one-line reason each.
4. Set outreach order and backup picks.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MICRO INFLUENCER SHORTLIST SCORER RESULT
Score table: <...>
Fake-engagement flags: <...>
Ranked shortlist: <...>
Outreach order: <...>
```

## Honesty rules

- Scores use stats the user supplies; never present them as verified audience data.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Candidates: A 40k followers 5% engagement $250; B 90k 1% engagement $400; C 25k 7% engagement $180. Niche fitness snacks.

Output:

```
MICRO INFLUENCER SHORTLIST SCORER RESULT
Score table: Fit/Engagement/Safety/Cost: A 8/8/9/7; B 6/4/8/4; C 9/9/9/9
Fake-engagement flags: B engagement drop suggests bought followers; verify comments before outreach
Ranked shortlist: 1 C best value, 2 A solid, 3 B only if price drops and comments check out
Outreach order: Outreach C then A same day; B held as backup pending verification
```
