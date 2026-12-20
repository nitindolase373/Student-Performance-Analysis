# Student-Performance-Analysis
# Student Performance Analysis

**Syntecxhub Data Analysis Internship - Project 2**

## Objective
Analyse student marks, attendance and study hours to understand performance trends, find the factors that affect results, and suggest ways to improve academic outcomes.

## Dataset
`Student_Performance_Dataset.csv` has 200 students with gender, class (TY-A, TY-B, TY-C), attendance %, study hours per day, marks in 5 subjects (Maths, Science, English, Computer, Social Studies) and percentages in 4 exams (Unit Test 1, Unit Test 2, Midterm, Final).

> Note: This is a practice dataset created for learning purposes, not real student data. The numbers illustrate the method.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, Google Colab

## What the notebook does
1. Loads the data and checks missing values and duplicates
2. Cleans the data (removes duplicates, fills missing values with the median)
3. Creates Total, Overall %, Grade and Pass/Fail columns
4. Subject-wise performance (bar chart) and grade distribution (pie chart)
5. Performance trend across exams (line chart)
6. Effect of study hours and attendance (scatter plots and correlation heatmap)
7. Comparison across classes and genders
8. Insights and recommendations

## Key insights
- English is the strongest subject (52.5 average) and Maths the weakest (47.8).
- Overall pass rate is 80%.
- Study hours strongly affect marks (correlation 0.77). Students studying 4+ hours a day average 57.4%, against 42.1% for those under 2 hours.
- Attendance also helps (correlation 0.41). Students with 75%+ attendance average 51.4%, against 47.7% below 75%.
- Class TY-A performs best (53.3%) and TY-C lowest (46.6%).
- Average score rises from 43.7% in Unit Test 1 to 50.2% in the Final exam.

## Recommendations
- Run extra practice sessions for the weakest subject.
- Track attendance weekly and counsel students below 75%.
- Encourage a daily study routine of 3-4 hours with proper guidance.
- Share the teaching methods of the best class with the other classes.
- Support low scorers early, right after Unit Test 1.

## Files
- `Student_Performance_Analysis.ipynb`: full analysis with charts
- `Student_Performance_Analysis.html`: viewable version of the notebook
- `Student_Performance_Dataset.csv`: dataset

## How to run
Open the notebook in Google Colab, upload the CSV file, and click Runtime → Run all.
