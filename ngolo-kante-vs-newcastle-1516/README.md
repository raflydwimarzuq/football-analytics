# N'Golo Kanté Defensive Map - The Engine of Leicester (2015/16)

A tactical visualization of N'Golo Kanté's "Statistical Anomaly" performance against Newcastle United during Leicester City's historic title-winning season.

![N'Golo Kanté Defensive Map](kante_newcastle_viz.png)

## About This Project

I wanted to visualize the match that defined N'Golo Kanté as "The Engine." This project analyzes his defensive actions (tackles, interceptions, and blocks) vs. Newcastle on Nov 21, 2015, visualizing not just *what* he did, but the immense territory he covered.

## Tools Used

- **Python 3.x**
- **StatsBombPy** - for accessing free football event data
- **MplSoccer** - for professional pitch plotting
- **Matplotlib & Seaborn** - for the visualization and heatmap layers
- **Pandas & NumPy** - for data manipulation

## Data Source

All data comes from StatsBomb's free open dataset. They have made the entire 2015/16 Premier League season available for public analysis.

## Running the Code

If you want to recreate this or apply it to other matches:

```bash
# Install packages
pip install statsbombpy mplsoccer matplotlib pandas seaborn numpy

# Run the notebook
jupyter notebook kante_analysis.ipynb