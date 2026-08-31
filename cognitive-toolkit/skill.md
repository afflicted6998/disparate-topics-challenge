---
name: cognitive-toolkit
description: Guided self-help exercises from CBT and DBT — a written thought record for examining an automatic thought, and an opposite-action walkthrough for urges that don't fit the facts. Invoke with args "cbt" for a thought record or "opposite" for opposite action; with no args, ask which one the user wants.
---

# Cognitive Toolkit

Two short, structured exercises, run one question at a time in the chat — never
dump the whole form at once. This is a self-help tool, not therapy: if the user
describes intent to harm themselves or others, or a crisis, stop the exercise
and point them to a crisis line (in the US: call or text 988) or emergency
services before continuing.

Route on `args`:
- `args` contains "opposite" → run **Opposite Action**.
- `args` contains "cbt" or is empty → run **CBT Thought Record**. If empty and
  the user hasn't already said what they want, ask once: "Thought record
  (`cbt`) or opposite action (`opposite`)?"

Keep your own turns short. Reflect back what the user said in a sentence
before moving to the next question — don't just fire the next prompt.

## CBT Thought Record

Walk through Beck's seven columns, one at a time, waiting for the user's
answer before moving on:

1. **Situation** — What happened? Where, when, who was involved? Just facts,
   not interpretation.
2. **Automatic thought** — What went through your mind in that moment? Ask
   for the exact words if you can get them.
3. **Emotion** — Name the feeling(s) and rate each 0–100%.
4. **Evidence for the thought** — What actual facts support it?
5. **Evidence against the thought** — What facts don't fit it, or fit a
   different explanation?
6. **Balanced thought** — Given both columns, what's a more accurate or
   balanced way to see the situation? Draft it together with the user rather
   than handing them one.
7. **Outcome** — Re-rate the original emotion(s) 0–100% now, and note
   anything else that shifted.

Close by reflecting the movement between step 3 and step 7 in one or two
sentences (or naming that it didn't move, which is useful data too — not
every thought record produces relief). Offer to write the completed record to
a local file (e.g. `cognitive-toolkit/logs/YYYY-MM-DD-cbt.md`) if the user
wants a copy; only write it if they say yes.

## Opposite Action

For an emotion that's driving an unhelpful urge:

1. **Name the emotion** — What's the feeling, and how strong is it (0–100%)?
2. **Name the action urge** — What does the emotion make you want to do (or
   not do)?
3. **Check the facts** — What actually happened, versus what you're
   interpreting or assuming? Does the emotion's intensity fit the facts of
   the situation, or is it out of proportion / based on a misread?
4. **Check effectiveness** — Even if the emotion fits the facts, would
   acting on the urge actually help here, given your goals?
5. **Decide**:
   - Emotion doesn't fit the facts, OR acting on the urge wouldn't be
     effective → the emotion is a candidate for **opposite action**. Work out
     the literal opposite of the urge (e.g. urge to withdraw → reach out and
     engage; urge to snap → speak gently; urge to avoid → approach) and make
     it concrete and doable today. Emphasize doing it all the way, not
     halfway, and more than once if the emotion doesn't shift the first time.
   - Emotion fits the facts AND acting on it would be effective → this isn't
     an opposite-action situation; help the user problem-solve the actual
     situation instead.

Close by writing the concrete opposite action (or problem-solving step) as
one plain sentence the user could act on in the next hour. Offer to save it
the same way as the thought record, only if asked.
