# Model bake-off plan (task 3) - DRAFT

Status: plan only. No pod is rented until Jamey says go with the price
below. Runpod balance on 2026-12-14 was $0.00 (prepaid), so credit has
to be added first.

## Approach
Rent the GPU class we might actually buy, so tokens per second carry
over to the real box. Each stage is one pod, Ollama only, run the fixed
prompt set, record results, stop the pod.

## GPU options (Runpod secure cloud, read 2026-12-14)

| Tier | GPU | VRAM | $/hr | Stock | Models it can hold (4-bit) |
|------|-----|------|------|-------|----------------------------|
| A | RTX 4090 | 24 GB | 0.89 | high | up to ~30B |
| B | RTX 5090 | 32 GB | 1.39 | medium | up to ~32B with long context |
| C | L40S | 48 GB | 1.09 | medium | up to ~70B (tight) |
| D | RTX PRO 6000 Blackwell | 96 GB | 2.69 | high | 70B-120B class |

Community cloud is cheaper (4090 $0.34, 5090 $0.69, PRO 6000 $1.69) but
stock was near zero when read. Prices change; re-read before renting.

## Proposed run
- Stages A, B and D, about 2 hours each: about $1.78 + $2.78 + $5.38
  = about $10, plus a small volume for model weights.
- Stage C only if B and D leave a gap at 48 GB.

## Model shortlist (pin exact tags from ollama.com/library on run day)
- Small/fast: an 8B-14B general model and a small coder model.
- Middle: a ~30B dense model and a ~30B mixture-of-experts model.
- Large: a 70B-class dense model and a ~120B open-weight MoE (tier D).
Pick concrete families on run day from the current library; the field
moves monthly.

## Prompt set
Built from the Keep rows in docs/purpose.md: 10 prompts per job, taken
from real fleet work with names, keys and private details removed.
Stored in bakeoff/prompts/ (public repo, so scrub everything).

## What gets recorded per model
- Tokens per second (prompt and generation), time to first token.
- VRAM used at 8k and 32k context.
- Score against each job's good-enough bar (pass/fail per prompt).
- Results to bakeoff/results/<date>-<gpu>.md.

## Blocked on
1. Runpod credit (Jamey).
2. Keep rows in docs/purpose.md (Jamey).
3. A go on the stage prices above (Jamey).
