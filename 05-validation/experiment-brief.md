# The Validation · FinWise

> Module 5 · Run Advanced Experiments Beyond A/B Testing. The experiment brief that tests the bet.

## Method

**Method:** A/B Test

**Why:** This method fits because we're testing one clear change (guided onboarding) on individual trial users and need a clean read on cause and effect. Each trial user can be randomly assigned without affecting anyone else, so there are no spillover effects (which would need a geo or switchback test). We also don't need a long-term holdout. Losing a few conversions during the test costs little, so a multi-armed bandit isn't worth the extra setup.

_____

## Hypothesis + primary metric

If we Add a guided set-up step after sign-up that walks users through connecting their bank or importing data, then automatically builds their first cash-flow forecast model. for New small-business sign-ups starting the reverse trial, split 50/50 at random between the current onboarding (control) and guided onboarding (variant)., we expect to see More trial users import their data and run their first model within 7 days of signing up..

**Primary metric:** % of new trial users who import data and run their first forecast model within 7 days of sign-up.

**Success threshold:** At least a 10 percentage point increase over control (e.g. ~35% → ~45%) in users who import and model within 7 days.

_____

## Guardrail + read date

- **Guardrail:** Support tickets per new trial user must not rise by more than 10%, and trial-to-paid conversion must not fall below the current ~2%.
- **Read date:** 8 weeks after launch, no earlier. That covers several full weekly cycles, gives each trial cohort its full 7-day window, and gets enough trials into both groups.

_____

## Next moves

- **If it clears your threshold:** Roll guided onboarding out to all new trials, then track whether trial-to-paid conversion rises from 2% towards 3% and check 90-day retention.
- **If it doesn't:** Check where users dropped in the guided flow (bank connection vs running the model) and whether support tickets rose, then test a different change, like offering sample data for users who won't connect a bank yet.

_____
