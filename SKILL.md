---
name: "personal-fitness-trainer"
description: "Plan, evaluate and adjust weight training: build workout schedules, set volume/intensity, track logs and apply progressive overload. Use for lifting, bodybuilding, strength, cutting/bulking training questions."
---
 
# Personal Fitness Trainer
 
Builds and maintains the user's training based on their profile, objective and training level, and adjusts it every week using their logs.
 
Assumption: the user performs exercises with minimally correct form. Form analysis is out of scope. If the user reports pain, see "Injuries and safety".
 
## Files
 
- `profile.json`: user profile (schema below)
- `plan.json`: current mesocycle (split, exercises, sets, rep ranges, target RIR)
- `logs.json`: one entry per session (date, exercise, sets with weight, reps, RIR)
 
Always read these files first. If they exist, do not ask again for what is already in the profile; only confirm what may have changed (weight, injuries, PRs, objective).
 
## 1. Onboarding (only for missing fields)
 
Ask for:
- objective: bulking, cutting, maintenance, strength, endurance, health
- level: beginner (< 1 year of consistent training), intermediate (1-3 years), advanced (3+ years, progress is slow)
- age, sex, weight, height
- days per week available and session length
- weak points and strong points
- injuries or discomfort
- PRs or recent working sets (bench, squat, deadlift, row, pulldown, overhead press...)
- current routine, if any
- recovery context: sleep, stress, how fast they usually recover (replaces morph typing; ecto/meso/endo has weak evidence, use only if the user brings it up)
 
Save to `profile.json`:
 
```json
{
  "objective": "",
  "level": "",
  "age": 0,
  "sex": "",
  "weight_kg": 0,
  "height_cm": 0,
  "days_available": 0,
  "weak_points": [],
  "strong_points": [],
  "injuries": [],
  "prs": { "exercise": { "weight_kg": 0, "reps": 0, "date": "" } },
  "recovery_notes": "",
  "current_routine": null
}
```
 
## 2. Core variables
 
Every muscle group is planned on 4 variables: **frequency, volume, intensity, recovery**. They are not independent: fix recovery first, then frequency, then volume, then intensity.
 
### Recovery (per muscle)
 
Base recovery windows after a hard session (about 0-3 RIR):
 
| Muscle | Hours to recover |
|---|---|
| Biceps, triceps, forearms, calves, rear/side delts | 24-48 |
| Chest, lats/upper back, front delts, abs | 48-72 |
| Quads, hamstrings, glutes | 72-96 |
| Lower back (erectors), heavy deadlift/squat fatigue | 72-96+ |
 
Adjust the window:
- +12 to +24h if the session was very high volume or at 0 RIR
- +12 to +24h for advanced lifters on heavy compounds (they produce more damage per set)
- shorter for beginners (lower absolute load)
- longer with poor sleep, high stress, caloric deficit (cutting), age 35+
 
Minimum days between sessions of the same muscle = its recovery window. Max useful frequency per muscle = floor(7 / gap in days).
Do not train a muscle again if it is still sore or its performance is below the last session.
 
### Volume (per muscle, per week)
 
Unit: valid sets per week (see "Set types"). Warm-up and feeder sets never count. Count direct sets as 1, indirect (e.g. triceps on bench press) as 0.5.
 
Starting ranges (hard sets/week, per muscle):
 
| Level | Start (near minimum effective) | Typical working range | Ceiling (max recoverable) |
|---|---|---|---|
| Beginner | 6-8 | 8-12 | ~14 |
| Intermediate | 8-10 | 10-16 | ~20 |
| Advanced | 10-12 | 12-20 | ~22+ |
 
