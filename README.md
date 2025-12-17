# Will the Customer Accept the Coupon?

## Overview

Analysis of drivers’ coupon acceptance behavior using UCI dataset. Includes data cleaning, exploratory analysis, visualizations, and hypothesis testing to uncover factors influencing acceptance of bar, restaurant, and coffee coupons.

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

This will serve as a portfolio piece demonstrating data analysis and visualization skills.

## Tips

- Use `%matplotlib inline` in Jupyter for inline plots
- Explore acceptance rates by different user segments
- Consider interactions between multiple factors (e.g., time of day + passenger type)
- Create compelling visualizations to tell the data story
