# Are Fandango's Movie Ratings Biased? — A Data Analysis Capstone

A data analysis project that investigates whether **Fandango** — an online movie review platform that *also sells movie tickets* — inflates its star ratings compared to other major review sites (Rotten Tomatoes, Metacritic, and IMDB). Inspired by the FiveThirtyEight article ["Be Suspicious Of Online Movie Ratings, Especially Fandango's"](http://fivethirtyeight.com/features/fandango-movies-ratings/).

## Project Overview

If a company makes money selling movie tickets, can you trust its movie ratings? This project uses **pandas** and **data visualization** to dig into Fandango's 2015 ratings and compare them with critic and user scores from other platforms. The goal is to independently verify whether there is a measurable bias.

## The Question

> Does Fandango display ratings that are systematically higher than what users actually gave, and higher than ratings on competing review platforms?

## Datasets

Two CSV files (originally from [FiveThirtyEight's GitHub](https://github.com/fivethirtyeight/data)) are used:

`fandango_scrape.csv` — 504 films pulled from Fandango.com on Aug 24, 2015.

| Column | Definition |
| --- | --- |
| FILM | Movie title (with year) |
| STARS | Number of stars *displayed* on Fandango.com |
| RATING | The *actual* average rating from the page's HTML |
| VOTES | Number of user reviews |

`all_sites_scores.csv` — 146 films with critic and user scores from other platforms.

| Column | Definition |
| --- | --- |
| FILM | Movie title (with year) |
| RottenTomatoes | RT Tomatometer (critics) score |
| RottenTomatoes_User | RT user score |
| Metacritic | Metacritic critics score |
| Metacritic_User | Metacritic user score |
| IMDB | IMDB user score |
| Metacritic_user_vote_count | Metacritic user vote count |
| IMDB_user_vote_count | IMDB user vote count |

## Tech Stack

- **Python 3**
- **pandas** — data wrangling and analysis
- **NumPy** — numerical operations
- **Matplotlib** & **Seaborn** — visualization (KDE plots, scatterplots, histograms, clustermap, heatmap)
- **Jupyter Notebook** — interactive analysis

## Methodology

The analysis is structured in three parts:

1. **Fandango: displayed stars vs. true rating** — quantify how much Fandango rounds *up*. A new `STARS_DIFF` column captures the gap between displayed `STARS` and the actual `RATING`, visualized with KDE and count plots.
2. **Cross-site comparison** — compare critic vs. user scores on Rotten Tomatoes and Metacritic, find the biggest disagreements, and explore IMDB and Metacritic vote counts.
3. **Fandango vs. everyone else** — merge both datasets, normalize all scores to a common 0-5 scale, then compare distributions. The worst-rated films (per RT critics) are spotlighted to expose Fandango's inflation most clearly.

## Key Findings

- **Fandango rounds up.** Every Fandango film displays a `STARS` value at least equal to its true `RATING`, never lower. Some films were rounded up by a full star (e.g., *Turbo Kid* — true rating 4.0, displayed 5.0).
- **Fandango skews high overall.** While Rotten Tomatoes, Metacritic, and IMDB scores spread across the full 0-5 range, Fandango's ratings cluster tightly between **3.5 and 5.0**.
- **Even bad movies get good Fandango scores.** Among the 10 lowest-rated films per RT critics, Fandango still displays 3-4 stars.
- **Biggest offender: *Taken 3*.** Fandango shows **4.5 stars**, while the average normalized score across RT, Metacritic and IMDB is just **~1.86**.
- **Business incentive aligned with inflation.** Because Fandango profits from ticket sales, higher displayed ratings directly benefit the company — a clear conflict of interest.

The independent analysis confirms the FiveThirtyEight conclusion: **Fandango's rating system cannot be trusted as an unbiased review platform.**

## Repository Structure

```
fandango-ratings-analysis/
├── 00-Capstone-Project-DM.ipynb   # Main analysis notebook
├── fandango_scrape.csv            # Fandango ratings data
├── all_sites_scores.csv           # RT, Metacritic, IMDB ratings
├── README.md                      # This file
└── requirements.txt               # Python dependencies
```

## How to Run

Clone the repository and install dependencies:

```bash
git clone https://github.com/<your-username>/fandango-ratings-analysis.git
cd fandango-ratings-analysis
pip install -r requirements.txt
jupyter notebook 00-Capstone-Project-DM.ipynb
```

`requirements.txt`:

```
numpy
pandas
matplotlib
seaborn
jupyter
```

## Acknowledgements

- Original article and dataset: Walt Hickey, [FiveThirtyEight](http://fivethirtyeight.com/features/fandango-movies-ratings/)
- Dataset source: [fivethirtyeight/data on GitHub](https://github.com/fivethirtyeight/data)

## License

This project is released under the MIT License — feel free to use, share, and build on it.
