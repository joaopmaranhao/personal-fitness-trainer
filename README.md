# Personal Fitness Trainer

> **Note:** this project is a work in progress. Rules, file formats and features may change.

A Claude skill that builds, evaluates and adjusts weight training plans based on your profile, objective and level, using the logs from each session.

## What it does

- **Onboarding:** collects your objective, level, measurements, available days, injuries and PRs.
- **Planning:** picks the split, exercises, weekly volume, RIR and rest, respecting each muscle's recovery time.
- **Set types:** always in the order warm-up → feeder → valid. Only valid sets count as volume.
- **Weekly review:** reads the logs, applies progressive overload and detects stalls or the need for a deload.

## Usage

With the skill installed in Claude, just ask:

- "Build me a 4-day hypertrophy plan"
- "Evaluate my current routine"
- "Log today's session: bench press 60 kg, 3x8, RIR 2"
- "Do my weekly review"

## Files

| File | Contents |
| --- | --- |
| `SKILL.md` | Skill instructions and rules |
| `data/profile.json` | User profile |
| `data/plan.json` | Current mesocycle |
| `data/logs.json` | Session logs |
| `plano.md` / `plano.pdf` | Current plan in readable form (in Portuguese) |

To use it for someone else, delete the contents of `data/` and the `plano.*` files: the skill will run onboarding again.

## Limits

It does not assess exercise form, prescribe diet or supplements, or replace a doctor or physiotherapist. For sharp or persistent pain, see a professional.
