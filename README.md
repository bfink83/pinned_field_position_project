# NFL Pinned Field Position Analysis

**When an NFL offense is backed up inside its own 5-yard line, should it run or pass?**

This notebook answers that with ten seasons of play-by-play data (2013 to 2022).

![Drive results for pinned teams and their opponents, split by whether the pinned team gained a first down](images/first-down-effect.png)

_Top: how the pinned team's drive ended. Bottom: how the opponent's next drive ended. Left: the pinned team gained at least one first down. Right: it did not._

## Findings

- **Being pinned hurts twice.** A punt is by far the most common result, and the opponent often scores on its next drive.
- **One first down changes the game.** When the pinned team gets one, the opponent's most likely next result is a punt. When it doesn't, the most likely result is a touchdown.
- **Running on first down isn't the safe choice it looks like.** Overall conversion rates are the same for a first-down run or pass (about 50%). But when the series ended right after first down, it ended well 83% of the time after a pass and 61% after a run. The notebook reads the rest as mostly turnovers and safeties.
- **Recommendation:** pass on first down. If the pass is complete but short, run on second down; if it falls incomplete, pass again.

## Method

1. Load play-by-play data and keep only run and pass plays.
2. Build drive and series IDs so consecutive plays can be grouped.
3. Compare the results of pinned drives with the opponent's next drive.
4. Compare runs and passes by expected points added (EPA) and win probability added (WPA).
5. Measure how often each run/pass sequence converts, by down.

The notebook also covers a survivorship bias in the data: series that reach third down have more chances to throw, which makes passing look worse than it is.

## Run it

Open `pinned_field_position_project.ipynb` in Jupyter or Google Colab and run the cells in order. The first cell installs the libraries, and `nfl_data_py` downloads the data.

**Built with:** Python, pandas, NumPy, Matplotlib, seaborn, nfl_data_py
