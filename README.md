# 🚕 Uber Trip Analysis — Power BI Time & Operations Dashboard

An interactive Power BI dashboard analyzing **Uber trip bookings, fare revenue, trip distance, and time-based demand patterns**. Built with a star-schema model, dynamic measure switching (Field Parameters), and 16 custom DAX measures.

> ⚠️ **Note:** This is a practice/learning project built by following a tutorial. Data is used for educational and portfolio demonstration purposes only.

---

## 🎯 Project Objective

To build a multi-page operational dashboard that answers:

- Kitni **total bookings** aur **total booking amount** hua selected date range me?
- **Pickup time**, **day of week**, aur **hour × day heatmap** ke hisaab se demand kab peak karti hai?
- **Payment type** (Uber Pay, Cash, Amazon Pay, Google Pay) aur **Day vs Night** trips ka split kya hai?
- Konsa **vehicle type** (UberX, Uber Black, UberXL, Uber Green, Uber Comfort) sabse zyada bookings aur revenue de raha hai?
- **Most frequent pickup/dropoff location** kya hai, aur **sabse lambi trip (farthest trip)** kaunsi thi?

---

## 🖥️ Dashboard Pages & Previews

### 1. Overview Analysis
![Overview Analysis](screenshots/01_overview.png)
- KPI Cards: **103.7K Total Bookings**, **$2M Total Booking Amount**, **$15.0 Avg Booking Value**, **349K miles Total Trip Distance**, **3 miles Avg Trip Distance**, **16 min Avg Trip Time**
- **Payment Type** donut chart (Uber Pay 67%, Cash 32%, Amazon Pay & Google Pay 1%)
- **Day vs Night** split donut (Day 65%, Night 35%)
- **Total Bookings by Day** area chart
- **Location Analysis** cards — Most Frequent Pickup, Most Frequent Dropoff, Farthest Trip
- **Vehicle Type Analysis** table with Total Bookings, Total Booking Value, Avg Booking Value, Total Trip Distance
- **Total Bookings by Location** bar chart + **Most Preferred Vehicle** chart

### 2. Time Analysis
![Time Analysis](screenshots/02_time_analysis.png)
- **Total Bookings by Pickup time** — hourly demand curve (peaks around 3–6 PM)
- **Total Bookings by Day name** — Mon to Sun trend (weekend peak: Sat 18.7K, Sun 19.2K)
- **Total Bookings by hour and day** — heatmap matrix (Hour × Day)
- Dynamic measure selector buttons: `Total Bookings` | `Total booking Amount` | `Total Trip Distance`

### 3. Details Grid
![Details Grid](screenshots/03_details_grid.png)
- Full trip-level table: Trip ID, Pickup date, Pickup hour, Vehicle, Payment type, No. of passengers, Trip Distance, Booking Amount, Pickup Location, Total Bookings
- Grand total row: **146,478 passengers**, **3,48,933.81 distance**, **$15,53,673 booking amount**, **103,728 bookings**

---

## 🧱 Data Model

**Tables:**
- `Trip Details` — fact table (Trip ID, Pickup Date/Time, Drop Off Time, Vehicle, Payment Type, Passengers, Trip Distance, Fare Amount, Surge Fee, PULocationID, DOLocationID)
- `Location Table` — location master (LocationID, Location)
- `Date` table — date dimensions
- `Dynamic Measure` — field parameter table for switching metrics

**Relationships:**
- `Trip Details[PULocationID]` → `Location Table[LocationID]` (active)
- `Trip Details[DOLocationID]` → `Location Table[LocationID]` (inactive, used via `USERELATIONSHIP`)
- `Date` → `Trip Details[Pickup Date]`

---

## 🧮 DAX Highlights (16 Measures)

Full DAX reference is in [`DAX_Measures.xlsx`](DAX_Measures.xlsx).

| Pattern | Measure | Technique |
|---|---|---|
| **Core aggregations** | `Total Bookings`, `Total booking Amount` | `COUNT(Trip ID)`, `SUM(fare_amount) + SUM(Surge Fee)` |
| **Avg Booking Value** | `Avg Booking amount` | `DIVIDE([Total booking Amount], [Total Bookings], BLANK())` |
| **Formatted distance/time** | `Total Trip Distance`, `Avg Trip Distance`, `Avg Trip time` | `CONCATENATE` + `FORMAT` with K miles / miles / min suffix |
| **Trip duration** | `Avg Trip time` | `AVERAGEX` with `DATEDIFF(Pickup Time, Drop Off Time, MINUTE)` |
| **Most frequent pickup** | `Most Frequent Pickup point` | `TOPN(1, SUMMARIZE(...))` + `CONCATENATEX` |
| **Most frequent dropoff** | `Most Frequent Dropoff point` | `ADDCOLUMNS` + `CALCULATE` + **`USERELATIONSHIP`** + `RANKX` |
| **Farthest trip narrative** | `farest Trip` | `MAX(trip_distance)` + `LOOKUPVALUE` for pickup & dropoff names, string concatenation |
| **Dynamic titles** | `title for Pickup time`, `title by hour and day` | `SELECTEDVALUE('Dynamic Measure'[dynamic titile]) & " by ..."` |
| **Dynamic bar colors** | `Bar_Color` | `SWITCH(SELECTEDVALUE('Dynamic Measure'[Parameter]), ...)` with hex colors |

**Key takeaway:** Dropoff analysis ke liye inactive relationship ko `USERELATIONSHIP` se activate kiya, aur `Dynamic Measure` parameter table se teen metrics (Bookings / Amount / Distance) ko ek hi visual me switch kiya.

---

## 📈 Visuals Used

- **KPI Cards (6)** — Bookings, Amount, Avg Value, Total Distance, Avg Distance, Avg Time
- **Donut Charts** — Payment Type split, Day/Night split
- **Area Charts** — Total Bookings by Day, Pickup time, Day name
- **Heatmap Matrix** — Hour (0–23) × Day (Mon–Sun)
- **Table** — Vehicle Type Analysis (with data bars & conditional formatting)
- **Bar Charts** — Bookings by Location, Most Preferred Vehicle
- **Cards** — Location Analysis (Pickup, Dropoff, Farthest Trip)
- **Details Grid** — trip-level raw data with grand totals
- **Slicers** — Date range, City
- **Buttons / Field Parameters** — Dynamic measure switching

---

## 🛠️ Tools Used

- **Power BI Desktop** — data modeling, DAX, report design
- **Power Query** — data cleaning, date/time extraction, location mapping
- **DAX** — 16 custom measures (time intelligence, ranking, dynamic text, dynamic formatting)

---

## 📂 Repository Contents