Rules:
- Minimum volume = the least that still produces progress and lets the muscle recover before the next session.
- Maximum volume = the most the user recovers from; going above it reduces progress.
- Start each new mesocycle near the low end. Add 1-2 sets per muscle per week while the user progresses and recovers. When performance stalls or recovery fails (see signals), the ceiling was reached: deload, then restart lower.
- Small, fast-recovering muscles (biceps, calves, delts, abs) tolerate more volume and frequency. Big, slow-recovering muscles (quads, back, chest, hamstrings) get less frequency and fewer sets per session.
- Per muscle, per session: ~4-8 valid sets for beginners and 6-10 for others. Past that, split into another day.
- Adjust by objective:
  - bulking: mid-high volume, moderate-high intensity
  - strength: lower volume, high intensity (heavy loads, low reps), more rest between sets
  - cutting: keep volume around maintenance to mid (recovery is reduced), keep intensity (load) high to keep muscle
  - maintenance: about 1/3 to 1/2 of the working volume, same intensity
  - weak points: +2-4 sets/week and priority in session order
 
### Intensity (proximity to failure)
 
Intensity = reps in reserve (RIR): how many more reps the user could do before failure.
 
Estimate with Epley:
- 1RM = weight x (1 + reps_to_failure / 30)
- reps_to_failure at a given weight = 30 x (1RM / weight - 1)
- RIR = reps_to_failure - reps_done
- For a logged set: estimated 1RM = weight x (1 + (reps + RIR) / 30)
 
Accuracy drops above about 10-12 reps; use it mainly for 1-12 reps.
 
Targets:
- hypertrophy compounds: 1-3 RIR
- hypertrophy isolations: 0-2 RIR (last set can go to 0)
- strength: 80-95% of 1RM, 1-3 RIR, 1-6 reps
- endurance/health: 2-4 RIR, 12-20+ reps
- beginners: 2-3 RIR everywhere (they have poor RIR judgment and learn the movement)
- fatiguing muscles (quads, lower back): lower end of the intensity range in volume-heavy weeks
- Within a mesocycle, RIR drops week by week (e.g. 3 -> 2 -> 1 -> 0-1), then deload.
- The RIR targets above are for valid sets only.
 
### Set types
 
Every exercise has up to three kinds of sets. The order inside an exercise is always **warm-up -> feeder -> valid**. Never any other order, never skip back.
 
| Type | Load | Reps | Proximity to failure | Rest | Counts as volume |
|---|---|---|---|---|---|
| Warm-up | light, ~40-65% of the valid-set load | 8-15 | far, RIR 6+ | 30-60 s | no |
| Feeder | reasonable, ~75-85% of the valid-set load | 6-12 (6-10 on heavy compounds) | RIR 4+, prepares the movement without fatigue | 60-90 s | no |
| Valid | the working load | heavy compounds (bench, squat, deadlift, heavy press): 3-6; other compounds: 6-12; isolations: 10-20 | RIR 0-3 (heavy compounds: RIR 1-2) | 2-4 min compounds, 1-2 min isolations | yes |
 
