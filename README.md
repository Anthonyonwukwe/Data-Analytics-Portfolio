#  Sleep Health & Lifestyle Analysis

<img width="300" height="250" alt="benefits-of-myofunctional-therapy-scaled-" src="https://github.com/user-attachments/assets/2faa1a4f-e941-49a6-b4cd-831ad1eb1dee" />

##  Project Overview

This project analyzes the relationship between lifestyle habits, sleep behaviors, stress levels, and sleep disorders using a dataset of **30,000 individuals**.

The analysis combines:

- Descriptive Statistics
- Correlation Analysis
- Multiple Linear Regression
- ANOVA Testing
- Statistical Significance Testing

to identify the strongest predictors of sleep quality and evaluate how lifestyle factors influence sleep outcomes.

---

##  Business Questions

This project aims to answer the following questions:

1. Does high screen time relate to poorer sleep quality?
2. Does physical activity relate to better sleep outcomes?
3. Which occupations experience the highest stress and sleep-disorder burden?
4. Which factors are most strongly associated with sleep quality?
5. What predictors explain sleep disorders and poor sleep outcomes?

---

##  Dataset Information

The dataset contains **30,000 records** and includes the following variables:

| Variable | Description |
|-----------|------------|
| Patient ID | Unique participant identifier |
| Age | Age of participant |
| Gender | Gender category |
| Occupation | Occupational category |
| Physical Activity (Minutes) | Daily exercise duration |
| Screen Time (Hours) | Daily screen exposure |
| Daily Steps | Total daily step count |
| Sleep Duration (Hours) | Average hours slept |
| Sleep Quality (Hours) | Sleep quality rating |
| Sleep Efficiency | Percentage of time asleep while in bed |
| BMI | Body Mass Index |
| Heart Rate | Resting heart rate |
| Stress Level | Reported stress score |
| Sleep Disorder | Sleep disorder classification |
| Sleep Disorder Flag | Binary disorder indicator |

---

#  Tools & Techniques

### Software

- Microsoft Excel
- Pivot Tables
- Excel Regression ToolPak

### Statistical Methods

- Descriptive Statistics
- Pearson Correlation Analysis
- Multiple Linear Regression
- Confidence Intervals

---

#  Exploratory Data Analysis

The analysis began by examining:

- Sleep duration distribution
- Sleep quality distribution
- Stress levels
- Physical activity patterns
- Screen-time usage
- Sleep-disorder prevalence

Key KPIs were summarized using Excel dashboards and pivot tables.

---

#  Correlation Analysis

Pearson Correlation was used to evaluate relationships between sleep-related variables and lifestyle factors.

## Correlation Matrix Highlights

| Variables | Correlation (r) |
|------------|-----------:|
| Physical Activity ↔ Daily Steps | 0.911 |
| Sleep Quality ↔ Sleep Efficiency | 0.859 |
| Sleep Duration ↔ Sleep Quality | 0.653 |
| Sleep Duration ↔ Sleep Efficiency | 0.561 |
| Physical Activity ↔ Sleep Quality | 0.008 |
| Physical Activity ↔ Sleep Duration | 0.003 |
| Screen Time ↔ Sleep Quality | 0.008 |
| Screen Time ↔ Sleep Duration | 0.005 |
| Screen Time ↔ Sleep Efficiency | 0.008 |

---

## Key Correlation Findings

###  Sleep Quality and Sleep Efficiency

The strongest relationship found was:

```text
r = 0.859
```

Individuals with higher sleep efficiency generally reported much better sleep quality.

###  Sleep Duration and Sleep Quality

A strong positive relationship exists between:

```text
r = 0.653
```

Longer sleep duration is associated with higher sleep quality.

###  Physical Activity and Daily Steps

```text
r = 0.911
```

Daily steps strongly reflect physical activity levels.

###  Screen Time and Sleep Outcomes

Screen time showed almost no relationship with:

- Sleep Duration
- Sleep Quality
- Sleep Efficiency

All correlation values were below:

```text
r = 0.01
```

indicating virtually no meaningful relationship.

---

#  Regression Analysis

## Objective

Identify the strongest predictors of Sleep Quality.

### Dependent Variable

```text
Sleep Quality (Hours)
```

### Independent Variables

