# Will the Customer Accept the Coupon?

**📓 [View Analysis Notebook](./prompt.ipynb)**

## Overview

This assignment analyzes customer behavior regarding coupon acceptance while driving. The goal is to use data visualization and probability distributions to distinguish between customers who accepted a driving coupon versus those who did not.

## Context

Imagine driving through town and receiving a coupon on your cell phone for a nearby restaurant. Would you accept it and take a detour? This project explores the factors that determine whether a driver accepts a coupon once delivered.

## Dataset

**Source**: UCI Machine Learning Repository (collected via Amazon Mechanical Turk survey)

The dataset contains survey responses about different driving scenarios and whether the person would accept a coupon.

- **Y = 1**: User will drive there 'right away' or 'later before the coupon expires'
- **Y = 0**: User does not want the coupon

### Coupon Types
- Less expensive restaurants (under $20)
- Coffee houses
- Carry out & take away
- Bar
- More expensive restaurants ($20-$50)

### Data Attributes

**User Attributes:**
- Gender, Age, Marital Status
- Number of children
- Education, Occupation
- Annual income
- Frequency of visits to: bars, coffee houses, restaurants, takeaway

**Contextual Attributes:**
- Driving destination (home, work, no urgent destination)
- Weather (sunny, rainy, snowy)
- Temperature (30F, 55F, 80F)
- Time of day (10AM, 2PM, 6PM)
- Passenger (alone, partner, kid(s), friend(s))
- Location/distance information

**Coupon Attributes:**
- Expiration time (2 hours or one day)

## Files

- `prompt.ipynb` - Main Jupyter notebook with analysis
- `data/coupons.csv` - Dataset file

## Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn
```

### Usage

1. Open the Jupyter notebook:
   ```bash
   jupyter notebook prompt.ipynb
   ```

2. Run the cells sequentially to:
   - Load and explore the data
   - Handle missing values
   - Perform statistical analysis
   - Create visualizations
   - Identify patterns in coupon acceptance

## Analysis Tasks

1. Read in the `coupons.csv` file
2. Investigate missing or problematic data
3. Analyze acceptance rates across different scenarios
4. Create visualizations to highlight differences between acceptors and non-acceptors
5. Focus on specific coupon types (e.g., bar coupons)
6. Identify key factors influencing acceptance

## Deliverable

A brief report highlighting the differences between customers who did and did not accept coupons, supported by:
- Statistical summaries
- Data visualizations
- Python analysis code

## Tips

- Use `%matplotlib inline` in Jupyter for inline plots
- Explore acceptance rates by different user segments
- Consider interactions between multiple factors (e.g., time of day + passenger type)
- Create compelling visualizations to tell the data story

---

## Coupon Acceptance Behavior: Key Insights

### Overall Acceptance

- About **57%** of drivers accepted a coupon (either immediately or before expiration)
- Acceptance varies significantly by coupon type:
  - **Cheap restaurants (<$20)**: Highest acceptance (72%)
  - **Carry-out**: 68.42%
  - **Coffee House**: Moderate (51.35%)
  - **Bar**: Lowest (23.07%)

### Who Accepts More Often?

**Frequency of Visits:**
- Drivers who frequent bars or coffee houses are far more likely to accept related coupons
- Example: Bar coupon acceptance jumps from ~19% (never go to bars) to ~78% (visit bars 4–8 times/month)

**Passenger Type:**
- Drivers with **friends** or **alone** have higher acceptance
- Drivers with **kids** in the car have sharply lower acceptance (especially for bar coupons)

**Demographics:**
- **Younger drivers (<30)** tend to accept more bar and coffee coupons
- **Non-widowed** drivers show slightly higher acceptance

### Who Declines More Often?

- Drivers with **kids** in the car
- Those with **urgent destinations** or **long detours**
- People who **rarely visit bars or coffee houses**

