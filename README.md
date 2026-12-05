# Python for Data Science

A beginner-friendly, hands-on course that takes students from basic Python to a complete data science: inspecting and cleaning real, messy datasets, exploring them with statistics and charts, engineering features, and building and evaluating a first machine learning model.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-orange) ![Level](https://img.shields.io/badge/Level-Intermediate-green) ![Format](https://img.shields.io/badge/Format-8%20sessions%20%C2%B7%2090%20min-lightgrey)
## Overview

The course follows the same path as a real data project: **question → data → cleaning → exploration → features → model → conclusion**. Every session is practical and uses real datasets, so students learn to think like data analysts, not only to write code.

| | |
|---|---|
| **Audience** | Beginners with no prior data Science experience |
| **Prerequisite** | Python basics: variables, data types, conditions, loops and functions |
| **Format** | 8 sessions of 90 minutes, 2 sessions per week |
| **Tools** | Python 3.10+, Jupyter notebooks, VS Code or Google Colab |
| **Libraries** | NumPy, pandas, Matplotlib, Seaborn, scikit-learn |

## Learning outcomes

By the end of the course, students can:

1. Describe the data science workflow and place any task within it.
2. Load, inspect and manipulate datasets with NumPy and pandas.
3. Detect and fix common data problems: placeholders, wrong types, inconsistent text, impossible values, outliers and missing values.
4. Summarise data with descriptive statistics and correlation, and choose the right chart for a question.
5. Run an exploratory data analysis (EDA) from one variable to many, using Matplotlib and Seaborn.
6. Create features (dates, bins, encodings, scaling, transformations, ratios, aggregations).
7. Train and evaluate a baseline and first models with scikit-learn, and explain the results to a non-technical reader.

## Course structure

| Session | Topic | Main skills | Data |
|---|---|---|---|
| **1** | Introduction and Python recall | Data science workflow, why Python still matters in the AI era, environment setup, Python refresher | Practice exercises |
| **2** | Data manipulation | NumPy, pandas, selecting, filtering and sorting, `groupby`, descriptive statistics | Netflix titles |
| **3** | Data cleaning and preprocessing | Placeholders, text standardisation, validity checks, numbers hidden in text, outliers (IQR), missing values | Messy practice dataset |
| **4** | Statistics and visualization | Descriptive statistics, outliers and the IQR rule, correlation, chart types, Matplotlib basics | Exercises |
| **5** | Exploratory data analysis | EDA from one variable to many, advanced Matplotlib, Seaborn | Netflix titles |
| **6** | Feature engineering | Dates, binning, encoding, scaling, transformations, ratios, aggregation, text features, leakage | Examples |
| **7** | Modelling and full project | Train/test split, baseline, logistic regression, decision trees, evaluation, an end-to-end project | Adult Census Income |
| **8** | Final exam | Individual practical exam on an unseen dataset |  |
| **Homework 1** | Coffee quality | Plan, inspect, clean, analyse and conclude | Coffee quality ratings |
| **Homework 2** | Nobel Prizes | Missing values, visualization, outliers, correlation, insights | Nobel laureates |

## Repository structure

```text
.
├── Homework 1
├── Homework 2
├── Session 1
├── Session 2
├── Session 3
├── Session 4
├── Session 5
├── Session 6
├── Session 7
```

Each folder contains the material for that session or assignment: slides, notebooks or exercise sheets, and the data files needed to run them.

## Datasets

All datasets are real unless stated otherwise. Credits belong to their original authors.

| Dataset | Used in | Notes |
|---|---|---|
| Netflix titles | Sessions 2 and 5 | Movies and TV shows on Netflix, with country, genre, release year and duration |
| Messy practice dataset | Session 3 | A deliberately messy table used to practise cleaning |
| Coffee quality ratings | Homework 1 | Quality reviews of coffee lots from the Coffee Quality Institute, shared through [TidyTuesday](https://github.com/rfordatascience/tidytuesday) |
| Nobel Prize laureates | Homework 2 | Laureates from 1901 onward, by category, country and year |
| [Adult Census Income](https://archive.ics.uci.edu/dataset/2/adult) | Session 7 | 1994 US census records from the UCI Machine Learning Repository |

## Getting started

**Option 1: run locally**

```bash
git clone https://github.com/<your-username>/<repository-name>.git
cd <repository-name>

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

**Option 2: Google Colab.** Upload a notebook and its data file from the session folder, then run the cells from top to bottom.

Check your setup with:

```python
import sys, numpy, pandas, matplotlib, seaborn, sklearn
print(sys.version)
```

## Teaching approach and course policy

- **Practice first.** Most of each session is spent working on real data, not listening.
- **Questions before code.** Each analysis starts with a question and ends with a conclusion in plain words.
- **Real, messy data** from the first sessions, because real data is never clean.
- **Homework is about trying.** The two homeworks are not graded on correctness: students receive their points for submitting and trying on their own.
- **Use of AI.** AI tools are not used while learning during the course, so students build the skills themselves. They are allowed in the final exam, where clear explanations and simple, readable solutions are what is assessed.

## Assessment

| Component | Points |
|---|---|
| Two homeworks | 20 |
| Participation and engagement | 10 |
| Final practical exam | 70 |
| Attendance bonus (no absences) | +10 |

A certificate is awarded to students who reach the required overall score and the required minimum on the final exam.

## Author

**Abdenacer Kerrouche**, instructor.
