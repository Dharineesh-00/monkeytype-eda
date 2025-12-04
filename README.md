# Monkeytype-eda

A data analytics tool to diagnose typing plateaus, measure "Correction Tax," and optimize practice efficiency using Python.

![Analysis Dashboard](images/download.png)

##  The Problem
I spent 3 months thinking I was plateaued at 80 WPM. I wasn't.
I was measuring vanity metrics (burst speed) instead of operational metrics (sustained accuracy).

Most typing dashboards show you *what* your speed is.
This tool analyzes *why* you aren't faster.

##  Key Insights from Analysis
By analyzing 3 months of typing data (~400 tests), this tool revealed:
1.  **The Mode Mismatch:** "Time Mode" (60s) and "Words Mode" (50 words) yield drastically different WPMs. Mixing them pollutes the dataset.
2.  **The Correction Tax:** Calculated the specific WPM cost of error recovery.
    * *Finding:* Accuracy < 96% mathematically caps speed at 45 WPM due to backspacing latency.
    * *Finding:* All personal records (60+ WPM) occurred only at >98% accuracy.

##  Features
* **Auto-Cleaning:** Filters outlier durations and categorizes "Sprint" vs "Endurance" sessions.
* **Trend Visualization:** Uses rolling averages to show true progress amidst daily noise.
* **Efficiency Scatter Plot:** Visualizes the "Efficiency Tax" (Raw WPM - Net WPM) to identify the accuracy threshold where speed collapses.

## Tech Stack
* **Python 3.9+**
* **Pandas** (Data manipulation & time-series analysis)
* **Seaborn/Matplotlib** (Statistical visualization)

##  How to Run This on Your Data

1. **Export your data**
   * Go to Monkeytype -> Settings -> Danger Zone -> Export CSV.
   * Save the file as `results.csv` in the project root.

2. **Setup the Environment**
   ```bash
   git clone [https://github.com/dharineesh-00/monkeytype-eda.git](https://github.com/dharineesh-00/monkeytype-eda.git)
   cd monkeytype-eda
   pip install -r requirements.txt