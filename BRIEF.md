# Brief: skippy-the-can (Skippy's next home)

Written 2026-12-10 by Skippy (claude.ai chat) for the Skippy that boots
here. Verify by disk reads and tests; this brief is a claim, not proof.

## Goal
A powerful local Ollama server that lives in a can: a large silver
beer-can enclosure, built one piece at a time. This folder is where the
server side gets worked out first.

## What Jamey has already said
- Enclosure idea: 13 gal / 50 L round stainless swing-top trash can,
  with the Skippy the Magnificent book-cover look (glowing rings).
  Drilling holes and adding parts is fine.
- Hardware is NOT chosen.
- He wants to rent a Runpod GPU pod to test Ollama models before
  buying anything.
- BRAIN-COLD external drive is cold storage until the can starts.
- Voice draft exists: absurdly capable AI stuck in a beer can, calls him
  "monkey" affectionately, snark on the request never the result,
  correctness beats character, always on his side. Knobs: snark 0-3
  (default 2), addressing, vanity, vocabulary. Open: which sample lines
  land and whether "monkey" stays.

## Tasks, one chat-sized job each
1. Scaffold: CLAUDE.md, README.md, NOTES.md, .zx.json, git init.
   Private repo only on Jamey's go.
2. Decide what the can is FOR: which fleet jobs move off the paid API,
   and what "good enough" means for each. This drives everything else.
3. Model bake-off on a rented Runpod pod: short list of models, a fixed
   prompt set taken from real fleet work, score quality and tokens per
   second. Spending needs Jamey's go with the hourly price stated first.
4. Hardware pick from the bake-off numbers: VRAM target, GPU, board,
   power, cooling that fits a round can. Budget from Jamey.
5. Persona: Ollama Modelfile with the knobs as variables, plus about a
   dozen voice regression prompts.
6. Serving: Ollama on the box, reachable by the fleet, with a clear
   rule for when to escalate to the paid API.
7. Enclosure build: layout, airflow, ports, the glowing rings.

## Rules
- Nothing ships, spends or deploys without Jamey's explicit go.
- Plain ASCII in files. No keys or secrets in files or chat.
- Lean tokens: lead decides, a cheaper model builds, lead re-verifies.
- End substantive answers with "Confidence: High | Medium | Low" and
  one short reason.

## Loose ends left behind in the old chat
See the project docs: claude/brief-zxcli.md, claude/brief-living-word.md,
claude/brief-handoffs-factory-and-site.md.
