# IE434 DeepDive Group5 Project7

Team Members (in alphabetical order): 
Junhong Huang(jh136@illinois.edu), Yaoxi Tan(yaoxit2@illinois.edu), Shicheng Zhang (sz90@illinois.edu), Mengjia Zhou (mengjia9@illinois.edu) 

## Project Overview
### Project Statement

This project aims to **predict real-time energy prices** at the ILLINOIS.HUB pricing node in the MISO (Midcontinent Independent System Operator) electricity market using machine learning techniques.

Energy is essential to modern society, powering both industrial operations and daily life. However, electricity prices in wholesale markets are highly volatile, fluctuating due to multiple interconnected factors:

- Supply-demand dynamics: Real-time balance between electricity generation and consumption
- Weather conditions: Temperature extremes drive heating/cooling demand
- Temporal patterns: Predictable cycles across hours, days, weeks, and seasons
- Regional influences: Neighboring market prices and transmission constraints

This volatility creates uncertainty for energy consumers and market participants, leading to inefficient energy usage and increased costs.

Therefore, by developing a robust predictive model, accurate price prediction can deliver significant benefits:

- Market Understanding: Identify primal factors of energy price
- Cost Optimization: Enable strategic timing of energy consumption to minimize expenses
- Trading Intelligence: Support informed decision-making for energy market participants


### Technical Approach

#### Target and Features
At this initial stage, we have identified our prediction target, input features, and data sources based on preliminary analysis of the energy market structure.

**Target Variable**
- Real-time Locational Marginal Price (LMP) for ILLINOIS.HUB ($/MWh, hourly)

**Input Features**
- **Market data**: Forecasted load, day-ahead prices, neighboring hub prices
- **Temporal data**: Hour of day, day of week, month
- **Weather data**: Temperature, humidity, wind speed

#### Data Sources

- MISO Official Data Portal: https://www.misoenergy.org/markets-and-operations/real-time--market-data/
- NOAA Weather Forecasts: https://www.ncei.noaa.gov/products/weather-climate-models/national-digital-forecast-database


#### Model Architecture

We will employ **Recurrent Neural Networks (RNN)**, as recommended in the project description. 

RNNs are ideal for this task because energy prices exhibit strong **temporal dependencies**—the price at time *t* depends on prices at *t-1*, *t-2*, and earlier periods, which naturally aligns with the time-series nature of energy markets.


## Project Structure - Current Ver.

'''
IE434_DeepDive_Group5_Project7/
│
├── README.md
├── LICENSE
│
├── data/
│   └── sample_data.csv
│
└── notebooks/
    └── sample_notebook.ipynb
'''

## Current Progress - TBD
**Milestone 1**
- Completed:
- Next Steps:


## License
This project is licensed under the **MIT License**. See _LICENSE_ for details.


## References - TBD


## Contact
For questions, suggestions and collaboration, please contact any team member listed above.
Project Repository: https://drive.google.com/drive/folders/14uoo-KpisCysMvHcoLoOqwaSuZ_4wYNE?usp=drive_link


---
_Last updated: Sep 29, 2025_
