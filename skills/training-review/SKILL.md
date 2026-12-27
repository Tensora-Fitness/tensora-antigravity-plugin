---
name: training-review
description: Review the person's own strength training logged in Tensora. Use when they ask what they trained, how a lift such as bench press or squat has progressed, their best sets or estimated one-rep max, or for a weekly or monthly training summary.
---

# Training review with Tensora

The signed-in person's workouts and profile are read-only: they cannot be logged, edited or deleted from here. To save a routine or program, use the `build-routine` skill.

## Which tool to use

| Question | Tools |
|---|---|
| What did I train this week or month? | `list_workouts` with dates |
| How has one exercise progressed? | `search_exercises` with `loggedOnly`, then `get_exercise_history` |
| Which exercise do they mean? | `search_exercises`; ask if several logged exercises match |
| Advice based on goal, schedule or equipment | `get_training_profile`, plus their recent workouts |

## How to answer

- Weights come back in kilograms. If the profile's `units` is imperial, convert to pounds.
- Lead with the answer, then the few numbers that support it, with dates.
- Call one-rep max values estimates. They use the Epley formula.
- Follow `nextCursor` when a period has more workouts than one page. Say so if the answer covers only part of it.
- If nothing is logged for the period or exercise, say that. Never invent sets or dates.
- Injuries are not shared by Tensora. Ask about pain or injuries before suggesting training. This is not medical advice.
- If a tool says an active Tensora Pro subscription is needed, pass that on once and stop retrying.
