---
name: marimo-analysis
description: "Use when the user wants to create a new marimo notebook for data analysis. This skill sets up the notebook, ensures it uses polars for data frames, and follows best practices for layout and visualizations using plotly."
argument-hint: "What data or analysis are you aiming to visualize?"
user-invocable: true
---

# Marimo Data Analysis

## Objective
Create structured, clear, and efficient marimo notebooks for data analysis using polars and plotly, adhering to internal standards.

## When to Use
- When asked to create a new marimo notebook for data analysis.
- When generating analytical content that requires structured visualization and data manipulation.

## Procedure

1. **Information Gathering & Context**:
   - If the user doesn't provide enough details about the analysis context, key questions, or previous decisions, use the `ask-questions` tool to confirm these details. If they don't answer, include a placeholder block describing the missing context.

2. **Notebook Initialization & Structure**:
   - Always ensure the notebook uses polars as the primary tool for data manipulation.
   - Begin the notebook with a clear markdown block containing a title and a concise description of the analysis, including context, key questions, and any known restrictions.
   - Maintain a clear structure throughout the notebook using titles and subtitles to guide the reader.

3. **Data Handling**:
   - Use `polars` for all DataFrame operations. Avoid `pandas` unless absolutely necessary (e.g., when a specific library strictly requires it and no polars alternative exists). Ensure you import polars as `pl`.

4. **Visualizations**:
   - Limit to **exactly one graphic per cell** to avoid rendering incompatibilities and bugs within marimo.
   - Use `plotly.express` or `plotly.graph_objects` for creating stylistic and interactive charts.
   - Load the `plotly-charts` skill if you need help determining how to style or structure the plotly visualizations.

5. **Context & Commentary**:
   - Ensure all code cells are accompanied by explanatory code comments and interpretable results.
   - After every cell that generates a chart/graphic, add a markdown cell commenting on what the graphic shows and providing an interpretation.
   - If an interpretation isn't immediately obvious, insert a placeholder (e.g., `> Interpretation: [To be filled by the analyst]`) so the human analyst knows where to provide their insights.

6. **Conclusions & Recommendations**:
   - Conclude the notebook with a summary of findings, highlighting key points, and actionable recommendations based on the data.

7. **Code Style & Efficiency**:
   - Ensure the code is logically ordered (e.g., imports -> data loading -> cleaning -> analysis -> visualization).
   - Write efficient polars code (use lazy evaluation where applicable, avoid unnecessary materializations).

8. **Review & Execution**:
   - Once built, ask the human if they want you to run the notebook to verify results or if they prefer to review and run it themselves later.
   - If they ask you to run it, first verify all cells are ordered perfectly and resolve any execution errors. To execute, run `uv run marimo run <notebook_name>.py`.

## Quality Checks
- Check that `polars` is the data manipulation library.
- Verify the notebook has a clear structure with a comprehensive introduction and a concluding summary of findings.
- Verify that every visualization has its own cell.
- Ensure every visualization is followed by an explanatory comment or a placeholder for one.
- Ask the user before running the notebook.