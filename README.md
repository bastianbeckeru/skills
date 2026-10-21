# Skills

Agent skills I build and use day to day, mostly for data science work. Each skill is a folder under `skills/` with a `SKILL.md`.

## Data science

| Skill | What it does |
|---|---|
| [`marimo-analysis-notebook`](skills/marimo-analysis-notebook/SKILL.md) | Builds a marimo analysis notebook with polars and plotly: intro, one chart per cell with its interpretation, and a conclusion with recommendations. |
| [`plotly-charts`](skills/plotly-charts/SKILL.md) | Builds Plotly charts in a consistent house style: custom light theme, Spanish chart text, rounded bars. |
| [`athena-feature-sql`](skills/athena-feature-sql/SKILL.md) | Writes Trino / AWS Athena SQL that builds feature tables as modular CTE blocks joined on entity and snapshot. |

## Usage

Copy or symlink a skill folder into your agent's skills directory, for example:

```bash
ln -s "$PWD/skills/plotly-charts" ~/.claude/skills/plotly-charts
```
