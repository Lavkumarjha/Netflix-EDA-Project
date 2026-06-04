# 📦 Project Deliverables — Netflix EDA
### Synent Internship | Task 1 | Lavkumar

---

# SECTION A — GITHUB REPOSITORY GUIDE

## Recommended Repository Name
```
synent-task1-netflix-eda-lavkumar
```

## Commit Message Suggestions

Use these commit messages in order as you build the project:

```bash
git commit -m "init: project structure and requirements.txt"
git commit -m "data: add netflix_titles.csv to dataset folder"
git commit -m "notebook: add title, problem statement, dataset description"
git commit -m "cleaning: handle missing values and data type conversions"
git commit -m "eda: add content type distribution analysis and chart"
git commit -m "eda: add content growth over time area chart"
git commit -m "eda: add monthly heatmap and country analysis"
git commit -m "eda: add ratings, genre, release year visualizations"
git commit -m "eda: add duration and TV seasons analysis"
git commit -m "docs: complete README with results and setup instructions"
git commit -m "final: add conclusions, future scope, and all visuals"
```

## GitHub Repository Description
```
🎬 Netflix Titles EDA — Complete Exploratory Data Analysis of Netflix's 
content library using Python, Pandas, Matplotlib & Seaborn. 
Covers content types, genre trends, country analysis, ratings & growth patterns.
| Synent Internship Task 1
```

## GitHub Topics / Tags to Add
```
netflix  eda  data-analysis  python  pandas  matplotlib  seaborn
exploratory-data-analysis  data-science  internship  jupyter-notebook
data-visualization  netflix-dataset
```

---

# SECTION B — 2-MINUTE VIDEO PRESENTATION SCRIPT

**[Speaker: Lavkumar | Duration: ~2 minutes]**

---

**[INTRO — 0:00 to 0:15]**

"Hello everyone! My name is Lavkumar, a B.Tech student specializing in
Artificial Intelligence and Machine Learning. Today I'm presenting my
first internship project for Synent — an Exploratory Data Analysis of
the Netflix Titles Dataset."

---

**[PROBLEM STATEMENT — 0:15 to 0:30]**

"Netflix is one of the world's largest streaming platforms with over
8,800 titles. The goal of this project was to analyze this dataset and
answer key business questions — like what type of content Netflix
focuses on, which countries contribute the most, how the library has
grown, and what genres and ratings dominate the platform."

---

**[DATASET OVERVIEW — 0:30 to 0:45]**

"The dataset was sourced from Kaggle, originally compiled by Shivam Bansal.
It contains 8,807 titles with 12 columns including type, country, rating,
genre, duration, and date added. Before analysis, I performed data cleaning —
handling missing values in director, cast, and country columns, converting
date columns to datetime format, and engineering new features like
year added and primary country."

---

**[KEY FINDINGS — 0:45 to 1:30]**

"Let me walk you through the most interesting findings:

First — Netflix's library is approximately 69% Movies and 31% TV Shows.
Despite the global success of Netflix series, movies still dominate the catalogue.

Second — The United States is the top content-producing country, but India
and South Korea are growing rapidly — reflecting Netflix's global content strategy.

Third — TV-MA, which means Mature Audiences, is the most common rating.
Netflix clearly targets adult viewers as its primary audience.

Fourth — International Movies is now the number one genre, confirming
Netflix's shift to a global-first content approach.

Fifth — Content additions peaked in 2019 and dropped in 2020 due to
COVID-19 disrupting production pipelines worldwide.

Sixth — About 65% of Netflix TV shows have only one season, which
reflects Netflix's data-driven decision to cancel underperforming shows early."

---

**[CONCLUSION — 1:30 to 1:50]**

"In conclusion, this EDA reveals Netflix as a mature-audience-focused,
globally expanding, movie-heavy platform that uses data to drive
content decisions. The project demonstrates a complete data science
workflow — from raw data cleaning through professional visualization
to business-grade insights."

