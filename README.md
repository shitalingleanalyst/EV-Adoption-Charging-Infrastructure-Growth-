# EV-Adoption-Charging-Infrastructure-Growth
1. Project Title <br>
Electric Vehicle Adoption & Charging Infrastructure Growth in India <br>

An interactive Power BI dashboard project exploring EV registration
trends, state-wise public charging infrastructure and future charging
station requirements in India.<br>

2. Short Description <br>

This project analyses electric vehicle registrations from 2015 to 2026
and public EV charging infrastructure across Indian states and union
territories. It combines data cleaning, visualisation and scenario-based
forecasting to help users understand adoption patterns, infrastructure
distribution and potential future charging needs.<br>

3. Tech Stack<br>
- 📊Power BI Desktop -- Interactive dashboards, charts, maps, KPI
  cards and slicers.<br>
- 📂Power Query -- Data transformation and preparation for
  visualisation.<br>
- 🧠DAX (Data Analysis Expressions) -- Measures, calculated tables
  and forecasting calculations.<br>
- Python (Pandas) -- Combining yearly Excel files, cleaning data
  and validating records.<br>
- VS Code -- Python script development and execution.<br>
- Microsoft Excel -- Source data storage and review.<br>
- 📝Data Modelling -- Organising datasets and measures for dashboard
  analysis.<br>
- 📁File formats -- .pbix for Power BI reports, .xlsx for
  datasets and .webp for dashboard previews.<br>
  
4. Data Sources<br>
   
EV Registration Data<br>
- Source: VAHAN Dashboard, Ministry of Road Transport and Highways
  (MoRTH), Government of India.<br>
- Period: 2015--2026 (2026 is a partial year).<br>
- Coverage: Indian states and union territories.<br>
- Fuel categories: ELECTRIC(BOV) and PURE EV.<br>
- Fields: Year, State, Fuel_Type, EV_Registrations and source
  information.<br>
- Cleaned dataset: 531 records across 6 columns. A total of 35
  records from 2021 are flagged for source review.<br>
  
Charging Infrastructure Data<br>
- Source: Ministry of Heavy Industries (MHI), Government of India,
  report published on 16 December 2025.<br>
- Coverage: 36 states and union territories.<br>
- Fields: State, total charging stations, fast chargers, slow
  chargers and source information.<br>
- Reported totals: 29,151 public charging stations, 8,805 fast
  chargers and 20,346 slow chargers.<br>
- Scope: A cumulative reporting snapshot, not a year-by-year
  historical series.<br>

5. Features / Highlights<br>
   
Business Problem<br>
EV adoption varies across Indian states, while public charging
infrastructure is unevenly distributed. Understanding registration
trends alongside charging availability can help identify regions for
further infrastructure assessment and planning.<br>

Goal of the Dashboard<br>
- Analyse EV registration trends from 2015 to 2026.<br>
- Compare EV adoption across states and fuel categories.<br>
- Examine the distribution of public charging stations, fast chargers
  and slow chargers.<br>
- Estimate future charging station requirements for 2027--2030 under a
  growth scenario.<br>
  
Dashboard 1: Electric Vehicle Adoption in India<br>

- KPI Cards: Display total EV registrations, number of years and
  states covered.<br>
- Interactive Slicers: Filter the report by year, state and fuel
  type.<br>
- Year-wise Registration Trend: Line charts show changes in annual
  EV registrations.<br>
- Top States: A bar chart ranks states by EV registrations.<br>
- State-wise Map: Visualises geographic differences in EV
  adoption.<br>
- Fuel Type Distribution: A donut chart compares ELECTRIC(BOV) and
  PURE EV registrations.<br>

 Electric Vehicle Adoption in India<br>

![Electric Vehicle Adoption in India](https://github.com/shitalingleanalyst/EV-Adoption-Charging-Infrastructure-Growth-/blob/main/EV%20adoption.png)<br>
  
Dashboard 2: Charging Infrastructure in India<br>

- KPI Cards: Show total public charging stations, fast chargers
  and slow chargers.<br>
- Top 10 States: Ranks states by public charging station count.<br>
- State-wise Map: Displays the geographic distribution of charging
  infrastructure.<br>
- Fast vs Slow Chargers: Compares charger types nationally and
  across states.<br>
- State-wise Details: A table provides detailed station and
  charger counts.<br>

  Charging Infrastructure in India<br>
![Charging Infrastructure in India<br>](https://github.com/shitalingleanalyst/EV-Adoption-Charging-Infrastructure-Growth-/blob/main/Charging%20Infrastructure.png)<br>
  
Dashboard 3: Future Demand<br>

- EV Registration Forecast: Displays projected registration growth
  with a forecast confidence band.<br>
- Additional Stations Required: Estimates the number of additional
  public charging stations for 2027--2030.<br>
- Existing vs Required Stations: Compares the December 2025
  baseline with projected requirements.<br>

   Future Demand<br>
![Future Demand](https://github.com/shitalingleanalyst/EV-Adoption-Charging-Infrastructure-Growth-/blob/main/Future%20Demands.png)<br>
  
Forecasting Methodology<br>
The scenario uses approximately 22% annual EV registration growth, based
on the 2023--2025 compound growth rate. It assumes a constant ratio of
approximately 272 cumulative registrations per public charging station,
based on 7,936,410 registrations through 2025 and 29,151 stations.<br>

|  Year   |  Estimated total stations  |  Additional stations vs. 2025  |<br>
| 2027    |                  52,598    |                    23,447      |<br>
| 2028    |                  68,318    |                    39,167      |<br>
| 2029    |                 87,496     |                   58,345       |<br>
| 2030    |                 110,893    |                    81,742      |<br>

These are approximate scenario estimates, not official government
targets or guaranteed forecasts. Cumulative registrations are used as a
proxy for the active EV fleet; vehicle retirements, charger utilisation
and charging capacity are not included. The 2026 registration data is
incomplete.<br>

Business Impact & Insights<br>
- Policy Planning: Helps policymakers assess regional EV adoption
  and infrastructure distribution.<br>
- Infrastructure Investment: Supports initial identification of
  regions for further charging network analysis.<br>
- Market Analysis: Helps businesses compare state-level EV
  registration patterns.<br>
- Future Planning: Provides a scenario-based estimate of charging
  station expansion needs.<br>
