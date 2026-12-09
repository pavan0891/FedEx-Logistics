Summary of business findings :
Analysis area	Actual finding	Recommended action
Overall performance	88.51% on-time delivery	Improve delivery reliability
Delayed records	1,186	Investigate critical bottlenecks
Delay severity	21.37 average days late	Prioritize severely delayed records
Management teams	PMO - US handles 99.43% of records	Focus operational improvements on PMO - US
Shipment mode	Air achieves 90.40% on time	Consider Air for time-sensitive shipments
Ocean transportation	82.48% on-time rate	Investigate transportation delays
Country delay volume	Nigeria: 142 delayed records	Prioritize high-volume problem destinations
Country delay rate	Congo, DRC: 24.92% among countries with 100+ records	Strengthen local delivery processes
Lead time	0–30 days: 97.53% on time	Review planning and fulfillment practices
Vendor agreements	CIP: 99.64% on-time rate	Evaluate comparable vendor arrangements
Weight and insurance	Pearson correlation of +0.617	Review insurance pricing alongside item value
Data quality	39.97% of freight records lack numeric costs	Improve freight-cost recording

29. Potential business impact
The following interactive calculator illustrates how an improvement in delivery reliability could reduce delayed records at the same historical volume.
Delivery performance improvement simulator
Illustrative scenario based on 10,324 historical logistics records.Target on-time delivery rate
96%

89%
95%
100%
<img width="811" height="464" alt="image" src="https://github.com/user-attachments/assets/646c3133-2f60-4d22-b8f3-d3c6861a4f72" />
Remaining delayed records412

Fewer delayed records774

Current delayed records
1,186

Target delayed records
412

This is a target scenario, not a forecast or guaranteed business outcome.
30. Final project conclusion
The FedEx logistics analysis identified significant differences in delivery performance across shipment modes, destination countries, management teams, planned lead times and vendor agreements.

Out of 10,324 logistics records, 9,138 were delivered on or before their scheduled delivery dates, resulting in an overall on-time delivery rate of 88.51%. Air transportation demonstrated better delivery reliability than Truck and Ocean transportation among the known shipment modes.

Nigeria recorded the highest number of delays, while Congo, DRC showed a relatively high delay percentage. A positive correlation between shipment weight and insurance cost was also identified.

The analysis recommends improving transportation planning, monitoring vendor performance, addressing country-specific delivery bottlenecks and strengthening logistics data quality. These initiatives could support improved operational efficiency, reduced delivery delays and better customer satisfaction.

31. Project explanation for an interview
I developed an end-to-end logistics and supply chain analytics project using Python and Power BI.

The dataset consisted of 10,324 logistics records across 43 countries. My primary objective was to identify delivery delays, evaluate shipment performance and analyze logistics costs.

I performed data cleaning, exploratory data analysis, feature engineering and correlation analysis using Python libraries such as Pandas, NumPy, Matplotlib, Seaborn and Plotly.

In Power BI, I created calculated columns, DAX measures, a date dimension and interactive dashboards to monitor on-time delivery, shipment modes, vendor performance and freight costs.

The analysis identified an overall on-time delivery rate of 88.51%, with opportunities for improvement in ocean transportation, high-delay destination countries and distribution-center operations.

Based on these findings, I recommended targeted operational improvements and better data-quality management to support business decision-making.

Important validation and limitations :
I successfully executed all the code cells in the generated notebook against your uploaded dataset, with interactive Plotly display suppressed during testing.

The notebook follows the main sections of your sample EDA submission template, but it is not an exact cell-by-cell completion of its 15-chart structure. You should add your personal contribution details, GitHub link and video presentation before submitting.

The Power BI DAX and dashboard layouts have been provided for implementation. A native .pbix file has not been created or tested in Power BI Desktop. The analysis uses logistics line records rather than physical shipment counts, includes early deliveries as on time, and excludes unavailable numeric values from cost and correlation calculations.