---

**[OUTRO — 1:50 to 2:00]**

"You can find the complete Jupyter Notebook, README, and all visualizations
on my GitHub repository: synent-task1-netflix-eda-lavkumar.
Thank you for watching!"

---

---

# SECTION C — LINKEDIN POST

---

🎬 **Just completed my first Data Science internship project — Netflix EDA!**

As part of my Synent internship, I performed a complete **Exploratory Data
Analysis** on the Netflix Titles Dataset (8,800+ titles) using Python,
Pandas, Matplotlib, and Seaborn.

📊 **What I analyzed:**
✅ Movies vs TV Shows distribution
✅ Content growth from 2008 to 2021
✅ Top 15 countries by content volume
✅ Genre trends over time
✅ Ratings and audience targeting
✅ Movie duration and TV show seasons patterns

🔍 **3 Surprising Insights I discovered:**

1️⃣ **Netflix is 69% Movies** — despite the global success of series like
Stranger Things, the library is still movie-dominant

2️⃣ **65% of TV Shows have just 1 season** — Netflix cancels shows early
based on viewership data. Cold? Maybe. Smart business? Absolutely.

3️⃣ **International Movies is now the #1 genre** — K-dramas, Indian films,
and Spanish thrillers are reshaping what "Netflix content" means globally

🛠️ **Skills I practiced:**
→ Real-world data cleaning (missing values, type conversions, feature engineering)
→ Professional chart design with custom Netflix-themed dark mode visuals
→ Translating data patterns into business insights
→ Writing clean, documented, reproducible code

This project pushed me to think beyond just "make a chart" — every visualization
needed a business-grade explanation. That's what data science is really about.

🔗 Full project on GitHub: [your repo link here]

I'm open to feedback, suggestions, and connections from the data community! 🙌

---

#DataScience #EDA #Netflix #Python #Pandas #Matplotlib #Seaborn
#MachineLearning #DataAnalysis #Internship #AIML #BTech
#DataVisualization #JupyterNotebook #StudentProject #Synent

---

---

# SECTION D — INTERVIEW QUESTIONS & ANSWERS

## 🔷 Technical Concepts

---

**Q1. What is Exploratory Data Analysis and why is it important?**

**Answer:**
EDA is the process of investigating a dataset to understand its structure,
patterns, anomalies, and relationships before applying any formal modeling.
It's important because:
- It reveals data quality issues (missing values, outliers, incorrect types)
- It guides feature selection for modeling
- It generates hypotheses and business insights from raw data
- It prevents "garbage in, garbage out" — bad data produces bad models

In this project, EDA helped us understand Netflix's content strategy without
building any ML model — pure statistical and visual analysis.

---

**Q2. How did you handle missing values in this project?**

**Answer:**
I first quantified missing values using `df.isnull().sum()` and calculated
the percentage missing per column. Then I applied domain-appropriate strategies:

- `director` (30% missing) → filled with 'Unknown'  
  *Reason: Many Netflix titles are licensed content without credited directors.*
- `cast` (10% missing) → filled with 'Not Listed'
- `country` (10% missing) → filled with 'Unknown'
- `rating` (<1% missing) → filled with 'Not Rated' (a valid Netflix category)
- `date_added` → converted to datetime; NaT values handled during groupby

I did NOT drop rows because this would have removed 30% of the dataset —
unacceptable for a meaningful analysis.

---

**Q3. What is the difference between `fillna()` and `dropna()`? When do you use each?**

**Answer:**
- `fillna(value)` — replaces missing values with a specified value (mean,
  median, mode, or a placeholder string). Use when the missing data is
  recoverable or when dropping would lose too much data.
- `dropna()` — removes rows or columns with missing values. Use when:
  - Missing data is < 5% of the dataset
  - The missing rows are not representative of the population
  - The column itself is missing more than 50–60% of values

In this project, `fillna()` was used throughout because `dropna()` would
have eliminated ~30% of rows due to the director column.

