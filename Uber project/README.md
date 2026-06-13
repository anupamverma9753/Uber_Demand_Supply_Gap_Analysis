# 🎬 Uber Demand Supply Gap Flow Analysis

## 📌 Problem Statement
- Uber is facing problems such as:
    - Customers are unable to get rides during peak hours
    - Many rides are getting cancelled
    - Drivers are not available at the right time and location
    - Supply of drivers is lower than customer demand

---

## 🛠️ Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- PostgreySQL
- Excel
- DBeaver

---

## 📂 Dataset
- Source: Labmentix internship Project
- Link: https://drive.google.com/drive/u/1/folders/1wf9Nm2pWBPzFftYTCnTTbZop2_mBwd5H
- Rows: 6,745
- Columns: 7

---
## ⏳ 
Simple Project Flow
Business Understanding
        ↓
Data Collection
        ↓
Data Cleaning (Python)
        ↓
EDA & Visualization (Python)
        ↓
SQL Query Analysis
        ↓
Excel Dashboard
        ↓
Insights & Recommendations

---

## 📊 Project Structure
Uber Project/
├── SQL insights Query Results
├── Uber Demand Supply gap EDA and Visualization.ipynb
├── Dashboard.xlsx
├── INSIGHTS REPORT_UBER DEMAND-SUPPLY GAP ANALYSIS.pdf
├── README.md
├── Uber Request Data.csv
├── Uber_Clean_Data.csv


---

## 🔍 Analysis Performed
- Ride Status Distribution
- Hourly Ride Requests
- Trip Completion by Time Slot
- No Cars Available per Hour
- Driver Cancellations per Hour

---


## 💡 Key Insights
1. 58% Marketplace Failure Rate: Over half of all consumer ride requests fail to convert into completed trips, indicating a severe structural supply deficit rather than a lack of user demand.

2.  The Morning City Bottleneck: Passenger requests explode in the city center between 5:00 AM     9:00 AM, but suffer a massive wave of driver cancellations (peaking at ~175 at 8:00 AM) due to driver aversion to long airport trips.

3. The Evening Airport Crisis: From 5:00 PM – 10:00 PM, flight arrival waves drive peak passenger demand at the airport, causing "No Cars Available" errors to skyrocket exponentially while driver cancellations drop to zero.

4. Bimodal Operational Friction: The platform faces two completely inverted regional crises—city operations are bottlenecked by driver behavior (cancellations), while airport operations suffer from a physical asset void (unavailability).

5. Catastrophic Peak Hour Leakage: Platform unfulfilled request rates spike between 65% to 70% during high-stakes commute windows, creating a dangerous risk of premium customer churn to competitors.

6. Mid-Day Equilibrium Haven: The afternoon window (12:00 PM – 4:00 PM) represents the most operationally stable period of the day, maintaining the lowest failure rate (under 35%) and a healthy supply-demand balance.

7. Critical Technical Data Anomaly: Macro-level weekly tracking exposed an artificial demand explosion on Wednesdays (>2,500 requests) alongside an absolute data blackout on Tuesdays, signaling a critical database pipeline logging failure.

---

## ✅ Business Recommendations
1. Strategy 1: Resolve the Morning City Cancellation Spike (Demand-Side Behavioral Fix)
The Issue: Drivers in the city are active and online between 5:00 AM and 9:00 AM but are aggressively cancelling requests (hitting a peak of ~175 cancellations at 8:00 AM) to avoid long airport trips that might result in an empty return journey.

The Solution:  

Forward-Booking & Destination Tiers: Introduce a "Back-to-City Priority Pass." Drivers who accept a morning city-to-airport fare are automatically bumped to the front of the virtual queue for a return fare when they arrive at the airport.

Airport Completion Premiums: Implement an upfront, time-locked bonus multiplier specifically for city-to-airport trips during the morning rush hour to compensate drivers for the long distance.

2. Strategy 2: Eliminate the Evening Airport Supply Drought (Supply-Side Structural Fix)
The Issue: From 5:00 PM to 10:00 PM, airport demand hits its daily peak due to flight arrivals, but driver cancellations are zero while "No Cars Available" errors skyrocket. Physical cars are completely missing from the airport ecosystem.

The Solution:

Pre-Surge Fleet Geofencing: Use flight arrival data to trigger predictive driver alerts. Push mobile notifications to idle city drivers 30 minutes before a heavy wave of flights land, offering a guaranteed "Airport Positioning Bonus" if they travel to the airport staging lot.

Dynamic Short-Trip Allowances: If a driver takes a passenger from the airport to a nearby hotel (a short trip that leaves them stuck at the back of the airport queue again), grant them an immediate "Queue Jump" token to return straight to the terminal pickup zone.

3. Strategy 3: Flatten Weekly Volatility & Audit Technical Infrastructure
The Issue: Data shows an unnatural demand explosion on Wednesday (>2,500 requests) alongside a complete data blackout on Tuesdays and weekends.

The Solution:

Data Pipeline Failsafe: Instruct the engineering team to run an immediate root-cause audit on the transaction logging pipeline. A complete absence of Tuesday data points to a database logging error or a catastrophic platform outage.

Wednesday Supply Mobilization: Treat Wednesday as the platform’s high-yield day. Deploy strict "Weekly Continuity Bonuses" where drivers receive a payout multiplier if they complete a set number of trips specifically during Wednesday's peak windows.

---

## 👤 Author
- Name: Anupam Verma
- LinkedIn: linkedin.com/in/anupamverma97705371/
- Email: anupamverma9753@gmail.com
