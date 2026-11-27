# betterskills

Skills for AI agents, written to be used every day.

| Skill | What it does |
|---|---|
| [just-enough](just-enough/SKILL.md) | Writes the right amount in plain words, in English and Arabic: no padding, no cryptic shorthand, no em dashes, no stock AI phrasing. |

See it side by side: [demo/payment-before-after.html](demo/payment-before-after.html), one Arabic pricing box written the usual way and the same box written with just-enough.

## Install

Copy a skill's folder into a skills folder:

```bash
git clone https://github.com/AintReal/betterskills.git
cp -R betterskills/just-enough ~/.claude/skills/     # for every project
cp -R betterskills/just-enough .claude/skills/       # for one project
```
