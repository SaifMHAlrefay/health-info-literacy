# Health Info Literacy

**Health and fitness information for everyone: red flags first, reading health claims, WHO activity and diet guidance, beginner strength, sleep, heat and fasting.**

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
(Health information). Built from current primary sources — standards bodies, official documentation,
peer-reviewed research and recognised practitioners — and checked in December 2026.
Time-sensitive facts are dated inside the files; re-verify anything you rely on.

Educational only; no diagnosis, dosing or weight targets. Emergencies: call your local emergency number.

## What's inside

```
health-info-literacy/
├── SKILL.md        # when to use it, method, rules (loaded first)
└── references/     # detailed reference files, loaded only when needed
```

| File | Contents |
|---|---|
| `references/activity-guidelines.md` | Physical activity guidelines (WHO 2020) |
| `references/heat-and-ramadan.md` | Heat and fasting |
| `references/nutrition-basics.md` | Healthy diet basics (WHO) |
| `references/reading-health-evidence.md` | Reading health claims |
| `references/sleep.md` | Sleep basics |
| `references/sources.md` | Sources |
| `references/strength-basics.md` | Strength and calisthenics basics (general, healthy adults) |
| `references/when-to-see-someone.md` | When to see someone |

## Install

**Claude Code (all projects)**
```bash
git clone https://github.com/SaifMHAlrefay/health-info-literacy ~/.claude/skills/health-info-literacy
```

**Claude Code (one project)**
```bash
git clone https://github.com/SaifMHAlrefay/health-info-literacy .claude/skills/health-info-literacy
```

**Claude.ai / Claude desktop app**: download [`dist/health-info-literacy.skill`](dist/health-info-literacy.skill) (a ready-made
skill package) and upload it under Settings → Capabilities → Skills (the exact menu may change).

## Example prompts

> How much exercise do I actually need each week?

> Give me a beginner bodyweight routine.

> Is this supplement study any good?

> How should I train during Ramadan?

> Is this symptom something to worry about?

## Sources

Every claim traces to `references/sources.md`. Corrections and updates are welcome via issues
or pull requests.

## License

MIT © 2026 SaifMHAlrefay
