# CLAUDE.md - skippy-the-can

Skippy's next home: a self-hosted Ollama server that lives in a large
silver beer-can enclosure. This repo is where the server side gets worked
out first (purpose, model choice, hardware, persona, serving), then the
enclosure build.

This repo is PUBLIC. Write every file as if a stranger will read it.

## Boot ritual
1. Read BRIEF.md (the original task list) and NOTES.md (decisions and
   open questions, newest first).
2. `git pull --ff-only`, then `git log --oneline -10`.
3. Pick the next open task from the table in README.md. One task per
   chat-sized session.

## Rules
- Nothing ships, spends or deploys without Jamey's explicit go. For
  Runpod, state the GPU, the hourly price and the expected hours first.
- No keys, tokens, hostnames, IPs, emails or personal paths in files or
  chat. Reference secrets by env var name only.
- Plain ASCII in files (no smart quotes, em dashes or emoji).
- Verify by disk reads, tests and live calls, never from memory or a
  commit message. BRIEF.md is a claim, not proof.
- Lean tokens: the lead decides, a cheaper model builds, the lead
  re-verifies.
- Small commits, Conventional Commits, PRs to main. Never push to main.
- End substantive answers with "Confidence: High | Medium | Low" and one
  short reason.

## Layout
- BRIEF.md     original brief (do not rewrite; add to NOTES.md instead)
- NOTES.md     decision log and open questions
- docs/        one file per task output (purpose, bake-off, hardware...)
- persona/     Ollama Modelfile and voice regression prompts (task 5)
- bakeoff/     prompt set, scripts and results (task 3)