```text
Age
Physical Activity (Minutes)
Screen Time (Hours)
Daily Steps
Sleep Duration (Hours)
```

---

## Regression Results

### Model Summary

| Metric | Value |
|---------|---------:|
| Multiple R | 0.653 |
| R² | 0.427 |
| Adjusted R² | 0.427 |
| Standard Error | 1.679 |
| Sample Size | 30,000 |

### Interpretation

The model explains approximately:

```text
42.7%
```

of the variation in sleep quality.

---

#  Regression Coefficients

| Variable | Coefficient | p-value | Significant |
|------------|-----------:|---------:|------------|
| Age | 0.00007 | 0.933 |
| Physical Activity | 0.00209 | 0.077 |
| Screen Time | 0.00536 | 0.270 |
| Daily Steps | -0.00001 | 0.215 |
| Sleep Duration | 1.22814 | <0.001 |

---

#  Strongest Predictor

## Sleep Duration

Sleep Duration emerged as the most important predictor of Sleep Quality.

### Statistical Evidence

```text
Coefficient = 1.228
t-statistic = 149.47
p-value < 0.001
```

For every additional hour of sleep, sleep quality increases by approximately:

```text
1.23 points
```

holding all other variables constant.

---

#  Business Question Insights

## 1. Does High Screen Time Relate to Poorer Sleep Quality?

### Result

No.

Correlation values between screen time and sleep outcomes were all close to zero:

| Metric | Correlation |
|----------|----------:|
| Sleep Duration | 0.005 |
| Sleep Quality | 0.008 |
| Sleep Efficiency | 0.008 |

### Conclusion

Screen time is not a meaningful predictor of sleep quality within this dataset.

---

## 2. Does Physical Activity Improve Sleep Outcomes?

### Result

Only very weak positive relationships were found:

| Metric | Correlation |
|----------|----------:|
| Sleep Duration | 0.003 |
| Sleep Quality | 0.008 |
| Sleep Efficiency | 0.006 |

### Conclusion

Physical activity does not appear to significantly influence sleep outcomes in this dataset.

---

## 3. Which Factors Are Most Strongly Associated With Sleep Quality?

### Highest Predictors

| Rank | Variable |
|--------|----------|
| 1 | Sleep Duration |
| 2 | Sleep Efficiency |
| 3 | Physical Activity (Weak) |
| 4 | Screen Time (Negligible) |
| 5 | Daily Steps (Negligible) |

### Conclusion

Sleep Duration is the strongest predictor of Sleep Quality both in correlation and regression analysis.

---

#  Key Findings

 Sleep Efficiency and Sleep Quality are strongly related.

 Sleep Duration significantly improves Sleep Quality.

 Physical Activity has little impact on sleep outcomes.

 Screen Time shows no meaningful relationship with sleep quality.

 Sleep Duration is the primary driver of sleep quality.

---

#  Recommendations

### For Individuals

- Prioritize obtaining sufficient sleep duration.
- Improve sleep efficiency through good sleep hygiene practices.
- Monitor sleep consistency and recovery patterns.

### For Organizations

- Include sleep wellness initiatives in employee health programs.
- Track stress-related factors affecting sleep quality.
- Promote awareness of healthy sleep habits.

### For Future Research

- Include anxiety and workload variables.
- Apply logistic regression for sleep disorder prediction.
- Explore machine learning approaches for sleep risk classification.

---

#  Project Structure

```text
Sleep-Health-Analysis/
│
├── Data/
│   └── Sleep Health and Lifestyle Project.xlsx
│
├── Dashboard/
│   └── Excel Dashboard Screenshots
│
├── Analysis/
│   ├── Correlation Analysis
│   ├── Regression Analysis
│   ├── Pivot Tables
│   └── Statistical Testing
│
├── Images/
│   └── Dashboard.png
│
└── README.md
```

---

#  Conclusion

This project demonstrates how statistical analysis can be used to identify the drivers of sleep quality. While commonly cited factors such as screen time and physical activity showed little influence, **Sleep Duration emerged as the strongest and most statistically significant predictor of Sleep Quality**, explaining a substantial portion of sleep-health variation across the population.

For further collaboration and Project engagement, I can be reach at 
anthonyonwukwe@gmail.com
