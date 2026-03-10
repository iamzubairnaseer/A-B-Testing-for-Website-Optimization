# A/B Testing for Website Optimization

## Project Overview

This project demonstrates how **A/B Testing** can be used to optimize a website’s user experience and improve engagement. The experiment compares two versions of a homepage to determine which design leads to better user interaction and internship applications.

The experiment is designed for the internship platform **Internee.pk**, where the goal is to increase user engagement and internship applications.

The analysis is performed using **Python**, **pandas**, and statistical testing techniques.

---

# Objective

The objective of this project is to:

* Design an A/B test for a homepage layout
* Track user behavior metrics
* Analyze performance differences between two variants
* Identify the design that improves user engagement and conversions

---

# Experiment Design

## Variants

| Variant                   | Description                                             |
| ------------------------- | ------------------------------------------------------- |
| **Variant A (Control)**   | Existing homepage design                                |
| **Variant B (Variation)** | Improved homepage with clearer CTA and optimized layout |

The hypothesis is:

> A clearer call-to-action and improved homepage layout will increase user engagement and internship applications.

---

# Metrics Tracked

The following metrics are used to evaluate the performance of both variants:

| Metric           | Description                                                 |
| ---------------- | ----------------------------------------------------------- |
| Visitors         | Number of users visiting the homepage                       |
| Clicks           | Number of users clicking internship-related links           |
| Applications     | Number of internship applications submitted                 |
| Bounce Rate      | Percentage of users leaving the website without interaction |
| Session Duration | Average time users spend on the website                     |

---

# Dataset

Since real analytics data from **Google Analytics** is not available, a **simulated dataset** was created to demonstrate the experiment.

Example dataset:

| Variant | Visitors | Clicks | Applications | Bounce Rate | Session Duration |
| ------- | -------- | ------ | ------------ | ----------- | ---------------- |
| A       | 5000     | 900    | 350          | 0.42        | 120              |
| B       | 5000     | 1200   | 480          | 0.35        | 165              |

---

# Technologies Used

* Python
* pandas
* matplotlib
* statsmodels
* Jupyter Notebook

---

# Data Analysis

The following analyses were performed:

### 1. Click Through Rate (CTR)

```
CTR = Clicks / Visitors
```

### 2. Conversion Rate

```
Conversion Rate = Applications / Visitors
```

### 3. Statistical Significance Testing

A **Two-Proportion Z-Test** was used to determine whether the difference in conversion rates between Variant A and Variant B is statistically significant.

---

# Visualization

A bar chart was created to compare the **conversion rates** of both variants.

This helps visually determine which homepage design performs better.

---

# Results

| Variant | CTR | Conversion Rate |
| ------- | --- | --------------- |
| A       | 18% | 7%              |
| B       | 24% | 9.6%            |

Key findings:

* Variant B generated more clicks and applications.
* Variant B reduced the bounce rate.
* Users spent more time on Variant B.

The statistical test confirmed that the improvement is **statistically significant**.

---

# Conclusion

The results indicate that **Variant B performs better than Variant A** across multiple engagement metrics.

Therefore, the optimized homepage design should be implemented to improve internship applications and overall user engagement.

---

# Project Structure

```
ab-testing-website-optimization/
│
├── main (ab_testing_analysis).ipynb
└── README.md
```

---

# Future Improvements

Possible improvements for this project include:

* Running the experiment on real website traffic
* Using real analytics data from **Google Analytics**
* Testing additional homepage elements such as:

  * CTA button design
  * Internship recommendation section
  * Hero section messaging
* Running experiments with larger datasets

---

# Author

**Zubair Naseer**

Data Scientist / AI Engineer
