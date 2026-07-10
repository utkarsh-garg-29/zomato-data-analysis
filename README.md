# Zomato Restaurant Data Analysis

Exploratory data analysis on 50,000+ Bangalore restaurants from Zomato, using Pandas for cleaning and Matplotlib for visualization.

## Question
Which restaurant type gets the highest ratings, and how does that compare to customer engagement (votes)?

## Dataset
Zomato Bangalore Restaurants dataset (Kaggle) — 51,717 restaurants, 17 features. Not included here due to size; available on Kaggle.

## Process
- Cleaned `rate` column (removed "/5" suffix, handled missing/placeholder values)
- Cleaned `approx_cost(for two people)` (removed commas, converted to numeric)
- Dropped rows with missing values in key columns (41,418 rows retained)

## Visualizations

### 1. Average Rating by Restaurant Type
![Avg Rating](chart1_avg_rating.png)
Pubs & Bars and Drinks & Nightlife have the highest average ratings (~4.0), while Delivery has the lowest (~3.65).

### 2. Distribution of Cost for Two People
![Cost Distribution](chart2_cost_distribution.png)
Most restaurants fall in the ₹200-800 range, with a long tail of premium restaurants priced above ₹2000.

### 3. Total Votes by Restaurant Type
![Total Votes](chart3_total_votes.png)
Delivery and Dine-out dominate in total votes (5M+ each) despite Delivery having the lowest average rating — suggesting high volume doesn't always mean high satisfaction.

## Tools
Python, Pandas, Matplotlib, Google Colab
