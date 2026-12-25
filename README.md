# 📊 SaaS User Analytics Project — End-to-End Behavioral & Revenue Insights

## 🔍 Project Overview

### This project simulates a real-world SaaS environment to analyze user growth, engagement behavior, revenue patterns, and churn dynamics.The goal is to extract actionable insights that can support product decisions, marketing optimization, and retention strategies.

## 🗂️ Dataset Design & Structure
```
 Users Table

Captures user acquisition and demographic attributes.
Columns:

user_id — Unique user identifier
signup_date — Date of user registration
country — User location
device — Device used for signup
acquisition_channel — Source of user acquisition (e.g., Ads, Organic, Referral)
```
```
2. Events Table

Tracks user activity and engagement over time.
Columns:

user_id — User reference
event_type — Type of action (login, purchase, feature usage, etc.)
event_time — Timestamp of event
revenue — Revenue generated (if applicable)
session_id — Session identifier
cohort_month — Month of user signup
activity_month — Month of activity
cohort_index — Time difference between signup and activity (used in retention)
```
```
3. Subscriptions Table

Represents subscription lifecycle and churn behavior.
Columns:

user_id — User reference
plan — Subscription plan type
start_date, end_date — Subscription duration
last_activity_date — Last recorded engagement
days_inactive — Days since last activity
churned — Churn status (Yes/No)
```
## 1. 🌍 Regional Plan Performance

### Objective: Understand how subscription plans perform across different countries.

<img width="571" height="432" alt="image" src="https://github.com/user-attachments/assets/fc27efd6-01e4-40f0-9495-bb3fcd987ba7" />

**Insight:**

>Identifies high-performing regions for specific plans → useful for localized pricing and marketing strategies.

## 2. 📊 Signup Trend Vs Churn Trend

### Objective: Analyze User sign ups Vs User Churn trends over time.

<img width="989" height="490" alt="image" src="https://github.com/user-attachments/assets/6e21e908-08a9-430f-986b-b190ec17dd84" />

**Insight:**

>Tracks New signups vs leaving users over time.
>Helps detect seasonality, growth spikes, or churn signals.

## 3. 🎯 Acquisition Channel Performance

### Objective: Measure effectiveness of User Sign ups By Acquisition Channel .

<img width="571" height="433" alt="image" src="https://github.com/user-attachments/assets/43830f8b-5c22-45dd-8e65-89c84ec9ba3b" />

**Insight:**

Identifies high ROI channels
Supports budget allocation decisions

## 4. 👤 Customer Behavior Analysis

### Objective: Understand how users interact with the product before becoming inactive.

**Insight:**

Detects engagement patterns leading to churn
Helps identify critical features that retain users

## 5. 🔁 Cohort Retention Analysis

### Objective: Measure how well users are retained over time.

**Insight:**

Reveals user retention decay patterns
Helps evaluate product stickiness and onboarding effectiveness