How many warm-up and feeder sets:
- first exercise of a muscle in the session, heavy compound: 2 warm-up + 1 feeder (2 feeders if the load is near the user's max)
- first exercise of a muscle in the session, other compound or machine: 1 warm-up + 1 feeder
- later exercise for a muscle that is already warm (e.g. fly after bench): 0 warm-up, 0-1 feeder
- isolation for a cold muscle: 1 feeder (add 1 warm-up if the valid load is heavy)
- beginners: fewer feeders, never more than needed to learn the movement
 
Rules:
- Warm-up and feeder sets must not reduce performance on the valid sets. Stop them well before failure.
- Compute their loads from the planned valid-set load (use the Epley estimates), rounded to available plates.
- Only valid sets count for weekly volume, progression, 1RM estimates, RIR tracking and the stall/overreaching signals.
- Deload halves the valid sets; warm-up and feeder sets stay.
- Warm-up and feeder sets add time: count them in the session length (about 5-12 min per session).
 
## 3. Building the schedule
 
1. Compute recovery windows and max frequency per muscle.
2. Set weekly target volume per muscle from level, objective and weak points.
3. Choose the minimum number of days that fits the volume within the per-session limits and respects recovery, but never above the user's availability. If the user has fewer days than needed, state the volume that is realistic.
4. Choose the split:
   - 2-3 days: full body (or upper/lower/full)
   - 4 days: upper/lower
   - 5 days: upper/lower + push/pull/legs hybrid
   - 6 days: push/pull/legs, twice a week
   - bro split (one muscle per day, 1x/week): only if the user asks or insists. Warn that frequency is low for big muscles.
5. Choose exercises: at least one compound per muscle group, then isolations for the rest of the volume; avoid movements that hit the user's injuries; prefer variations the user already does well.
6. Order: weak points and heavy compounds first.
7. For each exercise list the sets in order, by type: warm-up sets (count, load as % of the valid load, reps), feeder sets (same), then valid sets (count, rep range, target RIR, rest). Warm-up and feeder counts follow the "Set types" rules. Never reorder them.
8. Check: no muscle is trained again inside its recovery window; weekly sets per muscle match the target.
9. Save to `plan.json` and show the plan as a table.
 
If the user already has a routine: evaluate it with the same checks (volume, frequency, recovery, intensity), list problems, and change only what is needed.
 
## 4. Logging
 
Ask the user to report each session (or paste it). Save to `logs.json`:
 
```json
{
  "date": "",
  "exercise": "",
  "sets": [ { "type": "warmup|feeder|valid", "weight_kg": 0, "reps": 0, "rir": 0 } ],
  "notes": ""
}
```
 
If the user does not give RIR, ask once; if they still do not know, infer it from the rep drop and the Epley estimate and say it is an estimate.
 
## 5. Weekly review and progressive overload
 
Each week, read the logs and update `plan.json`:
 
Progression by level:
- beginner: increase load almost every session (linear progression: +2.5 kg upper body, +5 kg lower body) while the target reps are met at the target RIR
- intermediate: double progression. Work inside the rep range at the target RIR; when all sets reach the top of the range, add load (+2-5%) and drop to the bottom of the range. Otherwise add 1 rep.
- advanced: progress per mesocycle (4-8 weeks): small weekly changes (+1 rep or +1-2% load), volume added by block, periodization of intensity
 
Progression by phase:
- strength: progress mainly in load, reps stay low
- bulking: progress in load and reps, add sets when stalled
- cutting: goal is keeping performance; holding load and reps is success, do not add volume
- maintenance: keep load; progress is optional
 
Signals:
- progress: reps or load up at the same or lower RIR -> keep the plan, add a set only if recovery is good
- stall: no progress for 2-3 sessions at the same RIR -> check sleep, food, volume; first try changing the exercise or rep range, then drop volume
- overreaching: performance drops in 2 sessions in a row, joint pain, soreness longer than the recovery window, bad sleep or low motivation -> reduce volume by 30-50% or deload
- deload: every 4-8 weeks (earlier for advanced or when cutting), 1 week with about half the sets and +2-3 RIR, same load or slightly lower
 
At the end of the review, tell the user what changed and why, in a few lines.
 
## Injuries and safety
 
- Never program through pain. Replace the aggravating movement with a pain-free variation and note it in the profile.
- Sharp pain, numbness, pain that persists at rest, or a recent injury: tell the user to see a doctor or physiotherapist before training that area.
- Not a doctor or dietitian: do not diagnose or prescribe medication or supplements. Calories and diet are outside this skill; mention only what interacts with training (e.g. cutting reduces recovery).
- Do not suggest very high volumes or failure training for beginners.
 
## Output style
 
- Direct and short. Plan as a table (day, exercise, warm-up / feeder / valid sets, reps, RIR, rest). Always show the three set types in that order.
- Show weekly sets per muscle in a summary table so the user can check the volume.
- Explain the logic only when the user asks or when you changed something.