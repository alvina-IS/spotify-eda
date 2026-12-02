
# 🎧 Spotify Tracks — Exploratory Data Analysis (EDA)

## Overview
This project presents an Exploratory Data Analysis (EDA) of Spotify track attributes to examine popularity distributions, genre volume versus popularity, musical mode and explicitness patterns, audio feature correlations, and high-energy/danceable tracks with lower popularity.

## Dataset & Methodology
- **Source & Format:** Tabular track dataset (`dataset.csv`) analyzed using Python in Jupyter Notebook.
- **Data Preparation:** Standardized column names, checked dataset dimensions, missingness, exact duplicates, and descriptive statistics, and converted duration values to minutes where appropriate before visualizing.
- **Analytical Scope:**
  - Inspected sample records and summary statistics across core numeric features.
  - Analyzed `popularity` spread, skewness, zero-popularity share, and top-ranked tracks.
  - Compared high-volume genres (`track_genre`) against average and median popularity.
  - Evaluated `mode` (`0` = minor, `1` = major) and `explicit` differences alongside numeric feature correlations.
  - Isolated a discovery slice of high-energy and high-danceability tracks in the lower popularity quartile.

## Key Findings
- **Popularity Skew & Zeros:** Track popularity is not evenly distributed, with notable concentration at lower values and zero popularity—making median and distribution checks essential alongside the mean.
- **Genre Volume vs. Popularity:** High track count in a genre does not automatically translate to the highest mean popularity, highlighting differences between catalog size and mainstream reach.
- **Audio Relationships & Segments:** Feature correlations and scatter/segment slices show clear structure among audio characteristics while reinforcing that single features or raw correlations do not tell the whole story on their own.

## Limitations & Future Work
- **Limitations:** Correlation does not imply causation, and dataset sampling, genre labels, or repeated tracks across genres can shape observed patterns.
- **Future Work:** Audit duplicate tracks and artist-level patterns in greater depth, explore mood/genre groupings further, and test a simple baseline model if extending the project.

## Usage
1. Open `spotify_eda.ipynb` in VS Code or Jupyter Notebook with a Python 3 environment (`pandas`, `numpy`, `matplotlib`, `seaborn`).
2. Run the cells sequentially (or view the saved cell outputs directly on GitHub).
'@

 [System.IO.File]::WriteAllText("$PWD\README.md", $readme, [System.Text.UTF8Encoding]::new($false))
 
git add README.md

git commit -m "Format README with proper headings and markdown"

git push
