# HealthStat Hospital Efficiency Insights – Project Overview

## Goal of the Project
The goal of this project is to investigate hospital efficiency within the HealthStat network in order to surface opportunities to minimize waste and improve operational performance across facilities.  

**HealthStat is a fictitious healthcare provider network that operates 151 hospitals with over 627 surgeons and approximately 26,000 annual discharges. The organisation is dedicated to delivering high-quality care while maintaining cost-effectiveness and operational sustainability.**

## Background
The leadership team has identified **hospital efficiency**—defined as reducing waste of equipment, supplies, ideas, and energy—as a critical focus area for long-term success. Two primary performance metrics have been selected for evaluation: **Length of Stay (LOS)** and **Cost per Discharge**. These measures are central to understanding both patient throughput and resource utilisation across the network.  

## Objectives
Now that the company has invested in enhanced analytics capabilities, the objective is to benchmark hospital performance, uncover drivers of inefficiency, and provide data-driven recommendations. The project aims to balance efficiency improvements with patient safety and quality of care by:  
1. Identifying high- and low-performing hospitals to establish benchmarks and share best practices.  
2. Highlighting structural and clinical factors (e.g., severity of illness, mortality risk, regional variation) that influence LOS and costs.

## Dataset Structure
The dataset consisted of one table including information about facility name, health service area, provider licence number, severity of illness discription etc.
<img width="467" height="314" alt="image" src="https://github.com/user-attachments/assets/579419f6-3c60-4d05-b8e7-024f06d6c2cc" />

## Insights Summary

#### In order to evaluate hospital efficiency, we focused on the following key metrics:
- **Length of Stay (LOS)**: The average number of days a patient spends in the hospital per discharge.  
- **Cost per Discharge**: The average cost incurred for each patient discharge.  
- **Severity and Mortality Risk**: Clinical complexity factors that influence both LOS and costs.  
- **Patient Disposition**: Where patients go after discharge, an indicator of recovery outcomes and care pathways.  

#### Length of Stay (LOS)
- The overall network average LOS is **2.65 days**, indicating relatively efficient operations.  
- **High-LOS hospitals**: Kings County (12 days), Interfaith (9.3 days), Memorial (9.1 days). These values suggest complex cases or inefficiencies.  
- **Low-LOS hospitals**: Northern Dutchess (1.37 days), St. Elizabeth (1.6 days), Alice Hyde (1.7 days). These hospitals show strong efficiency but may risk premature discharges.  
- Benchmarking best practices from low-LOS hospitals can help improve mid- and high-LOS facilities.  

#### Cost per Discharge
- The average cost per discharge across the network is **$21K**.  
- **High-cost hospitals**: Memorial ($64K), Kings County ($60K), Interfaith ($35K). These far exceed the network average.  
- **Low-cost hospitals**: Alice Hyde ($12K), St. Elizabeth ($13K), Northern Dutchess ($14K). These deliver care at ~33–40% lower cost than average.  
- Some hospitals incur high costs despite average LOS, suggesting inefficiencies in resource usage rather than patient complexity.  

#### Severity and Mortality Risk
- **Extreme severity of illness** adds +8.96 days LOS and +$37.3K per discharge.  
- **Extreme risk of mortality** adds +6.09 days LOS and +$24.25K per discharge.  
- Case complexity is the strongest driver of both LOS and costs, highlighting the importance of risk-adjusted benchmarking.  

#### Patient Disposition
- At efficient hospitals (e.g., Northern Dutchess), **82% of patients are discharged home/self-care**, with smaller proportions requiring skilled nursing or rehab. 
- This indicates effective recovery planning and reduced reliance on costly extended-care facilities.  
- Hospitals with lower home-discharge rates may need to optimize post-acute care coordination.

  ## Recommendations
- **Mid-Performing Hospitals**: Focus improvement efforts on hospitals with moderate discharge volumes but higher-than-average LOS (e.g., Interfaith, Memorial). These facilities represent the greatest opportunity for efficiency gains.  
- **Low-LOS & Low-Cost Benchmarks**: Study Northern Dutchess, St. Elizabeth, and Alice Hyde to identify best practices in discharge planning and care pathways. Replicate these models across other hospitals where possible.  
- **High-Cost Outliers**: Investigate hospitals such as Memorial and Kings County, where costs per discharge are disproportionately high ($60K–$64K) compared to the network average ($21K). Determine whether costs are justified by case complexity or due to inefficiencies.  
- **NYC Hospitals**: Explore cost-control initiatives in New York City facilities, which consistently show higher LOS (+1.68 days) and costs (+$15K). Distinguish between structural cost drivers (e.g., labor, infrastructure) and operational inefficiencies.  
- **High-Severity Patients**: Develop specialized care pathways for patients with extreme severity and mortality risk, which currently drive the largest increases in LOS (+9 days) and costs (+$37K). Focus on safe LOS reduction while minimizing readmissions.  
- **Specialty Models**: Use Northern Dutchess and University Hospital as benchmarks for efficiency in specialized care (orthopedics). Encourage adoption of specialty-driven process optimization where patient mix supports it.

## Dashboard
The dashboard can be found in Power BI [here](https://app.powerbi.com/healthstat/hospital-efficiency-dashboard). This dashboard enables users to filter by hospital, health service area, and diagnosis category, and focuses on trends and values in efficiency metrics, cost metrics, and patient outcome metrics.

<img width="589" height="330" alt="image" src="https://github.com/user-attachments/assets/ed31297c-0841-4b5d-b9e0-bf60729988ed" />
<img width="590" height="332" alt="image" src="https://github.com/user-attachments/assets/e80c4c52-bef5-481e-90cd-e4a728578331" />
<img width="591" height="329" alt="image" src="https://github.com/user-attachments/assets/ea0d5bfc-a8dc-4068-b700-988377b51dab" />







