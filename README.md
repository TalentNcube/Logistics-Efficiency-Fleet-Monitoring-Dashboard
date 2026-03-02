# Logistics Efficiency & Fleet Performance Dashboard



## 📌 Project Overview
This project provides a comprehensive analysis of logistics operations and fleet productivity over a 29-day period (January 2026). The primary objective is to monitor delivery consistency, identify bottleneck routes, and track individual transporter efficiency to maintain a high Service Level Agreement (SLA).

---

## 📊 Key Performance Indicators (KPIs)
The fleet demonstrated exceptional operational health during this period:
* **Total Deliveries:** 20,000
* **On-Time Delivery Rate:** 100% (Zero recorded delays)
* **Average Turnaround:** 1.04 Minutes
* **Fleet Reliability:** $1.00$ (Perfect punctuality score)

---

## 🔍 Data Interpretation

### 🛣️ Route Performance Analysis
The analysis compares turnaround times across various geographic hubs. 
* **Most Efficient:** *Chinhoyi* maintains the lowest turnaround time, setting the benchmark for the fleet.
* **Highest Latency:** *Redwin Mine-Mhangura* shows the longest turnaround (~1.08 min). While the variance is small, it indicates a slight bottleneck at the mine-site loading areas.

### 📈 Temporal Trends
The **Turnaround Trend Over Time** reveals a stable baseline (1.02–1.05 min) for the first 20 days. A notable spike occurred around **Day 21**, peaking at 1.08 minutes. The rapid recovery following this peak suggests strong operational resilience and effective "incident response" management.

### 🚜 Vehicle Productivity
The dashboard allows for granular filtering by **Transporter ID**. In the current view, **Transporter 2WTT749** contributed 20 deliveries to the total volume, showing high alignment with the fleet's average turnaround targets.

---

## 🛠️ Technical Stack
* **Visualization:** Power BI / Tableau
* **Data Processing:** Power Query (M Language) for ETL and data normalization.
* **Metrics Logic:** * *Turnaround:* $T_{turnaround} = T_{exit} - T_{entry}$
    * *Punctuality:* Binary classification based on $\text{Actual Delivery} \le \text{Scheduled Delivery}$.
* **Data Source:** SQL-based logistics management system logs.

---

## 💡 Strategic Recommendations
1.  **Root Cause Analysis (Day 21):** Investigate the specific cause of the Day 21 spike (e.g., weather, fuel shortages, or site maintenance) to create a playbook for future occurrences.
2.  **Route Optimization:** Conduct a site audit at **Redwin Mine** to determine if the 0.04-minute lag compared to **Chinhoyi** can be mitigated through better loading bay queuing.
3.  **SLA Tightening:** Given the 100% on-time rate, the organization is in a strong position to "stress-test" the system by tightening delivery windows to find a new efficiency frontier.

---

## Conclusion
The significance of this study lies in its ability to move from **reactive** to **proactive** management. Even in a near-perfect system (100% on-time), the visualization of micro-fluctuations allows management to address inefficiencies before they scale into systemic delays. This dashboard serves as a critical tool for maintaining high-velocity logistics in a competitive landscape.
