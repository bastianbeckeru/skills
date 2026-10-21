---
name: marimo-analysis-notebook
description: "Builds a marimo notebook for data analysis using polars and plotly. Use when the user asks for a new marimo notebook, or for an exploratory or reporting analysis to be delivered as a notebook."
argument-hint: "What data or question should the analysis cover?"
---

# Marimo analysis notebook

The notebook is a **narrative**: it opens with the question, walks through the evidence chart by chart, and closes with findings a reader can act on.

## Steps

1. **Gather context.** Confirm the analysis context, the key questions, the data sources, and any prior decisions or restrictions. When the user leaves any of these open, ask them. When they still leave it open, record it in the intro as a visible placeholder (`> Missing context: ...`).
   _Done when_ every one of those four items is either known or a placeholder.

2. **Write the intro cell.** A markdown cell with a title and a short description: context, key questions, known restrictions.

3. **Build the body**, in this cell order: imports → data loading → cleaning → analysis → visualization. Use titles and subtitles to section it so the narrative stays easy to follow.
   - **Data**: polars, imported as `pl`, for every DataFrame operation. Prefer lazy frames (`pl.scan_*`, `.lazy()` … `.collect()`) and collect only when a result is needed. Use pandas only at the boundary of a library that accepts nothing else, converting right before the call.
   - **Charts**: plotly (`plotly.express` or `plotly.graph_objects`), styled with the `plotly-charts` skill. Exactly **one chart per cell**: marimo renders a cell's last expression, and several figures in one cell break rendering.
   - **Interpretation**: follow every chart cell with a markdown cell saying what the chart shows and what it means. When the meaning is not evident from the data, leave `> Interpretation: [To be filled by the analyst]` so the analyst knows where their input goes.
   - **Comments**: comment code cells where the intent of a transformation is not obvious from its code.

4. **Write the conclusion cell.** Summarize the key findings and give actionable recommendations grounded in the charts above.

5. **Offer to run it.** Ask the user whether to run the notebook now or leave it for them to review. When they ask you to run it:
   1. `uv run marimo check <notebook>.py` and fix what it reports.
   2. `uv run python <notebook>.py` to execute every cell headlessly; fix errors until it runs clean.

   (`marimo run` starts a long-lived web server, so use it only when the user wants to open the app themselves.)

## Done when

- Every DataFrame operation runs on polars.
- The notebook opens with the intro cell and closes with the conclusion cell.
- Every chart sits alone in its cell and is followed by an interpretation or its placeholder.
- The user has chosen whether the notebook gets run.
