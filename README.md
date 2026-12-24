# 🎬 OTT Viewer Engagement & Retention Risk Analysis

**Exploratory Data Analysis | Python | Pandas | NumPy | Data Visualization**

---

## 📌 Project Overview

This project focuses on analyzing viewer engagement patterns, episode-level viewing behavior, and drop-off risk in an Over-The-Top (OTT) streaming platform environment.

The objective is to identify content characteristics and viewing patterns associated with higher engagement and potential episode drop-offs using Exploratory Data Analysis (EDA), statistical summaries, and data visualization.

This project uses a **synthetic OTT dataset** designed for educational and portfolio purposes. It does not contain actual or proprietary Hotstar viewer data. Hotstar is used only as the business case scenario.

## 🎯 Business Problem

OTT platforms need to understand how viewers interact with streaming content to improve content performance and viewing experiences.

This project investigates the following business questions:

- Which genres have higher average viewer engagement?
- Which episodes show higher drop-off rates?
- How do pacing, hook strength, and cognitive load relate to watch percentage?
- Which content categories show higher retention risk?
- What insights can help improve content strategy and viewer experience?

## 🎯 Project Objectives

- Perform structured Exploratory Data Analysis.
- Identify viewer engagement and drop-off patterns.
- Analyze genre-wise and episode-wise performance.
- Examine relationships between content characteristics and viewer engagement.
- Calculate a custom weighted engagement score.
- Categorize episodes based on retention risk.
- Generate actionable business insights and recommendations.

## 📂 Dataset Information

| Dataset Attribute | Details                               |
| ----------------- | ------------------------------------- |
| Dataset Name      | OTT_Viewer_DropOff_Retention_Risk.csv |
| Total Records     | 33,200                                |
| Total Features    | 22                                    |
| Analysis Level    | Episode-level                         |
| Dataset Type      | Synthetic OTT Dataset                 |

### 🔍 Key Features

| Feature              | Description                    |
| -------------------- | ------------------------------ |
| show_id              | Unique content identifier      |
| title                | Show or episode title          |
| genre                | Content genre                  |
| episode_duration_min | Episode duration               |
| pacing_score         | Episode pacing indicator       |
| hook_strength        | Strength of opening hook       |
| dialogue_density     | Dialogue intensity             |
| visual_intensity     | Visual stimulation level       |
| avg_watch_percentage | Average percentage watched     |
| pause_count          | Number of pauses               |
| rewind_count         | Number of rewinds              |
| skip_intro           | Intro skipping indicator       |
| cognitive_load       | Cognitive complexity indicator |
| drop_off             | Episode drop-off indicator     |
| drop_off_probability | Estimated drop-off probability |
| retention_risk       | Retention risk category        |

## 🛠️ Technology Stack

- 🐍 Python
- 🐼 Pandas
- 🔢 NumPy
- 📊 Matplotlib
- 📈 Seaborn
- 📓 Jupyter Notebook
- 🐙 Git & GitHub

## 🔄 Project Workflow

1. 📥 Data Loading and Inspection
2. 🧹 Data Cleaning and Quality Checks
3. 📊 Exploratory Data Analysis
4. 📉 Univariate and Numerical Analysis
5. 🎭 Genre-wise Engagement Analysis
6. 🚨 Episode Drop-off Analysis
7. ⭐ Engagement Score Calculation and Analysis
8. 🎯 Retention Risk Analysis
9. 🎬 Hook Strength and Pacing Analysis
10. 🧠 Cognitive Load Analysis
11. 📺 Season-wise and Episode-wise Performance
12. 🔗 Correlation Analysis
13. 💡 Business Insights and Recommendations

## 📊 Key Analytical Areas

- Viewer engagement distribution
- Genre-wise performance comparison
- Episode drop-off patterns
- Watch percentage analysis
- Content pacing and hook strength
- Cognitive load and viewer attention patterns
- Retention risk distribution
- Correlation between numerical variables
- Identification of high-performing and low-performing content

## ⭐ Custom Engagement Score

A custom weighted engagement score was developed using four content and viewing-related indicators:

- Average Watch Percentage
- Hook Strength
- Pacing Score
- Visual Intensity

The score helps compare engagement patterns across different genres and episodes.

**Note:** This is a project-defined analytical metric, not a standardized OTT industry metric.

## 💼 Business Value

This analysis demonstrates how data analytics can help OTT businesses:

- Understand content engagement patterns.
- Identify episodes associated with higher drop-off.
- Compare genre-level content performance.
- Explore content characteristics linked to viewer attention.
- Identify content that may require further investigation.
- Support data-informed content optimization strategies.

## ⚠️ Project Limitations

- The dataset is synthetic and does not represent actual Hotstar data.
- No individual viewer identifier is available.
- Individual-level customer churn prediction cannot be performed using this dataset.
- Correlation does not establish causation.
- Retention risk categories are analytical indicators, not confirmed business outcomes.

## 🚀 Future Improvements

- Integrate real-world OTT viewing datasets.
- Perform viewer-level behavioral analysis using user identifiers.
- Develop Machine Learning models for episode drop-off prediction.
- Build an interactive Streamlit analytics dashboard.
- Explore content recommendation and retention optimization strategies.

## 📁 Repository Structure

```text
OTT_Viewer_Engagement_EDA_project/
│
├── data/
│   └── OTT_Viewer_DropOff_Retention_Risk.csv
│
├── outputs/
│   ├── charts/
│   └── reports/
│
├── Hotstar_Viewer_Engagement_EDA.ipynb
├── README.md
└── .gitignore
```

## ⚙️ How to Run the Project

### 1️⃣ Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2️⃣ Navigate to the Project Folder

```bash
cd OTT_Viewer_Engagement_EDA_project
```

### 3️⃣ Create a Virtual Environment (Optional)

```bash
python3 -m venv .venv
```

### 4️⃣ Activate the Virtual Environment

**For macOS:**

```bash
source .venv/bin/activate
```

### 5️⃣ Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn notebook
```

### 6️⃣ Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Hotstar_Viewer_Engagement_EDA.ipynb` and run the notebook cells.

👩‍💻 Author

Neetu Goyal

Aspiring Data Scientist | Python | Data Analytics | Exploratory Data Analysis

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.

**Built with Python, curiosity, and data-driven thinking.** 🚀
