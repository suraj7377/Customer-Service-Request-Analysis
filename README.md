# 🚀 Customer Service Request Analysis (NYC 311 Dataset)

![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green?style=for-the-badge&logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-EDA-blueviolet?style=for-the-badge)
![SciPy](https://img.shields.io/badge/SciPy-Statistics-red?style=for-the-badge)

---

# 📌 Project Overview

This project analyzes the **New York City 311 Customer Service Requests Dataset** using Python.

The objective is to clean the data, perform Exploratory Data Analysis (EDA), visualize complaint patterns, analyze response times, and perform statistical testing to discover meaningful insights.

---

# 🎯 Problem Statement

Analyze the NYC 311 Service Request dataset to:

- Understand the dataset
- Perform data cleaning
- Handle missing values
- Analyze complaint patterns
- Visualize complaints across cities
- Calculate request closing time
- Perform statistical analysis
- Present observations and insights

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

---

# 📂 Project Structure

```
Customer-Service-Request-Analysis/
│
├── 311_Service_Requests_from_2010_to_Present.csv
├── Customer_Service_Request_Analysis.ipynb
├── Customer_Service_Request_Analysis.pdf
├── README.md
├── requirements.txt
└── images/
```

---

# 📊 Project Workflow

## 1. Data Understanding

- Imported the dataset
- Displayed the dataset
- Printed column names
- Checked dataset shape
- Identified missing values

---

## 2. Data Cleaning

- Removed records with missing Closed Date
- Converted date columns into datetime format
- Removed incorrect timelines
- Created Request Closing Time
- Converted Request Closing Time into seconds

---

## 3. Exploratory Data Analysis (EDA)

- Missing value analysis
- Complaint distribution by city
- Scatter Plot
- Hexbin Plot
- Complaint frequency analysis

---

## 4. Complaint Analysis

- Complaint Type Distribution
- Top 10 Complaint Types
- Complaint Frequency for New York City
- Complaint Types Across Different Cities
- Created Cross Tabulation (df_new)

---

## 5. Response Time Analysis

- Calculated Average Request Closing Time
- Compared Response Time Across Complaint Types

---

## 6. Statistical Analysis

Performed **Kruskal-Wallis H Test** to determine whether response times differ significantly among complaint types.

### Hypothesis

**Null Hypothesis (H₀)**

Average response time is the same for all complaint types.

**Alternative Hypothesis (H₁)**

At least one complaint type has a different average response time.

---

# 📈 Visualizations

The project includes:

- Missing Values Bar Chart

![Suraj Patil](a.png)

- Complaints in Each City

![Suraj Patil](b.png)

- Complaint Types Bar Chart

![Suraj Patil](c.png)

- Top 10 Complaint Types

![Suraj Patil](d.png)

- Complaint Locations in Brooklyn (Scatter Plot}

![Suraj Patil](e.png)

- Complaint Density in Brooklyn (Hexbin Plot)

![Suraj Patil](f.png)

- Complaint Types Across Different Cities (Stacked Bar Chart)

![Suraj Patil](g.png)

- Average Request Closing Time Chart

![Suraj Patil](h.png)

---

# 🔍 Key Insights

- Brooklyn and New York City generated the highest number of complaints.
- Noise-related complaints were among the most common complaint categories.
- Response times varied across complaint types.
- Missing values were cleaned before analysis.
- Statistical testing helped compare response times across complaint categories.

---

# 📚 Python Libraries Used

```python
import pandas as pd
import numpy as np

import matplotlib.pyplot as plt
import seaborn as sns

from scipy.stats import kruskal
```

---

# ▶️ How to Run the Project

### Clone Repository

```bash
git clone https://github.com/yourusername/Customer-Service-Request-Analysis.git
```

### Go to Project Folder

```bash
cd Customer-Service-Request-Analysis
```

### Install Required Libraries

```bash
pip install -r requirements.txt
```

### Run Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
Customer_Service_Request_Analysis.ipynb
```

---

# 📄 Requirements

```
pandas
numpy
matplotlib
seaborn
scipy
jupyter
```

---

# 🎓 Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Visualization
- Feature Engineering
- Statistical Analysis
- Kruskal-Wallis Test
- Python Programming
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Git & GitHub

---

# 📌 Future Improvements

- Build an interactive Power BI dashboard
- Develop a machine learning model to predict complaint response time
- Create an interactive dashboard using Streamlit

---

# 👨‍💻 Author

**Suraj Patil**

📧 Email: aglavesuraj77@gmail.com

🔗 LinkedIn: linkedin.com/in/suraj-patil-5462b2378
💻 GitHub: https://github.com/suraj7377

---

# ⭐ If you found this project helpful, please consider giving it a Star!
