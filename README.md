# netflix-movies-tv-shows-analysis
Exploratory Data Analysis of Netflix Movies and TV Shows using Python, Pandas, and data visualization to uncover content trends, distributions, and insights.
# Netflix TV Shows Clustering

Grouping Netflix TV shows by catalogue features using K-Means and hierarchical (Ward) clustering.

## Objective
Find natural groups of TV shows that a catalogue team could use to organise homepage rows.

## Dataset
`netflix_titles.csv` (not included here). 2,410 TV shows, of which 2,408 are kept after removing missing ratings.

## Features
| Feature | Description |
|---|---|
| `seasons` | Number of seasons, extracted from `duration` |
| `release_year` | Year of release |
| `maturity` | Age rating mapped to levels 0-3 |
| `n_genres` | Number of genre tags |
| `n_countries` | Number of countries (missing counted as 1) |

## Workflow
1. Filtered TV shows and engineered the features.
2. Compared K-Means on unscaled data with scaled data (`StandardScaler`).
3. Checked inertia for K = 1 to 8 and chose K = 4.
4. Built a dendrogram on a sample of 40 shows, then ran Agglomerative Clustering on all shows.
5. Compared both methods with a cross-table.
6. Re-ran K-Means without `n_countries`.

## Results
| Group | Shows | Avg seasons | Avg year | Avg maturity | Avg countries | Kids' TV tag |
|---|---|---|---|---|---|---|
| 0: Mostly adult and teen | 1586 | 1.4 | 2017.0 | 2.5 | 1.1 | 0.9% |
| 1: Young audience | 596 | 1.7 | 2016.0 | 0.5 | 1.1 | 58.9% |
| 2: Long-running | 160 | 6.3 | 2010.4 | 2.1 | 1.1 | 8.8% |
| 3: Multi-country | 66 | 2.0 | 2013.9 | 1.2 | 3.5 | 51.5% |

- Without scaling, `release_year` dominates the distance calculation.
- K-Means and Ward place about 77% of shows in matching groups.
- Without `n_countries`, group sizes are 1594, 593, 162 and 59.

## Limitations
The data describes catalogue listings, not viewing behaviour, so the groups should not be used to predict popularity or viewer preferences. The inertia curve has no sharp elbow, so K = 4 is a practical choice.

## Skills Used
- **Python:** functions, loops, dictionaries
- **Pandas and NumPy:** filtering, missing values, grouping, cross-tabulation
- **Feature engineering:** regular expressions, ordinal mapping, counting tags
- **Preprocessing:** feature scaling
- **Unsupervised machine learning:** K-Means, elbow method, hierarchical clustering
- **Visualisation:** Matplotlib dendrogram
- **Analysis:** interpreting clusters and communicating limitations

## Tech Stack
Python, Pandas 2.2.3, NumPy 2.4.6, scikit-learn 1.6.1, SciPy, Matplotlib, Jupyter / Google Colab

## How to Run
1. `pip install pandas numpy matplotlib scikit-learn scipy jupyter`
2. Place `netflix_titles.csv` next to the notebook.
3. In the notebook, change the path `/content/netflix_titles.csv` to `netflix_titles.csv` (not needed on Colab if you upload the file to `/content`).
4. Run all cells.
