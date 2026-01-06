# Thierry Henry Shot Map - Premier League 2003/04

A visualization of Thierry Henry's shooting performance during Arsenal's incredible 2003/04 Premier League season.

![Thierry Henry Shot Map](thierry_henry_shot_map_0304.png)

## About This Project

I wanted to create the classic shot map visualizations for Thierry Henry during the 2003/04 season.

## Tools Used

- **Python 3.x**
- **StatsBombPy** - for accessing free football event data
- **Matplotlib** - for creating the pitch and plotting shots
- **Pandas & NumPy** - for data manipulation

## Data Source

All data comes from StatsBomb's free open dataset. They've made match event data available for several competitions, including the 2003/04 Premier League season.

## Running the Code

If you want to recreate this or make your own version:

```bash
# Install packages
pip install statsbombpy matplotlib pandas numpy

# Run the notebook
jupyter notebook thierry_henry_shotmap.ipynb
```

The script pulls data directly from StatsBomb's API, so you'll need an internet connection the first time you run it.