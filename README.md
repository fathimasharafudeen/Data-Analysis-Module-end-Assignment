# Social Media Engagement Analytics (Python for Data Analysis)

Module-End Assignment 5, Data Analytics (DA).
An end-to-end analysis of social media engagement data using Python: data cleaning, exploration, wrangling, statistics, visualization and final insights.

## Files

| File | Description |
|---|---|
| `Module_end_Assignment.ipynb` | Main notebook with all code, outputs, plots and the written summary |
| `social_media_engagement_5000.csv` | Dataset (5,000 posts, 19 columns) |
| `README.md` | This file |

## Dataset

5,000 social media posts from 10 countries, posted between Jan 2022 and Dec 2023.

| Group | Columns |
|---|---|
| User | `user_id`, `age`, `gender`, `country`, `follower_count`, `is_verified` |
| Post | `post_id`, `post_type`, `post_category`, `posted_at`, `hashtags`, `device_type`, `sentiment` |
| Engagement | `likes`, `comments`, `shares`, `watch_time_sec`, `impression_count`, `engagement_rate` |

## How to Run

1. Open `Module_end_Assignment.ipynb` in Google Colab or Jupyter Notebook.
2. Upload `social_media_engagement_5000.csv` to the same folder (in Colab, use the Files panel on the left).
3. Run all cells from top to bottom (`Runtime > Run all` in Colab, or `Kernel > Restart & Run All` in Jupyter).

**Libraries used:** pandas, numpy, scipy, matplotlib, seaborn, plotly

## What the Notebook Covers

**Task 1: Data Import & Setup**
Loaded the CSV with Pandas, converted `posted_at` to datetime, and used a NumPy array for a basic calculation (average likes).

**Task 2: Data Cleaning**
- Found 150 missing values each in `age`, `gender`, `likes`, `comments`, `shares` and `sentiment`.
- Filled numeric columns with the median and categorical columns with the mode.
- Checked for duplicates (none found).
- Standardised text labels (trimmed spaces, lowercase).
- Clipped negative values to zero (none were present).
- Extracted `hashtag_count` from the `hashtags` column.

**Task 3: Data Exploration**
`head()`, `tail()`, `shape`, `columns`, `info()`, `describe()`, `value_counts()`, `unique()`, `nunique()`, a correlation matrix and `groupby()` summaries.

**Task 4: Data Wrangling**
Created `engagement_score` (likes + 2 x comments + 3 x shares), log-transformed metrics, and date features. Used `merge`, `concat` and multi-level `groupby` (post type, country, sentiment).

**Task 5: Statistical Analysis**
Mean, median, mode, standard deviation, variance, percentiles, skewness and kurtosis for likes, comments, shares, watch time, engagement rate and followers. Also a 95% confidence interval, Welch's t-test (verified vs standard), one-way ANOVA (post types) and Pearson/Spearman correlation.

**Task 6: Data Visualization**

| Library | Plots |
|---|---|
| Matplotlib | Scatter (likes vs impressions), line (daily engagement trend), bar (posts by category), pie (gender), histogram (age) |
| Seaborn | Count plot, bar plot, box plot, violin plot, pair plot, heatmap, swarm plot |
| Plotly | Interactive bar chart (avg engagement rate by category) |

**Final Insights**
Content performance, user trends, behavioral insights and sentiment analysis, followed by a one-page written summary at the end of the notebook.

## Key Findings

- Image posts and music content have the highest average engagement score, but gaps are small (about 1 to 3%).
- Brazil and Australia show the highest average engagement rate, but this comes from a few extreme values; medians are about 0.25 for every country.
- Verified accounts do not outperform standard accounts (t-test p = 0.725).
- Age has almost no relationship with engagement (correlation about -0.03).
- Tuesday has the most impressions; mobile has the longest average watch time (a gap of about 3% over other devices).
- Negative posts score slightly higher on engagement than positive or neutral posts.
- Overall, engagement is spread very evenly across groups, and most differences are not statistically significant.

## Limitations

- The dataset has dates only, with no clock time, so "best time of day" was analysed using day of week and month instead.
- `engagement_rate` has extreme outliers (max about 191 vs median about 0.25). These were kept, and medians are reported alongside means.
- Missing `sentiment` values were filled with the most common label (positive), which slightly inflates that category.
- Pair plot and swarm plot use a 500-row random sample for speed and readability.
