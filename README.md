📊 Facebook Live Sellers in Thailand — Exploratory Data Analysis
📌 Project Overview

This project performs an in-depth Exploratory Data Analysis (EDA) on the Facebook Live Sellers in Thailand dataset to uncover patterns behind post engagement and content performance.

The objective is to determine what truly drives engagement — posting time, content type, or viral spikes — while avoiding misleading conclusions caused by skewed data and uneven sample sizes.

🎯 Objectives

Understand engagement distribution (reactions, comments, shares)

Create and analyze total_engagement

Identify skewness and outliers

Evaluate posting hour impact

Analyze content performance using status_type

Distinguish structural engagement from viral spikes

Validate conclusions using statistical reasoning

📂 Dataset Features

status_type

num_reactions

num_comments

num_shares

status_published

Engineered feature: total_engagement

🔎 Key Analysis Performed
1️⃣ Data Cleaning

Checked missing values

Verified duplicates

Ensured correct data types

Extracted time-based features (hour, month)

2️⃣ Engagement Engineering

Created:

total_engagement = reactions + comments + shares

Used log1p() transformation to handle skewed engagement distributions.

3️⃣ Distribution Analysis

Histograms & boxplots

Log transformation for heavy right-skew

Mean vs median comparison

4️⃣ Time-Based Analysis

Engagement by hour

Post frequency per hour

Mean–median gap analysis

Sample size validation

5️⃣ Content-Type Analysis

Engagement by status_type

Structural vs viral engagement comparison

📊 Key Findings

Posting hour does not consistently drive engagement.

Several hours show inflated means due to viral posts.

Low-frequency hours lack statistical reliability.

status_type is the strongest structural driver of engagement.

External factors such as trends, post quality, and platform behavior likely influence virality.

🧠 Core Insight

There is no single “best hour” to post.
Engagement patterns suggest content format plays a larger role than timing. Viral spikes distort averages, making median-based analysis more reliable.

🛠 Tools Used

Python

Pandas

NumPy

Matplotlib

Seaborn

🚀 What This Project Demonstrates

Strong EDA workflow

Statistical thinking beyond surface-level visuals

Sample-size awareness

Distinguishing signal from noise

Professional analytical reasoning

👤 Author

Shorya Bisht
🔗 LinkedIn: https://www.linkedin.com/in/shorya-bisht-a20144349/
