# F1 Race Data Analysis (1950 to 2024)

An exploratory analysis of Formula 1 history using Python, plus a Power BI dashboard.

## Questions answered
1. Does starting on pole actually win you the race?
2. Which constructors dominated each era?
3. Do pit stops change results?

## Headline findings
- Pole starters won **42.3%** of races, versus 2.5% for everyone else. Win rate roughly halves from P1 (42.3%) to P2 (23.8%).
- The pole advantage has grown: **28.2%** in the 1980s to **52.3%** in the 2020s.
- Ferrari led three decades (1950s, 1970s, 2000s). Mercedes had the strongest single decade, with **93 wins** in the 2010s.
- Among finishers (2011 to 2024), one-stop drivers finished at an average of **8.7**, versus 10.4 for three stops. Most wins came with 1 or 2 stops.
- Lewis Hamilton leads all drivers with **105 wins**.

## Extra: podium prediction (first pass)
A random forest using grid position, year and constructor, trained on pre-2022 races and tested on 2022 to 2024. AUC **0.924** versus **0.911** for a grid-only baseline. The gain is small, and the simple rule "podium if you start top 3" beat it on plain accuracy (89.2% vs 84.5%). Grid position already carries most of the signal.

## Data cleaning
- Loaded 14 tables. The raw files store blanks as the text `\N`, so pandas first showed zero nulls. Re-reading with `na_values="\\N"` exposed the real counts.
- Missing values were mostly meaningful (non-finishers, older seasons) and were left as nulls.
- Added a `finished` flag from finishing position.

## Dashboard
[Add a screenshot here: dashboard.png]
Three pages: Overview, Constructors, Pit stops. Built in Power BI Desktop.

## Caveats
- The 2020s is a partial decade in the data.
- Rebranded teams (for example Lotus) split across names, so some totals are understated.
- Pit stop data only covers 2011 to 2024, and the pit stop result is a correlation, not a cause.

## How to run
1. Download the dataset: [Formula 1 World Championship (1950 - 2024)](https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020) on Kaggle (CC0, public domain).
2. Put the CSV files in the same folder as `F1_DATA.ipynb`.
3. Install dependencies: `pip install pandas numpy matplotlib scikit-learn jupyter`
4. Run the notebook top to bottom.

## Tools
Python (pandas, matplotlib, scikit-learn), Power BI.