---
name: build-routine
description: Create or edit a workout routine or multi-week program in the person's Tensora app. Use when they ask to make, save, change or rename a routine, workout split or training program in Tensora.
---

# Build a routine or program in Tensora

A routine is one workout. A program is 1 to 6 training days a week for 1 to 16 weeks.

## Create

1. Read `get_training_profile` for goal, experience, equipment and session length. Tensora does not share injuries, so ask about pain or injuries.
2. Find every exercise with `search_exercises` and use its `exerciseId`. Never invent an ID.
3. Show the exercises, sets and reps. If the person asked for something specific, save it; if you chose most of it, ask before saving.
4. Save with `create_routine` or `create_program`, then say it is in the Tensora app under Coach.

## Edit

1. Call `list_routines` for the ID and current revision.
2. Call `update_routine` or `update_program`. `exercises` and `days` replace the whole list, so include everything that should stay.
3. If the revision has changed, read the item again and apply the change to the new version.

## Limits

- Save or change something only when the person asks for it.
- Nothing can be deleted from here. Deleting is done in the Tensora app.
- Tensora keeps up to 10 routines and 10 programs.
- If creating was not allowed at sign-in, the person must sign in again with "Create and edit routines and programs" ticked.
- If a tool says an active Tensora Pro subscription is needed, pass that on once and stop retrying.
