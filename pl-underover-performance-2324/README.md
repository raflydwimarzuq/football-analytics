# Premier League 2023/24: Performance Efficiency Analysis

A statistical visualization of the 2023/24 Premier League season, comparing every team's **Actual Points** against their **Expected Points (xPTS)** to measure efficiency and underlying performance.

![Premier League Efficiency Chart](pl_underover_chart.png)

## About This Project

The league table doesn't always tell the full story. Some teams get results despite poor performances, while others play well but fail to get points. 

I wanted to move beyond the standard standings and visualize the overperformance or underperformance of each team. By calculating the difference between Actual Points and Expected Points (xPTS), this project reveals:
- **Overperformers (Green):** Teams that secured more points than their statistical performance suggested.
- **Underperformers (Red):** Teams that dropped points they statistically "deserved" to win.

## Tools Used

- **Python 3.x**
- **UnderstatAPI** - for fetching advanced metrics (xG, xPTS) from Understat
- **Matplotlib** - for creating the high-contrast horizontal bar charts
- **Pandas** - for data manipulation and ranking calculations

## Data Source

The data is sourced from **Understat**, a leading platform for xG (Expected Goals) statistics. The script pulls live/historical data directly using the `understatapi` wrapper.

## Running the Code

To replicate this analysis for the Premier League or any other major European league, follow these steps:

```bash
# Install the necessary libraries
pip install understatapi matplotlib pandas

# Run the notebook
jupyter notebook pl_efficiency_analysis.ipynb