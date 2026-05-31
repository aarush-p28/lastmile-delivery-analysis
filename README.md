# Last-Mile Delivery Operations Analysis

## Overview

This project analyses 43,000+ last-mile delivery records to diagnose delay patterns across urban, semi-urban, and rural regions under varying traffic conditions. Using grouped statistical analysis, heatmaps, and uncertainty-aware interpretation, it identifies where delivery-time variability is highest and why — with a focus on surfacing operationally actionable risk signals rather than just descriptive statistics.

The core finding: semi-urban regions under congestion conditions exhibit significantly higher delivery-time variability than urban or rural counterparts — a risk pattern with direct implications for SLA design, route planning, and resource allocation.

## Business Context

Last-mile delivery is one of the most operationally complex and risk-exposed segments of any supply chain. Delays compound across the network, erode customer trust, and inflate operational costs. For a logistics or e-commerce firm, understanding *where* and *why* delays cluster — by geography, traffic condition, and time — is a prerequisite for building resilient delivery operations.

This analysis approaches last-mile delivery as an operational risk problem: identifying the conditions under which performance KPIs are most likely to breach acceptable thresholds, and quantifying the magnitude and distribution of that risk. This framing connects directly to Key Risk Indicator (KRI) engineering and operational risk monitoring in supply chain management.

## Methodology

**Dataset:** 43,000+ delivery records covering order details, delivery timestamps, geographic classifications (urban/semi-urban/rural), and traffic condition flags

**Analytical approach:**
- Exploratory Data Analysis (EDA) to understand data structure, distributions, and missing values
- Grouped statistical analysis — mean, median, standard deviation of delivery times by region and traffic condition
- Heatmap visualisation to surface interaction effects between geography and traffic on delivery time
- Uncertainty-aware interpretation — distinguishing statistically robust findings from noise in smaller subgroups
- Identification of high-variability segments as operational risk zones

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## Key Findings

- **Semi-urban regions under congestion** exhibit the highest delivery-time variability — making them the highest-risk segment for SLA breach, despite not necessarily having the longest average delivery times
- Urban regions show higher average delays under peak traffic but lower variability — more predictable and therefore more manageable from a risk standpoint
- Rural deliveries show consistently high average times but low variance — a different risk profile requiring different mitigation strategies
- Traffic condition is a stronger predictor of delay variance than geographic classification alone — suggesting route-level congestion data should be a primary input to dynamic SLA design
- Identified data limitations and subgroup sample size constraints, documenting where findings are robust versus directional

## Operational Risk Implications

The analysis maps directly to supply chain KRI design:
- **High-variability semi-urban segments** → candidate for a Delivery Delay Index KRI with tighter alert thresholds
- **Traffic-condition interaction** → suggests a dynamic risk weighting approach rather than static regional classification
- **Uncertainty documentation** → models the kind of honest analytical framing expected in ORM reporting

## Repository Structure

```
lastmile-delivery-analysis/
├── notebook.ipynb          ← Main analysis notebook
├── requirements.txt        ← Python dependencies
├── outputs/                ← Visualisation exports
│   ├── regional_delay_heatmap.png
│   ├── traffic_variability_boxplot.png
│   └── delay_distribution_by_region.png
└── README.md
```

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

## Concepts Demonstrated

`Exploratory Data Analysis` `Operational Risk` `Supply Chain Analytics` `KPI Engineering` `Statistical Analysis` `Heatmap Visualisation` `Uncertainty Quantification` `Python` `Pandas` `Seaborn`

## Author

**Aarush Pakhale**
B.E. Electronics & Telecommunications, PICT Pune
[LinkedIn](https://www.linkedin.com/in/aarush-pakhale-204254323) | aarushpakhale05@gmail.com
