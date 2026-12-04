# Uber Ride Bookings Analysis

Exploratory data analysis of 150,000 ride bookings in Delhi/NCR (January to December 2024), built with Python (pandas, matplotlib). The project covers data cleaning and validation, booking outcomes, demand patterns, cancellations, revenue, payments and ratings.

> **Status:** Analysis complete. **[View the live Tableau dashboard](https://public.tableau.com/app/profile/vinod.badesha/viz/uber_booking_analysis/UberDashboard)**

## Objectives

1. How many bookings are completed, cancelled or incomplete, and does this vary by vehicle type?
2. When is demand highest (hour, weekday, month)?
3. Why do customers and drivers cancel rides?
4. What drives revenue and fares?
5. How do customers pay, and how do they rate rides?

## Dataset

- **Source:** 🚗 Uber Ride Analytics Dataset 2024 | https://www.kaggle.com/datasets/yashdevladdha/uber-ride-analytics-dashboard?select=ncr_ride_bookings.csv
- **Size:** 150,000 bookings, 21 raw columns (17 after cleaning)
- **Period:** 1 Jan 2024 to 30 Dec 2024
- **Note:** The data appears to be synthetic (round percentages, no ratings below 3.0, mostly flat patterns), so real-world effects shouldn't be expected. 

## Tools

Python 3, pandas, matplotlib, Jupyter Notebook

## Data Cleaning and Validation

- Stripped stray quotes from `booking_id` and `customer_id`
- Standardised column names (lowercase with underscores)
- Merged `date` and `time` into one `datetime` column; derived `hour`, `weekday` and `month`
- **Repeated Booking IDs:** 2,457 rows share an ID (1,224 distinct IDs), but 0 rows are fully identical. These are different bookings with the same ID, not duplicates, so no rows were removed.
- **Nulls kept on purpose:** missing values mean "did not happen" (for example, cancelled rides have no fare or ratings), so nothing was filled or dropped.
- **Redundant columns removed:** three flag columns were checked against `booking_status` on every row, matched exactly, and were dropped.
- Revenue and fare figures use completed rides only.

## Key Findings

| Area | Finding |
|---|---|
| Outcomes | 62% of bookings complete; 25% are cancelled (18% by drivers, 7% by customers); 7% find no driver; 6% are incomplete |
| Vehicle type | No meaningful effect on completion (61.4% to 62.6%) or cancellation rates |
| Demand | Peaks at 6 pm (12,397 bookings), with a smaller peak at 10 am; quietest from midnight to 4 am |
| Weekday / month | Flat: about 21,200 to 21,600 bookings per weekday, 11.9K to 12.9K per month |
| Cancellations | Reasons are spread almost evenly; half of driver cancellations cite the customer |
| Revenue | 47.26M from completed rides; Auto leads because it has the most rides, not higher fares |
| Fares | Mean 508, median 414 (right-skewed); fare is unrelated to distance (correlation 0.0057), vehicle type or hour |
| Payments | UPI 45%, cash 25%, Uber Wallet 12%, credit card 10%, debit card 8% |
| Ratings | Drivers 4.23, customers 4.40, the same across all vehicle types |

The only strong pattern in the data is demand by hour of day. Testing and reporting the absence of patterns was part of the analysis.

## Charts

### Booking outcomes
![Share of bookings by outcome](images/share_of_bookings.png)

### Demand by hour of day
![Bookings per hour](images/demand_by_hour.png)

### Bookings by weekday
![Bookings by weekday](images/weekday_distribution.png)

### Why customers cancel
![Customer cancellation reasons](images/customer_cancellations_share.png)

### Why drivers cancel
![Driver cancellation reasons](images/driver_cancellations_share.png)

### Payment methods
![Payment method share](images/payment_methods.png)

### Fare distribution
![Fare distribution with mean and median](images/sample_histogram.png)

### Fare vs distance
![Fare against ride distance](images/distance_vs_value.png)

## Repository Structure

```
├── ride_analysis.ipynb     # Full analysis
├── ride_analysis.html      # Readable copy of the notebook
├── images/                 # Charts used in this README
├── README.md
└── uber_booking_analysis.twbx                # Dashboard
```

## How to Run

```bash
pip install pandas matplotlib jupyter
jupyter notebook
```

The raw dataset is included as `ride_bookings_raw.csv` (the original Kaggle file `ncr_ride_bookings.csv`, renamed). Open `ride_analysis.ipynb` and run all cells; the notebook does the cleaning.

## Limitations

- Synthetic data: findings describe this dataset, not real Uber operations
- Cancellation reasons are self-reported, so they don't prove who is at fault
- Assumption: `driver_ratings` is the rating the driver received and `customer_rating` the rating the customer received; the file doesn't confirm this

## Author

**Vinod Badesha** | [LinkedIn](https://linkedin.com/in/vinod-badesha)


## Business Implications

Each point links a finding to an action. Because the dataset looks synthetic, treat these as what the analysis would suggest if the data were real.

1. **Driver cancellations are the biggest loss.** 18% of bookings (27,000 rides) are cancelled by drivers, about 2.5 times the customer rate (7%). So the business should start with driver cancellations, not customer ones.
2. **The fix is system-wide, not vehicle-specific.** Completion and cancellation rates are almost the same for every vehicle type (completion 61.4% to 62.6%). So the business should look at platform-level causes instead of targeting one vehicle type.
3. **Driver-side reasons are worth checking.** Half of driver cancellations cite the customer (customer issue 25.3%, customer sick 25.0%) and 24.8% cite more than the permitted number of people. Reasons are self-reported, so the business should verify them, for example by showing the passenger limit at booking and recording cancellation reasons in more detail.
4. **Customer cancellations often point back to the service.** 44.1% of customer cancellations cite the driver (not moving to pickup 22.2%, asked the customer to cancel 21.9%), and 22.5% cite a wrong address. So the business should track driver pickup behaviour, discourage drivers from asking riders to cancel, and add an address confirmation step.
5. **Plan driver supply around two peaks.** Demand peaks at 10 am and 6 pm (12,397 bookings at 6 pm, about 9 times the busiest of the midnight-4 am hours). Completion doesn't drop at peak hours in this data, so the business should use the peaks for supply planning and incentives, not as an emergency.
6. **Review the pricing logic.** Fare is unrelated to distance (correlation 0.0057), vehicle type or hour, and there is no peak-hour surcharge. In real data this would be a red flag to check, and a possible revenue opportunity at the 6 pm peak.
7. **UPI is the main payment channel.** UPI is 45% of completed rides and cash 25%. So the business should keep UPI payments reliable, and handle cash settlement with drivers carefully.
