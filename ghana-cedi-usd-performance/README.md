# 💱 Performance Trend of the Ghana Cedi Against the US Dollar (1993–2023)

<div class='tableauPlaceholder' id='viz1796402749824' style='position: relative'><noscript><a href='#'><img alt='Cedi trend vs USD ' src='https:&#47;&#47;public.tableau.com&#47;static&#47;images&#47;Ex&#47;ExchangerateofGHCVSUSD&#47;CeditrendvsUSD&#47;1_rss.png' style='border: none' /></a></noscript><object class='tableauViz'  style='display:none;'><param name='host_url' value='https%3A%2F%2Fpublic.tableau.com%2F' /> <param name='embed_code_version' value='3' /> <param name='site_root' value='' /><param name='name' value='ExchangerateofGHCVSUSD&#47;CeditrendvsUSD' /><param name='tabs' value='no' /><param name='toolbar' value='yes' /><param name='static_image' value='https:&#47;&#47;public.tableau.com&#47;static&#47;images&#47;Ex&#47;ExchangerateofGHCVSUSD&#47;CeditrendvsUSD&#47;1.png' /> <param name='animate_transition' value='yes' /><param name='display_static_image' value='yes' /><param name='display_spinner' value='yes' /><param name='display_overlay' value='yes' /><param name='display_count' value='yes' /><param name='language' value='en-US' /></object></div>                <script type='text/javascript'>                    var divElement = document.getElementById('viz1796402749824');                    var vizElement = divElement.getElementsByTagName('object')[0];                    if ( divElement.offsetWidth > 800 ) { vizElement.style.minWidth='1700px';vizElement.style.maxWidth='1800px';vizElement.style.width='100%';vizElement.style.height='2027px';} else if ( divElement.offsetWidth > 500 ) { vizElement.style.minWidth='1700px';vizElement.style.maxWidth='1800px';vizElement.style.width='100%';vizElement.style.height='2027px';} else { vizElement.style.width='100%';vizElement.style.height='1027px';}                     var scriptElement = document.createElement('script');                    scriptElement.src = 'https://public.tableau.com/javascripts/api/viz_v1.js';                    vizElement.parentNode.insertBefore(scriptElement, vizElement);                </script>

### 🔗 [Click here to interact with the live dashboard on Tableau Public](https://public.tableau.com:9443/views/ExchangerateofGHCVSUSD/CeditrendvsUSD?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)



---

## 📌 Project Overview
* **Objective:** Analyze 30 years of historical exchange rate fluctuations between the Ghanaian Cedi (GHS) and the US Dollar (USD) across Ghana's 4th Republic, evaluating both long-term depreciation trends and performance across different presidential administrations.
* **Key Metrics:** Yearly Average Exchange Rate (GHS per USD \$1) and Compound Annual Growth Rate (CAGR %).
* **Tools Used:** Tableau Public, [Excel / SQL / Python]

---

## 💡 Key Insights & Findings
* **30-Year Depreciation Trajectory:** Between 1993 and 2023, the US Dollar appreciated against the Cedi at an overall **18.6% CAGR**, moving from an annual average of **GHS 0.06 in 1993** to **GHS 10.73 in 2023** (adjusted for the 2007 redenomination).
* **Sharp Acceleration (2021–2023):** After remaining relatively steady between 2019 (GHS 5.22) and 2021 (GHS 5.81), the exchange rate experienced its steepest nominal jump on record—surging from **GHS 5.81 in 2021** to **GHS 8.27 in 2022**, and reaching **GHS 10.73 in 2023**.
* **Presidential Period Comparison (CAGR):**
  * **Highest Depreciation Rate:** The **Rawlings administration (1993–2000)** saw the highest annualized USD growth rate at **35.5% CAGR**.
  * **Lowest Depreciation Rate:** The **Kufuor administration (2001–2008)** recorded the slowest annualized depreciation at **5.6% CAGR**.
  * **Post-Redenomination Stability:** Since the **2007 Cedi redenomination**, the overall CAGR has held at **16.5%**, showing closely aligned rates across the **Mills-Mahama (2009–2016) at 15.7%** and **Akufo-Addo (2017–2023) at 16.2%** administrations.

---

## 🛠️ Data Preparation & Tableau Features
* **Data Source:** UN Food and Agriculture Organization's (FAO) statistical database
* **Data Preparation:** Standardized pre-2007 exchange rates to account for the 2007 Cedi redenomination (10,000 old Cedis = 1 new Ghana Cedi) and grouped records by presidential tenure.
* **Tableau Techniques:** 
  * Custom **CAGR calculated fields** dynamically segmented by political regime and historical milestones.
  * Interactive dashboard filters for **Year**, **Months**, and **Period/Regime** to allow granular drill-downs.

---

## 📂 Repository Structure
```text
├── data/                   # Historical GHS/USD exchange rate dataset
├── images/                 # Dashboard preview image for README
└── README.md               # Project documentation and key findings
```

---

## 📬 Contact
* **Tableau Public:** https://public.tableau.com/app/profile/nathaniel.parker4323/vizzes
* **LinkedIn:** https://www.linkedin.com/in/nathaniel-parker-phd-41251984/
