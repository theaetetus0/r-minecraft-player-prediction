# Forecasting Peak Demand on a Minecraft Research Server

An analysis in R of real gameplay session logs from a Minecraft server run by
a UBC research group. The goal is to find **when the most players are online
at the same time**, so the team knows how many game licenses to have on hand
during each period.

## Question

> Which time windows are most likely to have a large number of players online
> at the same time?

This is a practical capacity-planning question. If the team has too few
licenses at peak times, players get turned away. If it has too many, the
licenses go unused.

## Data

| File | Rows | Description |
|------|------|-------------|
| `data/sessions.csv` | 1,535 | One row per play session: a hashed player ID plus start and end times (April to September 2024) |
| `data/players.csv` | 196 | One row per player: experience level, newsletter subscription, hours played, and age |

Player emails are hashed, so the data doesn't identify anyone.

## Approach

1. **Clean the data.** Split the timestamps into date and time parts, and drop
   any sessions with missing values.
2. **Count active hours.** Expand each session into every day and every hour
   it covers, so a session that runs from 11 PM to 2 AM counts towards each of
   those hours. This measures how many players are online at once, not just
   when sessions start.
3. **Bootstrap.** Draw 300 resamples of 100 sessions each to estimate the
   expected load per month and per hour, and to check that the patterns hold
   up across resamples.
4. **Visualize.** Plot the load per month, and the load by hour of day with a
   separate panel for each month, using `ggplot2`.

## Key findings

- **Busiest months:** June has the highest average load, followed by May.
- **Busiest hours:** load is high from **9 PM to 7 AM** and peaks around
  **midnight to 5 AM**. There's also moderate activity from 3 PM to 9 PM.
- **Recommendation:** add licenses in **May and June**, starting around
  **3 PM** and keeping them until about **7 AM**, to cover peak demand.

## Tech stack

- **R** in a Jupyter notebook (IRkernel)
- **tidyverse** (`dplyr`, `tidyr`, `purrr`, `lubridate`, `ggplot2`) for
  cleaning the data and making the plots
- **infer** / **tidymodels** for bootstrap resampling

## Running the notebook

```r
install.packages(c("tidyverse", "tidymodels", "repr"))
```

Open `minecraft_research_server.ipynb` in Jupyter with an R kernel and run the
cells from top to bottom. The random seed is fixed (`set.seed(2025)`), so you
get the same results every time with the same versions of R and its packages.
Other versions may give slightly different numbers.

## Limitations and next steps

- This analysis describes when the server has been busy. It doesn't build a
  predictive model. A next step would be a regression or time-series model
  that forecasts hourly load from the time of day, day of the week and month.
- The data covers only part of 2024, so it can't show patterns that repeat
  from one year to the next.
- The player data (experience level, age) could be joined to the sessions to
  see which kinds of players drive peak demand.

---

Final project for UBC DSCI 100 (Introduction to Data Science).
