# Workforce Planning: Call Volume & Capacity Forecasting

Forecasting work for the **UIUC Statistics Datathon 2026**. We predict **Call Volume (CV)**, **Customer Care Time (CCT)**, and **abandonment rates** at the daily and 30-minute level for four portfolios (A–D), to support **August 2025** staffing. The model uses **2024 and 2025** history.

## Team

| Name | Email | Affiliation |
|------|--------|-------------|
| Prisha Singhania | pds4@illinois.edu | UIUC, MSIM ’26 |
| Priyal Maniar | priyalm2@illinois.edu | UIUC, MSIM ’26 |
| Kayla Sison | ksiso2@illinois.edu | UIUC, CS + Stats ’27 |

## Repository layout

| Path | What it is |
|------|------------|
| `data/` | `data.xlsx` (daily and interval history) and `template_forecast_v00.csv` |
| `code/` | Notebooks for the full pipeline |
| `code/eda.ipynb` | EDA: data checks and trends |
| `code/forecasting.ipynb` | Main model: linear regression and seasonal profiles |
| `forecast_output/` | Outputs such as `forecast.csv` and `forecast_v39.csv` |
| `presentation/` | Slides and video |
| `README.md` | Overview and how to use this repo |
| `requirements.txt` | Python packages (Pandas, NumPy, SciPy, etc.) |

## What the model does

We combine **two years of daily data** with **30-minute interval data** into one forecasting setup you can extend.

**Highlights**

- **Four portfolios (A–D)** with different volume patterns  
- **Intraday shapes:** 48 half-hour slots per day to split daily forecasts across the day  
- **Checks:** No negative call volumes; abandonment rates stay between 0 and 1  

## Methodology

1. **Cleaning and “corrupt” days**  
   Holidays produced extreme swings (e.g. Portfolio C near **zero** on a day that usually has **20,000+** calls). We mark **eight** holidays as corrupt. For those days we fill gaps with a **trimmed mean** from the **surrounding four weeks** for that **weekday**—we drop the high and low values so one-off spikes do not drive the fill.

2. **Daily anchors (YoY)**  
   Baseline daily volumes for **August 2025** use **day-of-week** history, adjusted with a **year-over-year** growth factor from **August 2024** vs. **2025** data seen so far.

3. **Trends inside the month and seasonality**  
   We use **OLS** to see whether volume drifts within the month, and compare **spring 2024/2025** to the **August** peak.

4. **Intraday profiles**  
   Using **April–June 2025**, we build **30-minute** profiles and split the daily anchors into slot-level forecasts.  
   - **CV:** Split the daily total using historical share by slot.  
   - **CCT and ABD:** These are rates, not counts—we take the historical **median** by portfolio, weekday, and slot (e.g. Portfolio A, Monday, 9:00 AM) and apply it to August.

5. **Capacity and the Newsvendor idea**  
   The brief stressed **understaffing** risk. We move from a point forecast to a **risk-aware** capacity choice using the Newsvendor **critical ratio**:

   $$CR = \frac{C_u}{C_u + C_o}$$

   $C_u$ = cost of being short (abandons, service penalties); $C_o$ = cost of extra staff. Because **$C_u > C_o$**, the math pushes you toward a **higher percentile** of the forecast than the median, so targets sit **above** the median forecast to protect service level and limit downside.

## Visualizations

**1. Call volume (CV)**  
a. Day-of-week patterns  

<img width="1013" height="261" alt="Screenshot 2026-03-29 at 11 35 25 PM" src="https://github.com/user-attachments/assets/d870f64a-9696-46e7-8885-a11f107a4259" />

b. Average monthly distribution  

<img width="1007" height="462" alt="Screenshot 2026-03-29 at 11 36 27 PM" src="https://github.com/user-attachments/assets/0a06db3c-2d5d-497d-b254-1dcab89e91f0" />

c. Intraday shape  

<img width="1012" height="332" alt="Screenshot 2026-03-29 at 11 36 12 PM" src="https://github.com/user-attachments/assets/0fe29ed7-cc9d-49ca-9512-3c3c5f154453" />

**2. Customer care time (CCT)**  
a. Duration distribution  

<img width="1009" height="224" alt="Screenshot 2026-03-29 at 11 37 10 PM" src="https://github.com/user-attachments/assets/96368462-149f-40b2-bede-c9a506653586" />

b. Hourly distribution  

<img width="1009" height="343" alt="Screenshot 2026-03-29 at 11 36 57 PM" src="https://github.com/user-attachments/assets/405b363d-fee3-4373-97ff-5aeaa427e613" />

**3. Daily abandon rate**  

<img width="1010" height="464" alt="Screenshot 2026-03-29 at 11 36 44 PM" src="https://github.com/user-attachments/assets/c6c1862c-6e96-48c3-9857-1fe8a25afd86" />

**4. August 2025 call volume forecast trends**  

<img width="1011" height="276" alt="Screenshot 2026-03-29 at 11 35 45 PM" src="https://github.com/user-attachments/assets/184b61b6-ae48-4728-a938-0522c11e9772" />

## Insights (August 2025)

- **Mondays:** Strongest weekly spike; combined volume near **~40,000** calls, then a steady drop through the week.  
- **Weekends:** Volume falls **more than 50%** vs. busy weekdays—room to trim weekend staffing.  
- **Portfolio C:** Highest load across lines; peak forecast **26,625 calls/day**.  
- **Busiest day:** **Monday, August 4, 2025**—plan peak capacity around that day.

## How to run

**Needs:** Python 3.8+ (optional: `venv` or `conda`).

```bash
git clone https://github.com/PriyalManiar/workforce-planning.git
cd workforce-planning
pip install -r requirements.txt
```

1. Open and run `code/eda.ipynb` (data quality and charts).  
2. Open and run `code/forecasting.ipynb` → writes `forecast_output/forecast_v39.csv`.

## Tech stack

- **Data:** Python, Pandas, NumPy  
- **Modeling:** SciPy (regression, profiling)  
- **Plots:** Matplotlib, Seaborn  

---

*UIUC Statistics Datathon 2026 — Team data bytes.*
