# Cognitive Toolkit

A small Claude Code skill for two structured self-help exercises:

- **CBT thought record** — Beck's seven-column method for examining an
  automatic thought (situation, thought, emotion, evidence for/against,
  balanced thought, outcome).
- **DBT opposite action** — check whether an emotion's action urge fits the
  facts and would be effective; if not, work out the opposite action to take
  instead.

This is a self-help tool, not a substitute for therapy. If you're in crisis,
contact a crisis line (988 in the US) or emergency services.

## Quick start

```
# 1. Copy skill file to your skills directory
cp cognitive-toolkit/skill.md ~/.claude/skills/cognitive-toolkit.md

# 2. Start a thought record
/cbt

# 3. Run opposite action
/opposite
```

`/cbt` and `/opposite` are project-level slash commands (see
`.claude/commands/`) that call into the `cognitive-toolkit` skill once it's
installed in step 1. You can also invoke the skill directly at any time with
`/cognitive-toolkit`.
