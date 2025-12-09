# Global-instagram-influencers-performance-dashboard
📊 Global Instagram Influencers Analytics Dashboard

Python + Power BI + DAX

This project analyzes Instagram’s top influencers and builds a complete interactive dashboard to understand insights related to followers, engagement rates, likes, and posting behavior.

🚀 Project Overview

This project performs:

Data Cleaning

Feature Conversion

Exploratory Data Analysis

Data Modeling

Power BI Dashboard Creation

The dataset contains influencer details like country, category, followers, likes, engagement, etc.

🐍 Python Work (Data Cleaning + EDA)
✔ Cleaning "K, M, B" values

Converted columns like followers, posts, avg_likes using this function:

def convert_num(x):
    if isinstance(x, str):
        x = x.lower().replace(",", "").strip()
        if x.endswith('k'):
            return float(x.replace('k','')) * 1e3
        elif x.endswith('m'):
            return float(x.replace('m','')) * 1e6
        elif x.endswith('b'):
            return float(x.replace('b','')) * 1e9
        elif x.endswith('%'):
            return float(x.replace('%','')) / 100
        else:
            return pd.to_numeric(x, errors='coerce')
    return x

✔ Columns Cleaned

posts

followers

avg_likes

60_day_eng_rate

new_post_avg_like

total_likes

✔ EDA Steps

Missing values analysis

Outlier detection

Distribution of followers

Category-wise engagement rate

Country-level influencer analysis

Correlation study

📐 Power BI Modeling

Created a separate dimension table:

DimCountry = DISTINCT(Insta_Influencers[country])


Relationship:

DimCountry (1) → Insta_Influencers (∞)

📊 Power BI Dashboard Report

Includes:

🔹 KPI Cards

Total Followers

Avg Engagement Rate

Total Posts

Avg Likes

🔹 Visuals

Top 10 Influencers by Followers

Category-wise Influence

Country-wise Influencer Count

Engagement Rate Distribution

Followers vs Likes Scatter Plot

Donut Chart: Category Share

🔹 Filters/Slicers

Country

Category

Creator

🛠 Tools & Technologies

Python (Pandas, NumPy, Matplotlib)

Power BI

DAX

Excel

📁 Folder Structure
├── data/
│   └── influencers.csv
│
├── python/
│   ├── cleaning_script.py
│   └── eda.ipynb
│
├── powerbi/
│   └── Insta_Dashboard.pbix
│
└── README.md

📌 Results & Insights

USA & India dominate influencer presence

Some influencers show extremely high engagement despite fewer followers

Categories such as Models, Artists, and Athletes show strong metrics

Posting frequency does not always correlate with engagement
