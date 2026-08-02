# Mission Statement Skill

A guided process for creating and maintaining a personal mission statement, inspired by Stephen R. Covey's *The 7 Habits of Highly Effective People* (Habit 2: Begin with the End in Mind).

## What It Does

This skill walks you through a structured, multi-phase process to create a personal mission statement — your "personal constitution" that serves as a decision filter and life compass.

**Phases:**
0. **Onboarding** — Context loading, status check
1. **Funeral Exercise** — Self-reflection (or 80th-birthday alternative)
2. **Role Inventory** — Identify and prioritize 5-7 life roles
3. **Values & Principles** — Clarify core values, check Life Centers
4. **Draft** — Write your mission statement with self-concordance check
5. **Implementation Intentions** — If-Then plans for daily life
6. **Review & Maintenance** — Living document cycle

## Inspiration & Research

- **Covey / FranklinCovey** — Principle-centered mission statements, 10-step builder
- **Self-Concordance Theory** (Sheldon & Elliot, 1999) — Authentic goals = more persistence
- **Implementation Intentions** (Gollwitzer, 1999) — If-Then plans close the intention-behavior gap
- **Koestner et al. (2002)** — Self-concordance + implementation intentions = success

## How to Use

This is an agentic workflow skill designed for [OpenClaw](https://github.com/openclaw/openclaw) but compatible with any AI agent framework that supports SKILL.md-style instruction files. Place the `mission-statement-public/` directory in your agent's skills folder.

Trigger it by saying:
- "mission statement"
- "personal mission"
- "Lebensmission"
- "begin with the end in mind"
- "funeral exercise"

The skill is iterative, not linear. Expect 2-4 weeks across all phases. The agent asks before each phase whether you're ready to continue.

## Privacy

Output files (reflections, drafts, final statement) are **personal and private**. A `.gitignore` is included to prevent accidental commits of personal output.

## License

MIT — Free to use, modify, and distribute. Attribution to Stephen R. Covey's *7 Habits of Highly Effective People* as inspiration.

## Version

- v1.1 — 2026-08-02 — QS-Audit fixes: pacing guard, privacy notice, neutral wording
- v1.0 — 2026-08-02 — Public open-source release. Based on deep research (55 sources). Inspired by Covey's 7 Habits.