---

**Q4. Why did you extract `year_added` and `month_added` from `date_added`?**

**Answer:**
The `date_added` column was stored as a raw string like "September 25, 2021".
To perform time-series analysis (content growth over years, monthly patterns),
I needed numeric time components. Steps:
1. Convert string → datetime using `pd.to_datetime()`
2. Extract `.dt.year` → `year_added`
3. Extract `.dt.month` → `month_added`  
4. Extract `.dt.strftime('%B')` → `month_name` (human-readable)

This is called **feature engineering from datetime** — a standard preprocessing step.

---

**Q5. What does `.str.split(',').explode()` do in genre analysis?**

**Answer:**
The `listed_in` column contains values like "Dramas, International Movies, Thrillers"
— multiple genres in one cell separated by commas.

- `.str.split(',')` → converts each cell into a Python list of genres
- `.explode()` → converts each list item into its own row

Example:
```
Before: ["Dramas, Thrillers"]    → 1 row
After:  ["Dramas"], ["Thrillers"] → 2 rows
```

This lets us count each genre individually instead of counting the combined string.
Without this step, "Dramas, International Movies" and "Dramas" would be counted
as different genres.

---

**Q6. What is a KDE plot and why did you use it for movie duration?**

**Answer:**
KDE (Kernel Density Estimate) is a smoothed probability density curve that
shows the underlying distribution of data. Unlike a histogram (which depends
on bin width), KDE is continuous and shows the true shape of the distribution.

In this project, I overlaid KDE on the movie duration histogram to:
- Confirm the distribution shape (approximately normal)
- Find the peak (mode) of movie durations more precisely
- Compare the distribution to a normal curve visually

The result showed that Netflix movies cluster around 90–100 minutes,
confirming an industry-standard runtime preference.

---

**Q7. What is a heatmap and when is it useful?**

**Answer:**
A heatmap represents data in a 2D grid where cell color encodes a numeric value.
It's useful for:
- Correlation matrices (identifying feature relationships)
- Time-based patterns (year × month grids like in this project)
- Missing value patterns (missingno library)

In this project, the monthly heatmap (year × month) revealed that January,
July, and December are peak months for Netflix content additions — a seasonal
pattern not obvious from line charts.

---

**Q8. How did you ensure your visualizations were professional?**

