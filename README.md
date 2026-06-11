# 🎬 Netflix Titles — Exploratory Data Analysis

> **Synent Internship | Task 3 | Author: Lavkumarjha**

![Python](https://img.shields.io/badge/Python-3.10-blue?style=flat-square&logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat-square&logo=jupyter)
![Pandas](https://img.shields.io/badge/Pandas-2.1.4-green?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-0.13.2-teal?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-red?style=flat-square)

---

## 📌 Problem Statement

Netflix hosts thousands of Movies and TV Shows from across the globe.
This project performs a complete **Exploratory Data Analysis (EDA)** on the Netflix Titles
Dataset to uncover:

- What type of content does Netflix focus on?
- Which countries produce the most content?
- How has the library grown over time?
- What genres and ratings dominate the platform?
- What are the typical durations for Movies and TV Shows?

These insights are presented with professional visualizations and business-grade conclusions.

---

## 📂 Dataset Information

| Detail | Value |
|---|---|
| **Name** | Netflix Movies and TV Shows |
| **Source** | [Kaggle — Shivam Bansal](https://www.kaggle.com/datasets/shivamb/netflix-shows) |
| **Records** | ~8,807 titles |
| **Features** | 12 columns |
| **Time Range** | 1925 – 2021 |
| **File** | `netflix_titles.csv` |

### Column Descriptions

| Column | Description |
|---|---|
| `show_id` | Unique identifier |
| `type` | Movie or TV Show |
| `title` | Title of the content |
| `director` | Director(s) |
| `cast` | Lead cast members |
| `country` | Country of production |
| `date_added` | Date added to Netflix |
| `release_year` | Original release year |
| `rating` | Audience rating (TV-MA, PG-13, etc.) |
| `duration` | Runtime (minutes / seasons) |
| `listed_in` | Genre(s) |
| `description` | Short synopsis |

---

## 🛠️ Technologies Used

| Tool | Purpose |
|---|---|
| Python 3.10 | Primary programming language |
| Jupyter Notebook | Development environment |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Base visualizations |
| Seaborn | Statistical visualizations |
| Missingno | Missing value visualization |

---

## 📁 Project Structure

```
synent-task3-netflix-eda-lavkumarjha/
│
├── netflix_eda.ipynb          ← Main analysis notebook (start here)
├── README.md                  ← Project documentation
├── requirements.txt           ← Python dependencies
│
├── dataset/
│   └── netflix_titles.csv     ← Dataset (download from Kaggle)
│
└── visuals/
    ├── 01_missing_values.png
    ├── 02_content_type.png
    ├── 03_content_growth.png
    ├── 04_monthly_heatmap.png
    ├── 05_top_countries.png
    ├── 06_ratings.png
    ├── 07_top_genres.png
    ├── 08_release_year.png
    ├── 09_genre_trends.png
    ├── 10_movie_duration.png
    ├── 11_tv_seasons.png
    └── 12_rating_type.png
```

---

## ⚙️ Installation & Setup

### Step 1: Clone the Repository
```bash
git clone git clone https://github.com/Lavkumarjha/synent-task3-studentperformanceprediction-lavkumarjha.git
cd synent-task3-netflix-eda-lavkumarjha
```

### Step 2: Create Virtual Environment (Recommended)
```bash
python -m venv venv
source venv/bin/activate        # Mac/Linux
venv\Scripts\activate           # Windows
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Download the Dataset
1. Visit: https://www.kaggle.com/datasets/shivamb/netflix-shows
2. Download `netflix_titles.csv`
3. Place it in the `dataset/` folder

### Step 5: Launch Jupyter Notebook
```bash
jupyter notebook netflix_eda.ipynb
```

---

## 🚀 Usage

Run all cells in `netflix_eda.ipynb` sequentially from top to bottom.

Each section is self-contained with:
- Clear markdown explanations
- Commented code blocks
- Observations after every visualization
- Business insights for each finding

All charts are automatically saved to the `visuals/` folder.

---

## 📊 Project Workflow

```
1. Problem Statement
        ↓
2. Dataset Understanding
        ↓
3. Data Cleaning
   • Remove duplicates
   • Handle missing values
   • Fix data types
   • Feature engineering
        ↓
4. Exploratory Data Analysis
   • Content type distribution
   • Growth over time
   • Monthly patterns (heatmap)
   • Country-wise analysis
   • Ratings distribution
   • Genre analysis
   • Release year distribution
   • Genre trends over time
   • Movie duration analysis
   • TV show seasons analysis
   • Ratings × content type
        ↓
5. Conclusions & Future Scope
```

---

## 📈 Key Results

### Data Cleaning
- ✅ 0 duplicate rows removed
- ✅ Missing `director` (30%) → filled as 'Unknown'
- ✅ Missing `country` (10%) → filled as 'Unknown'
- ✅ `date_added` converted to datetime
- ✅ Duration split into value + unit
- ✅ New features: `year_added`, `month_added`, `primary_country`

## Personal Observations

While analyzing the Netflix dataset, I initially expected TV Shows to make up a larger portion of the catalog because many popular Netflix originals are series. However, the data showed that movies still dominate the platform.

Another interesting observation was the strong growth in content additions between 2016 and 2019. This highlighted how aggressively Netflix expanded its library during that period.

I was also surprised by the large number of titles categorized as International Movies, which reflects Netflix's increasing focus on global audiences.

## Challenges Faced

- Handling missing values in columns such as director and country.
- Extracting useful information from the duration column because movies and TV shows use different formats.
- Interpreting genre information since many titles belong to multiple categories simultaneously.
  
### Analysis Results
| Metric | Finding |
|---|---|
| Content split | 69% Movies, 31% TV Shows |
| #1 country | United States (3,000+ titles) |
| #1 rating | TV-MA (Mature Audiences) |
| #1 genre | International Movies |
| Peak addition year | 2019 |
| Avg movie duration | ~99 minutes |
| Shows with 1 season | ~65% |

---

## 💡 Key Insights

1. **Netflix is movie-heavy** but strategically shifting toward TV Shows for retention
2. **Adults are the primary audience** — TV-MA dominates all ratings
3. **International content is the fastest-growing genre** — global-first strategy
4. **Content peaks in Jan, Jul, Dec** — aligned with seasonal viewing habits
5. **Most shows are cancelled after 1 season** — data-driven production decisions
6. **Movies run 90–100 minutes** — optimized for streaming attention spans
7. **COVID caused a 2020 content slowdown** — production-dependent risk exposed
8. **India & South Korea are rising** in content contribution

---

## 🔭 Future Improvements

- [ ] NLP sentiment analysis on description text
- [ ] Content-based recommendation system using TF-IDF
- [ ] Time-series forecasting for content additions (ARIMA)
- [ ] Competitor comparison (Netflix vs Disney+ vs Amazon Prime)
- [ ] Director network graph analysis
- [ ] Dashboard using Streamlit or Plotly Dash

---

## 🎯 Learning Outcomes

During this project, I gained hands-on experience in Exploratory Data Analysis (EDA) using Python. I worked with real-world data and learned how to clean datasets, handle missing values, perform feature engineering, and create meaningful visualizations using Pandas, Matplotlib, and Seaborn.

One of the key challenges I faced was organizing project files correctly and ensuring that the dataset was loaded properly during execution. Solving these issues helped me better understand project structure, file management, and the complete workflow of a data analysis project.

This project also improved my ability to interpret data, identify trends and patterns, and present findings in a clear and structured manner. Overall, it strengthened my practical understanding of data analysis and increased my confidence in working with real-world datasets.

---

## 👤 Author

**Lavkumarjha**  
B.Tech — Artificial Intelligence & Machine Learning  
Synent Internship | Task 3

- 📧 [lavkumarjha88official@gmail.com](mailto:lavkumarjha88official@gmail.com)
- 💼 [LinkedIn](https://www.linkedin.com/in/lavkumarjha)
- 🐙 [GitHub] https://github.com/Lavkumarjha

---

## 📄 License

This project is licensed under the MIT License.  
Dataset is publicly available on Kaggle under its respective license.

---

*⭐ If you found this project helpful, please give it a star on GitHub!*
