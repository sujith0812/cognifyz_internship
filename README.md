# Cognifyz Data Analytics Internship

**Restaurant Data Analysis | Python | Data Visualization**

This repository contains my work and practical assignments completed as part of the **Cognifyz Data Analytics Internship Program**.

The project focuses on analyzing restaurant data to identify trends, understand customer ratings, explore geographical distributions, and evaluate restaurant performance through Python-based data analysis and visualization.

## Project Overview

The analysis is divided into two levels, covering different aspects of restaurant data.

### Level 1 – Exploratory Data Analysis

| Task | Analysis |
|---|---|
| Task 1 | Top 3 Most Common Cuisines |
| Task 2 | City-wise Restaurant Analysis |
| Task 3 | Price Range Distribution |
| Task 4 | Online Delivery Analysis |

**Key Highlights:**
- Identified the most common cuisines and their restaurant percentages.
- Analyzed cities based on restaurant counts and average ratings.
- Examined restaurant distribution across different price ranges.
- Compared online delivery availability and restaurant ratings.
- Explored the relationship between table booking and online delivery.

### Level 2 – Advanced Data Analysis

| Task | Analysis |
|---|---|
| Task 1 | Restaurant Ratings Analysis |
| Task 2 | Cuisine Combination Analysis |
| Task 3 | Geographic Analysis |
| Task 4 | Restaurant Chain Analysis |

**Key Highlights:**
- Analyzed aggregate rating distributions and customer voting patterns.
- Identified popular cuisine combinations and compared their ratings.
- Explored restaurant locations using latitude and longitude.
- Created geographic distribution maps and heatmaps.
- Identified potential restaurant chains and compared their outlet counts, ratings, and popularity.

## Technologies & Libraries Used

- **Python** – Programming and data analysis
- **Jupyter Notebook** – Interactive analysis environment
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Folium** – Interactive geographic maps
- **HTML** – Interactive heatmap output

## Project Structure

```text
COGNIFYZ_INTERNSHIP/
│
├── Dataset/
│   └── Dataset.csv
│
├── level_1/
│   └── Level_1_Analysis.ipynb
│
├── level_3/
│   └── Level_2_Analysis.ipynb
│
├── output/
│   ├── Level_1_Charts/
│   │   ├── online_delivery_availability.png
│   │   ├── online_delivery_ratings.png
│   │   ├── price_range_distribution.png
│   │   ├── top_10_cities_by_average_rating.png
│   │   ├── top_10_cities_by_restaurants.png
│   │   └── top_3_cuisines.png
│   │
│   └── Level_2_Charts/
│       ├── restaurant_geographic_heatmap.html
│       ├── task1_rating_distribution.png
│       ├── task2_top_10_cuisine_combinations.png
│       ├── task2_top_10_highest_rated_cuisine_combinations.png
│       ├── task3_geographic_distribution.png
│       ├── task3_delhi_ncr_geographic_clusters.png
│       ├── task3_refined_delhi_ncr_distribution.png
│       ├── task3_top_15_cities_restaurant_count.png
│       └── Restaurant Chain Analysis Charts
│
└── README.md
```

## Dataset Information

The project uses a restaurant dataset containing **9,551 restaurant records**.

The dataset includes information related to:
- Restaurant names and locations
- Cuisines
- Aggregate ratings
- Customer votes
- Price ranges
- Online delivery availability
- Table booking availability
- Geographic coordinates

## Selected Analysis Findings

Some notable findings from the analysis include:

- **Top Cuisine:** North Indian, with 3,960 restaurants.
- **Restaurant Concentration:** New Delhi has the highest restaurant count in the dataset, with 5,473 restaurants.
- **Price Range:** Price Range 1 represents the largest segment, accounting for 46.53% of restaurants.
- **Online Delivery:** 25.66% of restaurants offer online delivery.
- **Rating Distribution:** The most common aggregate rating range is 3.0–3.9.
- **Restaurant Chains:** Cafe Coffee Day has the highest outlet count among the identified repeated restaurant names, with 83 outlets.

*These findings describe the available dataset and should not automatically be interpreted as representing the entire restaurant industry.*

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/sujith0812/cognifyz_internship.git
```

### 2. Navigate to the Project Folder

```bash
cd cognifyz_internship
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn folium jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Analysis

Open the notebooks:

- `level_1/Level_1_Analysis.ipynb`
- `level_3/Level_2_Analysis.ipynb`

Run the notebook cells sequentially to reproduce the analysis and visualizations.

## Learning Outcomes

Through this project, I gained practical experience in:

- Data cleaning and preprocessing.
- Exploratory Data Analysis (EDA).
- Handling missing and duplicate values.
- Grouping, filtering, and aggregating datasets.
- Statistical analysis and rating comparisons.
- Geographic data visualization.
- Identifying trends and deriving business insights.
- Communicating analytical findings through visualizations.

## Acknowledgement

I would like to thank **Cognifyz Technologies** for providing the opportunity to work on practical data analytics assignments and strengthen my skills in Python, data analysis, and visualization.

---

**Author:** Sujith

**GitHub:** [@sujith0812](https://github.com/sujith0812)

**Repository:** [Cognifyz Data Analytics Internship](https://github.com/sujith0812/cognifyz_internship)

