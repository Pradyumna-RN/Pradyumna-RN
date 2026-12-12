<sub>BENGALURU, INDIA · OPEN TO DS / ML INTERNSHIPS</sub>

# I turn messy data into clear decisions.

I'm **Pradyumna R N**, an Artificial Intelligence & Data Science engineer. I build end-to-end analyses — live API pipelines, SQL over tens of millions of rows, policy simulations, and dashboards people can actually interrogate — plus ML tools for sign language, web security, and document extraction.

[See the work](#featured-work) &nbsp;·&nbsp; [Portfolio](https://pradyumna-rn.github.io/) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/pradyumna-r-n-a44522358) &nbsp;·&nbsp; [Email](mailto:PradyumnaRN04@gmail.com)

---

## Featured work

A 32-million-row warehouse analysis, a live tooling-adoption pipeline, a 75-season sports model, a delivery-policy simulation, and an Excel workbook fed by live air-quality data. Each ships with its method, caveats, and recommendations written down — not just a chart.

<sub>01 · Data analytics · DuckDB SQL</sub>

### [Quick-Commerce Assortment & Basket Intelligence](https://github.com/Pradyumna-RN/Quick-Commerce-Assortment-Basket-Intelligence)

*What should a dark store stock, delist, and bundle when shelf space is finite?*

Order lines **32.4M** · SKUs making 80% of demand **9.1%** · Produce basket penetration **74.9%** · Top bundle lift **23.1×**

- **9.1% of SKUs generate 80% of demand** — 4,538 of 49,677 products carry the range; the tail consumes space and picker time.
- **Loyalty shows up as repeat share, not bigger baskets** — basket size stays flat (~10.1 items) while repeat share climbs 34.7% to 79.2% by order 21+.
- **Produce (74.9%) and dairy (67.7%) anchor baskets**; pantry drives traffic without loyalty (34.7% reorder).

<sub>3.21M orders · 206k customers · Pareto, lift & lifecycle analysis · Interactive dashboard</sub>

[Read the findings →](https://github.com/Pradyumna-RN/Quick-Commerce-Assortment-Basket-Intelligence)

<sub>02 · Data pipeline · APIs</sub>

### [AI Tooling 2026 — Attention vs. Adoption](https://github.com/Pradyumna-RN/AI-Tooling-2026-Attention-vs.-Adoption)

*If you're choosing an AI stack, should you follow GitHub stars or actual installs?*

Monthly installs modelled **1.24B** · Tools tracked, 3 live APIs **24** · Installs in the top 2 SDKs **68%** · Hype-gap range **−58 to +58**

- **Stars mislead.** Two SDKs absorb 68% of monthly installs across 24 tools, while some of the most-starred frameworks barely register.
- **Live pipeline, not a handed-out CSV** — GitHub REST, npm, and PyPI stats pulled, cached, and scored for attention, adoption, and maintenance separately.
- **The hype gap is the signal:** AutoGen (+58) is talked about far more than it is installed; OpenAI SDK (−58) is the opposite.

<sub>24 tools · 1.62M stars · Percentile scoring · Explicit limitations</sub>

[Explore the pipeline →](https://github.com/Pradyumna-RN/AI-Tooling-2026-Attention-vs.-Adoption)

<sub>03 · BI · Power BI</sub>

### [Formula 1 Analysis, 1950–2024](https://github.com/Pradyumna-RN/F1-analysis-1950-to-2024)

*Seven decades of drivers, constructors, and circuits in one explorable model.*

Seasons covered **1950–2024** · Races in the model **1,125** · Drivers in the model **861** · Source tables **14**

- **Full relational dataset** — races, results, standings, lap times, pit stops, qualifying, and circuits as Excel source tables.
- **Driver, constructor, and circuit views** with interactive filters by season, driver, team, and track.
- **Documented data model** — model and measure review notes kept in the repo, not in someone's head.

<sub>75 seasons · Power BI report (.pbix) · Refreshable from the dataset folder</sub>

[Open the report →](https://github.com/Pradyumna-RN/F1-analysis-1950-to-2024)

<sub>04 · Data analytics · Live Streamlit app</sub>

### [Olist Delivery Promise Optimization](https://github.com/Pradyumna-RN/olist-delivery-promise)

*How should a marketplace set its delivery promise, and what do late deliveries actually cost in satisfaction?*

Delivered orders analysed **95,344** · Orders arriving late **6.7%** · 1–2★ rate when late **62%** · Controlled odds ratio **15.8**

- **Lateness is a cliff, not a gradient** — the 1–2★ rate runs 9.1% when an order is early by 4+ days, then 32% at 1–3 days late, 68% at 4–7, and 79% beyond a week.
- **6.7% of orders produce 32.5% of all 1–2★ reviews** — and the effect survives controls: odds ratio 15.6 with route fixed effects, 16.6 with seller fixed effects.
- **Cap the worst routes; don't pad everything** — a 10% route-level late target touches 14 routes and costs 0.76 promised days network-wide. SP → RJ alone (7,925 orders, 14.1% late) is half the gain.

<sub>99,441 orders · DuckDB → statsmodels → Streamlit · Policy simulation with a temporal holdout</sub>

[Open the live app →](https://delivery-promise-optimization-olist-e-commerce-epc3zbxvtpzumin.streamlit.app/)

<sub>05 · Excel · Live API refresh</sub>

### [India City Air Quality Monitor](https://github.com/Pradyumna-RN/excel-air-quality-monitor-india)

*Where should clean-air attention go, and at which hours, when the data changes every hour?*

Cities tracked **5** · Kolkata average PM2.5 **145.3 µg/m³** · City-hours above US AQI 150 **44.3%** · Pooled peak hour **22:00**

- **Kolkata is the outlier, not the average** — 145.3 µg/m³ average and 100% of its 192 observed hours above US AQI 150; Delhi averages 104.4 (70.3%). The five-city mean of 71.7 hides both.
- **Every city has its own peak hour** — Delhi 08:00, Kolkata 22:00, Mumbai 13:00, Bengaluru 07:00, Chennai 23:00. One national "rush-hour" advisory would be mistimed in all five.
- **Weather links are city-specific and screening-only** — Delhi correlates +0.64 with humidity and −0.46 with wind; Kolkata −0.77 with temperature. One week of hourly, autocorrelated, modelled data.

<sub>5 cities · 960 observed city-hours · Excel + Power Query M · CAMS / Open-Meteo API</sub>

[Open the workbook →](https://github.com/Pradyumna-RN/excel-air-quality-monitor-india)

---

## More projects

Tools built for a specific job.

| Project | What it does |
|---|---|
| [Sign Language Recognition](https://github.com/Pradyumna-RN/SignLanguageRecongnition) | Machine learning · Real-time. Converts sign-language gestures into English text in real time, with speech output, dataset creation, classifier training, and SHAP/LIME explainability. |
| [Web Vulnerability Scanner](https://github.com/Pradyumna-RN/WebVulnerabilityScanner) | Security · Team project. Crawls web apps and tests forms and parameters for SQLi, XSS, and IDOR, then produces PDF/JSON reports with remediation steps. Built with Team GIGA_NINJAS. |
| [Extract-Tables](https://github.com/Pradyumna-RN/Extract-Tables) | Document intelligence. OCRs scanned PDFs into searchable documents, then extracts tables and metadata to structured JSON with Camelot. |
| [Health Anomaly Detection](https://github.com/Pradyumna-RN/Health-anomaly) | Machine learning · Anomaly detection. Flags anomalous health-log rows (heart rate, blood pressure, respiration, SpO₂) with Isolation Forest and plots them. |
| [Image Quality Checker](https://github.com/Pradyumna-RN/Image-quality-checker) | Computer vision. Classifies images as Sharp, Moderate, or Blurry from Laplacian variance. |
| [Omni Play](https://github.com/Pradyumna-RN/omni_play) | Mobile · Fork. Android/Kotlin project kept as a record of mobile work explored alongside the data and ML projects. |

---

## Skills

**Languages**  
Python, SQL, C, JavaScript, HTML & CSS

**Data & ML**  
DuckDB & warehouse modelling, Power BI dashboards, pandas · NumPy · matplotlib, scikit-learn, SHAP & LIME explainability, market-basket & Pareto analysis

**Tools**  
Git & GitHub, Jupyter Notebook, VS Code, MySQL, REST APIs, interactive HTML dashboards

---

## Certifications

- [Cyber Security and Privacy](https://drive.google.com/file/d/1qxRti4MTuJ0ndXIYUnjZ2jDuDglLajGc/view?usp=sharing) — pairs with the web vulnerability scanner work.
- [Data Science for Engineers](https://drive.google.com/file/d/1oV80j2Z1CX3jutF5VI4skt1y-9FKoAFE/view?usp=sharing) — foundation for the analytics projects above.
- [Front End Web Development](https://drive.google.com/file/d/16AbRo0CHOGqt5n91KBuMXS9HD2VrjMM7/view?usp=sharing) — HTML, CSS, and sites like the portfolio.
- [Python for Data Science](https://drive.google.com/file/d/1ZNGPvOiQR2MujVLc6cDnAbbCDbXY6ilp/view?usp=sharing) — the through-line across every repo here.

---

## Looking for a DS / ML intern who ships the analysis and writes it up.

Based in Bengaluru. Fastest replies by email.

[Email me](mailto:PradyumnaRN04@gmail.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/pradyumna-r-n-a44522358) &nbsp;·&nbsp; [Portfolio](https://pradyumna-rn.github.io/)

<sub>PradyumnaRN04@gmail.com · Every number above comes from a public repo on this profile.</sub>
