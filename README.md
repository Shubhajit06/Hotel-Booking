# Hotel Booking Data Analysis

## Project Overview
This project performs Exploratory Data Analysis (EDA) on hotel booking demand data for City Hotel and Resort Hotel. The objective of this analysis is to understand customer booking behavior, cancellation patterns, seasonal demand, and hotel performance using Python data analysis and visualization techniques.

---

## Dataset
The dataset contains booking-level information such as:

- Hotel type (City Hotel / Resort Hotel)
- Booking cancellation status
- Lead time (days between booking and arrival)
- Arrival date (year, month, day)
- Number of adults, children, and babies
- Length of stay (weekday and weekend nights)
- Meal plan selected by customer
- Market segment and distribution channel
- Reserved and assigned room type
- Customer type and special requests
- Average Daily Rate (ADR)
- Reservation status and reservation date

File used: Hotel Bookings (4).csv

---

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- VS Code
- Git & GitHub

---

## Analysis Performed

### Data Cleaning
- Checked for missing values
- Removed duplicate records
- Filled missing values in children and country
- Removed invalid bookings with zero guests
- Created new features:
  - Total Stay (week nights + weekend nights)
  - Total People (adults + children + babies)

### Exploratory Data Analysis
- City Hotel vs Resort Hotel booking comparison
- Monthly and seasonal booking trends
- Booking cancellation analysis
- Meal preference analysis
- Market segment and distribution channel analysis
- Customer type distribution

### Customer Behavior
- Lead time vs cancellation relationship
- Repeated guest analysis
- Special request analysis

### Pricing Analysis
- ADR (Average Daily Rate) distribution
- Peak season demand analysis
- Booking trends across months

---

## Key Insights
- City Hotels receive more bookings than Resort Hotels.
- July and August are peak booking months.
- Most customers prefer the Bed & Breakfast (BB) meal plan.
- Higher lead time bookings show higher cancellation rates.
- Majority of customers are transient (short-term travelers).
- Very few customers are repeat guests.

---

## How to Run the Project

1. Clone the repository
git clone https://github.com/yourusername/Hotel-Booking.git

2. Open the project folder

3. Open Jupyter Notebook / VS Code

4. Run the notebook file:
Hotel_Booking_Analysis.ipynb

---

## Project Structure

Hotel-Booking-Analysis/
│
├── Hotel_Booking_Analysis.ipynb
├── Hotel Bookings (4).csv
├── README.md

---

## Author
Shubhajit Sarkar

---

## Future Improvements
- Build a machine learning model to predict booking cancellation
- Create an interactive dashboard using Plotly or Power BI
- Perform country-wise customer analysis
- Implement hotel demand forecasting
