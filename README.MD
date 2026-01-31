#  Food Delivery Data Analysis Hackathon

## Overview
This project combines transactional, user, and restaurant data into a single
clean dataset for analysis.

## Data Sources
- orders.csv (Transactional data)
- users.json (User master data)
- restaurants.sql (Restaurant master data)

## Final Dataset
`final_food_delivery_dataset.csv` is the **single source of truth** used to:
- Analyze order trends over time
- Study user behavior
- Evaluate city-wise & cuisine-wise performance
- Compare Gold vs Regular members
- Understand revenue distribution & seasonality

## Tech Stack
- Python
- Pandas
- SQLite
- Jupyter Notebook

## Key Design Decisions
- Data quality checks before merging
- LEFT JOINs to preserve all orders
- Explicit handling of missing master data