**Answer:**
I applied several professional design practices:
1. **Custom theme** — Netflix-branded dark mode with hex color codes (#E50914 red)
2. **Consistent color palette** — same red gradient across all charts
3. **Annotations** — arrows and labels pointing to key data points
4. **Proper labels** — every axis has a title, every chart has a main title
5. **Grid lines** — subtle grid at 0.3 alpha for readability without clutter
6. **Spine removal** — top and right spines removed for a cleaner look
7. **Value labels** — bar values printed above/beside each bar
8. **Tight layout** — `plt.tight_layout()` prevents label cutoff
9. **DPI control** — 120 DPI for sharp export quality

---

## 🔷 Project-Based Questions

---

**Q9. What was the most surprising insight in your analysis?**

**Answer:**
The most surprising finding was that approximately **65% of Netflix TV shows
have only 1 season**. My initial assumption was that most successful shows
would be renewed multiple times. However, the data reveals that Netflix uses
a very aggressive data-driven cancellation policy.

This connects to a well-known Netflix business practice: they analyze
completion rates, engagement hours, and subscriber retention per show.
If a show doesn't perform in its first season, it's cancelled. This explains
why Netflix produces many limited series and mini-series formats —
they carry no renewal risk while still generating buzz.

---

**Q10. If the missing values in `country` were not filled but dropped, how would that affect the analysis?**

**Answer:**
Dropping the ~10% of rows with missing country data would:
1. Bias the top-countries chart — since unknown countries might disproportionately
   represent specific regions (e.g., small countries without Netflix local offices)
2. Reduce the dataset by ~800 rows — reducing statistical reliability
3. Potentially undercount international content if the missing countries are
   non-US productions

By filling with 'Unknown' and excluding 'Unknown' only during country-specific
charts, we preserve the full dataset for other analyses while keeping the
country chart clean.

---

**Q11. How would you extend this project into a Machine Learning task?**

**Answer:**
Several ML extensions are possible:

1. **Content Recommendation (Unsupervised)**  
   Use TF-IDF on genres + description to build a cosine similarity matrix.
   Output: "If you liked Movie A, you'll like Movie B."

2. **Rating Prediction (Classification)**  
   Predict a title's rating (TV-MA, PG-13, etc.) using features like country,
   genre, release year, and duration. Model: Random Forest or Logistic Regression.

3. **Duration Prediction (Regression)**  
   Predict movie runtime from genre, country, and release year.

4. **Time-Series Forecasting**  
   Use ARIMA or Prophet to forecast content additions for future years.

For any ML task, the EDA done in this project is Step 1 — it informs which
features are useful and how to preprocess them.

---

**Q12. Why did you use `value_counts().head(15)` for countries and genres? What's the risk?**

**Answer:**
`value_counts().head(15)` selects the top 15 most frequent values. This is
a valid approach for overview analysis because:
- It avoids overcrowded charts with hundreds of bars
- It highlights the most impactful categories

**Risk:** The "long tail" of less common values is hidden. For example,
many small countries each with 20–50 titles collectively represent significant
international content — but they don't appear in the top 15.

**Mitigation:** For a deeper analysis, I would group the bottom 85% as
"Other" and show it as a separate bar — maintaining completeness while
keeping the chart readable.

---

**Q13. What does `pd.to_datetime(errors='coerce')` do?**

**Answer:**
`errors='coerce'` tells pandas: "If a value cannot be converted to datetime
format, replace it with `NaT` (Not a Time — pandas equivalent of NaN for dates)
instead of throwing an error."

This is essential because the `date_added` column had:
- Properly formatted dates: "September 25, 2021" ✅
- Some missing/malformed entries ❌

Without `errors='coerce'`, a single bad entry would crash the entire
conversion. With it, bad values become NaT and can be handled later with
`dropna()` or `fillna()`.

---

**Q14. What is the difference between `df.info()` and `df.describe()`?**

**Answer:**

| Method | What it shows |
|---|---|
| `df.info()` | Column names, non-null counts, data types, memory usage |
| `df.describe()` | Statistical summary: count, mean, std, min, 25%, 50%, 75%, max |

`df.info()` → **structural view** (is the data complete? what types are being used?)  
`df.describe()` → **distributional view** (what are the central tendency and spread?)

In this project, `df.info()` was used to catch the string type of `date_added`
(which needed datetime conversion). `df.describe(include='all')` showed that
`release_year` ranged from 1925 to 2021 — useful for deciding histogram bounds.

---

**Q15. How would you present this project in a non-technical business meeting?**

**Answer:**
I would focus on 3–4 key insights without mentioning code:

*"We analyzed Netflix's entire content library of 8,800 titles and found:*

*First, Netflix heavily targets adult viewers — over half the content is rated
for mature audiences only. This is a deliberate brand positioning against
family-focused competitors like Disney+.*

*Second, Netflix's content is becoming more global. International content is
now the largest genre category, with India and South Korea as the fastest-growing
contributors. This explains why Netflix has been investing in Bollywood and K-drama productions.*

*Third, Netflix's strategy involves heavy content addition in January, July, and December.
These are high-churn periods — when subscriptions are at risk — so content releases are
timed to keep subscribers from cancelling.*

*Finally, the data shows Netflix is quite aggressive in cancelling shows. Most TV shows
have only one season, which keeps production costs manageable while maintaining a perception
of a large, diverse library."*

---

*End of Deliverables Document*  
*Project: synent-task1-netflix-eda-lavkumar | Author: Lavkumar | Synent Internship Task 1*
