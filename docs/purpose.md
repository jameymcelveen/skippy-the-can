# What the can is for (task 2) - DRAFT

Status: draft for Jamey to mark up. Nothing here is decided until it
moves to NOTES.md under Decisions.

The can only earns its place if it takes real work off the paid API.
Each candidate job below needs a yes/no from Jamey and a "good enough"
bar the bake-off (task 3) can measure.

## Candidate jobs

| # | Job | Why local might work | Good-enough bar (proposed) | Keep / drop? |
|---|-----|----------------------|----------------------------|--------------|
| 1 | Skippy chat (persona, banter, quick answers) | Short context, voice matters more than depth | Passes 10 of 12 voice regression prompts; first token under 1 s | ? |
| 2 | Summaries: logs, diffs, long notes, meeting text | Bounded input, easy to check | Covers every key point in 9 of 10 test docs, no invented facts | ? |
| 3 | Commit messages and PR descriptions from a diff | Small, repetitive, checkable | Conventional Commit format 10 of 10; Jamey would ship 8 of 10 as-is | ? |
| 4 | Board and status lines (factory trips, handoffs) | Template-shaped, high volume | Correct stage and owner 10 of 10 | ? |
| 5 | First-pass code review (lint-level and obvious bugs) | Catches the cheap stuff before a paid reviewer | Finds 7 of 10 seeded bugs, under 2 false alarms per diff | ? |
| 6 | Small code edits and tests in a known repo | Highest value, hardest bar | Tests pass on 6 of 10 scoped tasks | ? |
| 7 | Embeddings and search over notes and docs | Cheap, private, always on | Top-3 recall 8 of 10 on known questions | ? |
| 8 | Voice: speech-to-text and text-to-speech for the can | Fits the enclosure idea | Not an LLM job; decide later (task 6/7) | ? |

## Escalation rule (proposed, refined in task 6)
- The can answers first for jobs marked Keep.
- Escalate to the paid API when: the job is not on the Keep list, the
  context is over the local model's window, or the local answer fails
  a cheap check (tests, format, schema).

## Questions for Jamey
1. Which rows are Keep? Any job missing?
2. Is privacy (data never leaves the house) a goal on its own, or only
   cost?
3. Rough monthly paid-API spend today that this should cut? That sets
   the hardware budget ceiling (task 4).
