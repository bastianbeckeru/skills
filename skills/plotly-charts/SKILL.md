---
name: plotly-charts
description: Builds Plotly charts in the house style (custom light theme, Spanish chart text, rounded bars) with polars for data prep. Use whenever writing Plotly chart code.
---

# Plotly charts

## Rules

- **Libraries**: prepare data with `polars`; plot with `plotly.express` or `plotly.graph_objects`.
- **Language**: code (variables, functions, logic) is in **English**; everything the reader sees on the chart (title, axis labels, legend, hover text) is in **Spanish**.
- **Comments**: only where a data operation is non-obvious.
- **Theme**: the setup script below is the single source of the theme. Place it once per project (a `chart_theme.py` module, or the setup cell of a notebook) and import from it; take every color from `THEME` / `CHART_COLORS`.
- **Titles**: set every title through `apply_chart_theme(fig, title, ...)`. Give an axis a title only when the chart title and tick labels leave its measure or unit ambiguous.
- **Bars**: round the top corners with `fig.update_traces(marker_cornerradius=16)`.
- **Display**: pass `CHART_CONFIG` wherever a figure is rendered outside a notebook (`fig.show(config=CHART_CONFIG)`); in a marimo notebook, end the cell with the figure.

## Done when

Every figure uses the theme template, passes through `apply_chart_theme`, has Spanish reader-facing text, and every bar trace has rounded corners.

## Setup script

```python
from dataclasses import dataclass
import plotly.graph_objects as go
import plotly.io as pio

@dataclass(frozen=True)
class Theme:
    background: str = "#FFFFFF"
    foreground: str = "#271A38"
    primary: str = "#6200EE"
    secondary: str = "#00EDDF"
    neutral: str = "#94A3B8"
    danger: str = "#F8554B"
    warning: str = "#FFCF26"
    success: str = "#00EE88"
    axis_label: str = "rgba(39, 26, 56, 0.50)"
    grid_line: str = "rgba(39, 26, 56, 0.16)"
    muted: str = "#F9F7FC"
    muted_foreground: str = "#73628A"


@dataclass(frozen=True)
class FontSize:
    title: int = 24
    axis: int = 14
    text: int = 12

THEME = Theme()
FONT_SIZE = FontSize()
FONT_FAMILY = "Inter"

CHART_COLORS = [
    THEME.primary,
    THEME.secondary,
    "#5B25D9",
    "#2563EB",
    "#0D9488",
    "#16A34A",
    "#EAB308",
    "#F97316",
    "#EC4899",
    THEME.neutral,
]

CHART_CONFIG = {"displayModeBar": False, "responsive": True}

custom_template = go.layout.Template(
    layout=go.Layout(
        paper_bgcolor=THEME.background,
        plot_bgcolor=THEME.background,
        font={"family": FONT_FAMILY, "color": THEME.foreground, "size": FONT_SIZE.text},
        colorway=CHART_COLORS,
        margin={"l": 20, "r": 20, "t": 72, "b": 20},
        legend_title_text="",
        xaxis={
            "showgrid": False,
            "zeroline": False,
            "tickfont": {"size": FONT_SIZE.text, "color": THEME.foreground},
            "title": {"font": {"family": FONT_FAMILY, "size": FONT_SIZE.axis, "color": THEME.axis_label}},
        },
        yaxis={
            "showgrid": True,
            "gridcolor": THEME.grid_line,
            "zeroline": False,
            "tickfont": {"size": FONT_SIZE.text, "color": THEME.foreground},
            "title": {"font": {"family": FONT_FAMILY, "size": FONT_SIZE.axis, "color": THEME.axis_label}},
        },
        title={
            "font": {"family": FONT_FAMILY, "size": FONT_SIZE.title, "color": THEME.foreground},
        },
    )
)

pio.templates["custom_theme"] = custom_template
pio.templates.default = "custom_theme"


def apply_chart_theme(
    fig: go.Figure,
    title: str,
    xaxis_title: str | None = None,
    yaxis_title: str | None = None,
    yaxis_tickformat: str | None = None,
    yaxis_type: str | None = None,
) -> go.Figure:
    """Applies formatted titles and axis properties to the figure."""
    layout_kwargs = {"title_text": f"<b>{title}</b>"}
    
    if xaxis_title:
        layout_kwargs["xaxis_title_text"] = xaxis_title
    if yaxis_title:
        layout_kwargs["yaxis_title_text"] = yaxis_title

    fig.update_layout(**layout_kwargs)
    
    yaxis_updates = {}
    if yaxis_tickformat:
        yaxis_updates["tickformat"] = yaxis_tickformat
    if yaxis_type:
        yaxis_updates["type"] = yaxis_type
        
    if yaxis_updates:
        fig.update_yaxes(**yaxis_updates)
        
    return fig
```