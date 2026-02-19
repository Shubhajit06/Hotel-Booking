Hotel Booking Data Analysis
Project Overview

This project performs Exploratory Data Analysis (EDA) on hotel booking demand data for City Hotel and Resort Hotel.
The objective of this analysis is to understand customer booking behavior, cancellation trends, seasonal demand, and hotel performance using Python and visualization techniques.

Dataset

The dataset contains booking-level information such as:

Hotel type (City Hotel / Resort Hotel)

Booking cancellation status

Lead time (days between booking and arrival)

Arrival date (year, month, day)

Number of adults, children, and babies

Length of stay (weekdays and weekends)

Meal preferences

Market segment and booking channel

Room type reserved and assigned

Customer type and special requests

Average Daily Rate (ADR)

Reservation status and date

File used: Hotel Bookings (4).csv

Tools & Technologies

Python

Pandas

NumPy

Matplotlib

Seaborn

Jupyter Notebook / Google Colab

VS Code

Analysis Performed
Data Cleaning

Checked and handled missing values

Removed duplicate records

Replaced null values in children and country columns

Removed invalid bookings with zero guests

Created new features:

Total Stay (weekend nights + weekday nights)

Total People (adults + children + babies)

Exploratory Data Analysis

Hotel booking comparison (City vs Resort)

Monthly and seasonal booking trends

Booking cancellation analysis

Meal preference analysis

Market segment and distribution channel analysis

Customer type analysis

Customer Behavior

Lead time vs cancellation relationship

Repeated guest analysis

Special request patterns

Pricing Analysis

Average Daily Rate (ADR) distribution

Demand during peak seasons

Booking trends across months

Key Insights

City Hotels receive more bookings than Resort Hotels.

July and August are peak booking months.

Most customers prefer the Bed & Breakfast (BB) meal plan.

High lead time bookings have higher cancellation rates.

Majority of customers are transient (short-term travelers).

Very few customers are repeated guests, indicating low customer loyalty.
