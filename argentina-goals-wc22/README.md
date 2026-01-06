# Argentina's Road to Glory: World Cup 2022 Goal Analysis

A visualization of the build-up play, passing sequences, and player carries leading to every open-play goal scored by Argentina during their 2022 World Cup winning campaign.

![Argentina World Cup Goals](argentina_world_cup_goals.png)

## About This Project

I wanted to move beyond simple shot maps and visualize the *context* of a goal. Using "small multiples," this project breaks down the final 3-4 distinct actions (passes or carries) that led to the back of the net, highlighting the playmakers and the finishers.

## Tools Used

- **Python 3.x**
- **StatsBombPy** - for accessing the open event data
- **Mplsoccer** - for plotting the pitch and directional arrows
- **Matplotlib** - for customizing the "tactical board" aesthetic
- **Pandas** - for handling the event dataframes

## Data Source

The data is sourced from **StatsBomb's Open Data** repository. They have released free event data for the entire FIFA World Cup 2022 (Competition ID: 43, Season ID: 106).

## Running the Code

To replicate this analysis or visualize a different team, follow these steps:

```bash
# Install the necessary libraries
pip install statsbombpy mplsoccer matplotlib pandas scipy

# Run the notebook
jupyter notebook argentina_world_cup_goals.ipynb