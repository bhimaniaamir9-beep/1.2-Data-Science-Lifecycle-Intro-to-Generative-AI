# 1.2-Data-Science-Lifecycle-Intro-to-Generative-AI
1. Problem Statement: Zomato
Customers on Zomato often face unpredictable delivery times and long browsing friction when deciding where to order during peak meal hours, leading to cart abandonment or lower repeat orders.
Problem Statement: Build a data science system that predicts accurate, personalized delivery arrival windows before checkout and ranks restaurants by likely satisfaction and on-time delivery for each user's current context (location, time of day, and order complexity), improving checkout conversion and repeat order rate.
2. Data Sources for the Problem
Data Type,What It Captures,Source Type
Historical Orders & Delivery Logs,"Past order_id, restaurant prep time, rider pickup/drop timestamps, order value, and user ratings",Database (internal transactional SQL/data warehouse tables)
Live Traffic & Weather Conditions,"Real-time road congestion, travel durations, rain alerts, and temperature along delivery routes",API (third-party mapping/traffic and weather APIs)
Public Restaurant & Event Info,Competitor menu pricing/offers or local public events/festivals driving sudden demand spikes,Web Scraping (public web pages or event listings where no API exists)
3. Data Cleaning on a 10-Order Sample Dataset
Since no sample dataset was pasted in the prompt, here is a realistic 10-order sample dataset and the Python (pandas) code to clean it by dropping rows with missing values and converting restaurant names to lowercase.
order_id,restaurant,delivery_time,rating
101,Spice Hub,32,4.5
102,Burger Barn,28,4.2
103,spice hub,35,NaN
104,Pizza Palace,41,4.8
105,BURGER BARN,NaN,3.9
106,Curry Leaf,29,4.6
107,Spice Hub,31,4.4
108,Taco Town,38,4.1
109,Curry Leaf,27,4.7
110,Pizza Palace,44,4.3

Python Cleaning Code (pandas)
import numpy as np
import pandas as pd

data = {
    "order_id": [101, 102, 103, 104, 105, 106, 107, 108, 109, 110],
    "restaurant": [
        "Spice Hub",
        "Burger Barn",
        "spice hub",
        "Pizza Palace",
        "BURGER BARN",
        "Curry Leaf",
        "Spice Hub",
        "Taco Town",
        "Curry Leaf",
        "Pizza Palace",
    ],
    "delivery_time": [32, 28, 35, 41, np.nan, 29, 31, 38, 27, 44],
    "rating": [4.5, 4.2, np.nan, 4.8, 3.9, 4.6, 4.4, 4.1, 4.7, 4.3],
}

df = pd.DataFrame(data)

# 1. Remove any row with a missing value
cleaned_df = df.dropna().copy()

# 2. Convert all restaurant names to lowercase (and strip extra spaces)
cleaned_df["restaurant"] = cleaned_df["restaurant"].str.lower().str.strip()

print(cleaned_df)
Cleaned Dataset (8 Complete Rows)
Orders 103 (missing rating) and 105 (missing delivery_time) are removed:
order_id,restaurant,delivery_time,rating
101,spice hub,32.0,4.5
102,burger barn,28.0,4.2
104,pizza palace,41.0,4.8
106,curry leaf,29.0,4.6
107,spice hub,31.0,4.4
108,taco town,38.0,4.1
109,curry leaf,27.0,4.7
110,pizza palace,44.0,4.3

4. Data Exploration Summary
Using the 8 cleaned rows above:
Average Delivery Time: $(32 + 28 + 41 + 29 + 31 + 38 + 27 + 44) \div 8 = 270 \div 8 =$ 33.75 minutes (mean rating: 4.41).
Most Common Restaurant(s): spice hub, curry leaf, and pizza palace tie as the most common restaurants with 2 orders each (while burger barn and taco town have 1 order each).


avg_delivery_time = cleaned_df["delivery_time"].mean()
most_common_restaurant = cleaned_df["restaurant"].value_counts()

print(f"Average delivery time: {avg_delivery_time:.2f} mins")
print(most_common_restaurant)

5. Synthetic Data Generation with GenAI
Prompt Used
Generate 5 realistic synthetic food delivery order records as a Markdown table with columns order_id, restaurant (lowercase), delivery_time (in minutes, between 20 and 50), and rating (between 3.5 and 5.0, one decimal place). Use realistic restaurant names and include no missing values.
order_id,restaurant,delivery_time,rating
111,biryani house,36,4.6
112,green bowl,24,4.8
113,noodle wok,39,4.1
114,dosa corner,26,4.7
115,peri peri grill,42,4.0
