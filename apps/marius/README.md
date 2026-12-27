# Marius

Marius is a native Jupyter notebook editor for macOS, Windows and Linux. Open a local `.ipynb` file to read the Markdown, inspect saved figures and tables, or edit cells. You can save your changes without installing Python or starting a Jupyter server.

![Bike rentals notebook with a chart and a summary table comparing rental patterns across three neighborhoods](preview0.png)

## Edit across cells

Jump between sections using the table of contents. As you write Python, Marius uses definitions from earlier cells to suggest completions and show documentation. Type checking and linting work before you run the code.

![Marius showing pandas completions for demand.sort and the documentation for sort_index](preview1.png)

## Explore live results

Connect to a local kernel or a remote Jupyter server to run a cell or the entire notebook. You can sort and filter tables in the DataFrame viewer, zoom in on figures and explore interactive Plotly charts.

With a Python kernel connected, you can use ipywidgets to explore the data without editing the code. In this bike rental notebook, choose a district and drag the time range slider. The chart highlights the selected hours and shows their share of the day's rides.

![The district picker and time slider show that 44% of Downtown rides took place between 15:00 and 20:00](preview2.png)
