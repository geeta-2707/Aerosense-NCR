# AeroSense NCR

Build a complete, high-quality SIH 2026 prototype for:
SIH26082 — Air Pollution–Weather Coupled Forecasting System (Delhi NCR Focus)
Ministry of Earth Sciences (MoES)
Theme: Disaster Management
Type: Software
PROJECT NAME:
AeroCast NCR
Tagline: “Predicting the air we breathe by understanding the weather that moves it.”
IMPORTANT:
This is NOT a generic AQI dashboard.
Do NOT build a simple weather + AQI website.
The core concept is a COUPLED AIR POLLUTION + WEATHER INTELLIGENCE PLATFORM that explains how meteorological conditions influence pollutant concentration and uses those relationships to forecast pollution risk over the next 72 hours.
The prototype must look like a serious government-grade decision-support platform that could eventually be used by environmental authorities, disaster-management authorities, researchers and public-health officials.
Build the COMPLETE frontend, backend structure, database schema, components, navigation, dashboards, charts, map interfaces, forecasting interface, alerts, explainability, simulation tools and demo-data architecture.
Initially use realistic DEMO DATA.
Do NOT fabricate claims that the system is using real CPCB/ERA5/NASA data.
Create the architecture so real APIs/datasets can be integrated later without redesigning the application.
==================================================
1. CORE PROBLEM
==================================================
Traditional AQI forecasting can treat meteorology and pollutant behaviour separately.
AeroCast NCR should demonstrate the concept of coupling:
WEATHER
Temperature
Humidity
Wind speed
Wind direction
Rainfall
Pressure
Planetary Boundary Layer / atmospheric mixing indicators
+
POLLUTION
PM2.5
PM10
NO2
O3
SO2
CO
+
POTENTIAL POLLUTION SOURCES
Crop/stubble burning
Traffic
Industrial activity
Dust
Fire hotspots
↓
COUPLED INTELLIGENCE ENGINE
↓
72-HOUR POLLUTION FORECAST
↓
SPATIAL RISK MAP
↓
EXPLANATION OF WHY POLLUTION IS EXPECTED TO RISE/FALL
↓
EARLY WARNING + DECISION SUPPORT
==================================================
2. DESIGN PHILOSOPHY
==================================================
The website must NOT look like a student project.
Design it like a professional environmental intelligence / government command center.
Visual style:
- Premium
- Clean
- Scientific
- Data-dense but understandable
- Modern
- Professional
- Responsive
- Accessible
- Strong information hierarchy
Avoid:
- excessive gradients
- cartoon graphics
- excessive glassmorphism
- random AI-looking glowing effects
- unnecessary animations
- generic SaaS template appearance
- huge empty hero sections
- fake statistics
- meaningless AI badges
Use:
- dark/light command-center compatible interface
- clean cards
- subtle shadows
- professional typography
- clear status indicators
- maps
- charts
- timelines
- risk badges
- tooltips
- contextual explanations
Color semantics:
GREEN = Good
YELLOW = Moderate
ORANGE = Poor
RED = Very Poor
DARK RED / MAROON = Severe / Critical
Do not rely only on color. Always include text/icons/status labels.
==================================================
3. APPLICATION STRUCTURE
==================================================
Create the following main navigation:
1. Overview
2. Live Air Quality
3. Weather Conditions
4. Coupling Intelligence
5. 72-Hour Forecast
6. Pollution Movement
7. Risk Map
8. Source Attribution
9. What-If Simulator
10. Alerts & Early Warning
11. Historical Analytics
12. Model / Data Health
13. Reports
14. Settings
Sidebar should remain clean and collapsible.
Top navigation:
- Current date/time
- Data status
- Selected region
- Notification icon
- User/profile
- Demo Mode indicator
==================================================
4. OVERVIEW / COMMAND CENTER
==================================================
Create a highly polished command-center homepage.
Header:
AeroCast NCR
Air Pollution–Weather Coupled Intelligence
Subtitle:
“72-hour atmospheric pollution forecasting and decision support for Delhi NCR.”
Location selector:
Delhi NCR
Delhi
Gurugram
Noida
Ghaziabad
Faridabad
Main KPI cards:
1. Current AQI
2. PM2.5
3. PM10
4. Temperature
5. Humidity
6. Wind Speed
7. PBL / atmospheric mixing status
8. Current Risk Level
Each KPI must show:
- current value
- unit
- trend
- last updated
- status
Example:
PM2.5
184 µg/m³
↑ 12% from previous hour
VERY POOR
Create a prominent:
“72-HOUR OUTLOOK”
with:
NOW
+12 HOURS
+24 HOURS
+48 HOURS
+72 HOURS
Each stage shows:
- expected PM2.5
- AQI category
- risk
- confidence
Create:
“WHY IS THE RISK CHANGING?”
Dynamic explanation card.
Example demo:
“Low wind speed is reducing pollutant dispersion.”
“Stable atmospheric conditions are increasing accumulation.”
“Upwind fire activity may contribute additional particulate load.”
Make these explanations data-driven from the demo logic.
==================================================
5. LIVE AIR QUALITY
==================================================
Create a dedicated air-quality dashboard.
Pollutants:
PM2.5
PM10
NO2
O3
SO2
CO
Show:
- current concentration
- AQI category
- hourly trend
- station comparison
- daily trend
- threshold indicators
Create interactive pollutant selector.
Charts:
- PM2.5 hourly line chart
- PM10 hourly line chart
- NO2 trend
- O3 trend
- pollutant comparison
Station table:
Station
Location
PM2.5
PM10
AQI
Trend
Status
Last update
Example Delhi stations:
Anand Vihar
RK Puram
Punjabi Bagh
ITO
Dwarka
Rohini
Greater Noida
Noida
Gurugram
Clearly label all prototype values as DEMO DATA.
==================================================
6. WEATHER CONDITIONS
==================================================
Create a weather intelligence dashboard.
Variables:
Temperature
Relative Humidity
Wind Speed
Wind Direction
Rainfall
Surface Pressure
Solar Radiation
Atmospheric Stability
PBL Height / mixing indicator
Show:
Current conditions
Hourly trends
Wind direction visualization
Weather timeline
Create a wind visualization using arrows/compass.
Important:
Show WHY weather matters for pollution.
Example:
Low wind:
“Poor dispersion potential”
High wind:
“Improved dispersion potential”
Rain:
“Potential wet deposition / pollutant removal”
Stable atmosphere:
“Higher accumulation potential”
==================================================
7. COUPLING INTELLIGENCE
==================================================
THIS IS THE CORE DIFFERENTIATOR.
Do NOT simply place weather and pollution charts next to each other.
Create a dedicated “Coupling Intelligence Engine”.
Visualize relationships:
Wind Speed → Dispersion
Humidity → Particle behaviour
Rainfall → Removal
Temperature → Atmospheric stability
PBL Height → Vertical mixing
Fire activity → Potential particulate contribution
Create a dynamic:
“ATMOSPHERIC CONDITIONS → POLLUTION RESPONSE”
flow.
Example:
Wind speed ↓
+
PBL height ↓
+
No rainfall
↓
Dispersion potential ↓
↓
PM2.5 accumulation ↑
↓
Risk increases
Create a “Coupling Score” from 0–100.
Example:
Dispersion Potential: 28/100
Accumulation Potential: 82/100
Pollution Risk: HIGH
Clearly explain that this is a prototype analytical framework and not a scientifically validated atmospheric chemistry model.
==================================================
8. 72-HOUR FORECAST
==================================================
Create the most important forecasting page.
Show:
72-hour timeline.
Allow selection:
PM2.5
PM10
AQI
NO2
O3
Chart:
Observed → Forecast
Differentiate historical/current data and forecast visually.
For each forecast period show:
Predicted value
Risk category
Confidence
Main contributing factors
Example:
+24h
PM2.5: 238
Risk: VERY HIGH
Confidence: 78%
Factors:
Low wind
Stable atmosphere
No rainfall
Upwind fire activity
Create forecast summary:
“Pollution expected to intensify over central/eastern NCR during the next 24–36 hours.”
Again, prototype/demo prediction only.
==================================================
9. RISK MAP
==================================================
Create an interactive Delhi NCR map.
Map areas:
Delhi
Noida
Greater Noida
Ghaziabad
Gurugram
Faridabad
Show pollution risk spatially.
Layers:
Current AQI
PM2.5
72-hour forecast
Wind direction
Potential pollution sources
Fire hotspots
Risk zones
Allow:
- zoom
- pan
- layer switching
- click region
- legend
- time slider
Clicking a region should open a detail panel.
Example:
ANAND VIHAR
Current PM2.5
Forecast PM2.5
Risk
Weather
Dispersion
Major contributing factors
Trend
==================================================
10. POLLUTION MOVEMENT / PLUME VIEW
==================================================
Create a visually impressive pollution movement visualization.
Show:
Potential source area
↓
Wind direction
↓
Pollution transport
↓
Delhi NCR
Use animated particles/arrows if performance allows.
Example scenario:
Punjab/Haryana fire hotspot
→ prevailing wind
→ NCR
Do NOT claim that the prototype accurately performs atmospheric plume modelling unless a real plume model is integrated.
Label this feature:
“Potential Pollution Transport Visualization”
==================================================
11. SOURCE ATTRIBUTION
==================================================
Create a page explaining possible contributors to pollution.
Categories:
Traffic
Industry
Dust
Construction
Crop residue burning
Fire hotspots
Meteorological stagnation
Show estimated contribution as:
Illustrative / Demo Attribution
Use a stacked bar or donut chart.
IMPORTANT:
Clearly label source attribution as:
“Prototype estimation — not official source apportionment.”
==================================================
12. WHAT-IF SIMULATOR
==================================================
This should be one of the strongest demo features.
Create a scenario laboratory.
Title:
“Atmospheric Scenario Lab”
Allow users to change:
Temperature
Humidity
Wind Speed
Wind Direction
Rainfall
PBL / mixing condition
Fire hotspot intensity
Example:
Current:
Wind = 3 km/h
Scenario:
Wind = 8 km/h
Click:
RUN SCENARIO
Then show:
Current PM2.5 risk
Scenario PM2.5 risk
Change
Risk category
Also explain WHY the change happened.
Example:
“Higher wind increases dispersion potential, reducing estimated accumulation risk.”
Create multiple presets:
1. Calm Winter Morning
2. Strong Wind Scenario
3. Rainfall Scenario
4. Severe Stagnation
5. High Upwind Fire Activity
==================================================
13. ALERTS & EARLY WARNING
==================================================
Create alert system.
Alert severity:
INFO
WATCH
WARNING
SEVERE
Example:
SEVERE POLLUTION WARNING
Expected in:
18 hours
Region:
East Delhi
Reason:
Low wind + stable atmosphere + high particulate concentration
Expected PM2.5:
> 300 µg/m³
Recommended response:
Increase monitoring
Prepare public advisory
Increase station observation frequency
Create alert history.
Allow:
Acknowledge
Dismiss
View details
==================================================
14. HISTORICAL ANALYTICS
==================================================
Create historical analysis page.
Filters:
Date
Region
Pollutant
Weather variable
Charts:
PM2.5 vs Wind Speed
PM2.5 vs Humidity
PM2.5 vs Rainfall
PM2.5 vs PBL
AQI seasonal trend
Pollution episodes
Create correlation visualization.
Example insight:
“When wind speed remained below X km/h, PM2.5 accumulation increased in this demo dataset.”
Never claim causation from correlation alone.
==================================================
15. DATA HEALTH / MODEL HEALTH
==================================================
Create technical transparency page.
Show:
Data sources
Last update
Data completeness
Missing values
API status
Forecast status
Model status
Example:
CPCB:
Connected / Demo
Weather:
Demo
Fire Data:
Demo
Forecast Engine:
Operational
Add:
“Demo Mode”
banner so judges understand which data is simulated.
This is important for credibility.
==================================================
16. REPORT GENERATION
==================================================
Create a report page.
Allow user to generate:
Daily Air Quality Report
72-Hour Forecast Report
High-Risk Area Report
Pollution Episode Report
Report should contain:
- selected area
- current status
- forecast
- risk
- weather conditions
- contributing factors
- alerts
Provide printable report layout.
==================================================
17. USER ROLES
==================================================
Create role-ready architecture.
Roles:
Administrator
Environmental Analyst
Disaster Management Officer
Researcher
Public Viewer
For prototype, login can use demo accounts.
Permissions should be structured so that:
- Officers can view alerts and reports
- Analysts can inspect data
- Admin can configure data sources
- Public view has simplified information
==================================================
18. DATABASE SCHEMA
==================================================
Prepare database architecture for future real data.
Tables:
air_quality_observations
weather_observations
forecast_predictions
locations
monitoring_stations
fire_events
risk_assessments
alerts
scenario_runs
data_sources
model_runs
users
Air quality fields:
id
station_id
timestamp
latitude
longitude
pm25
pm10
no2
o3
so2
co
aqi
Weather fields:
id
location_id
timestamp
temperature
humidity
wind_speed
wind_direction
rainfall
pressure
solar_radiation
pbl_height
Forecast fields:
id
location_id
forecast_time
generated_at
pollutant
predicted_value
risk_level
confidence
model_version
==================================================
19. DEMO DATA ENGINE
==================================================
Create realistic structured demo data.
Do NOT hardcode random numbers directly into UI components.
Create centralized demo data files/services.
Allow easy replacement later with APIs.
Create at least:
- 10 monitoring stations
- 72 hourly forecast records
- weather observations
- pollutant observations
- fire hotspot records
- risk scores
- alert records
Use realistic Delhi NCR ranges.
Clearly mark all demo data.
==================================================
20. FORECAST ENGINE
==================================================
For the prototype, implement a transparent baseline forecasting engine.
DO NOT pretend to have a production WRF-Chem model.
Use a modular architecture:
Input:
Historical pollution
Weather conditions
Trend
Dispersion indicators
Fire-event indicator
Output:
Predicted pollution
Risk category
Confidence
Keep the forecasting logic in a separate service/module so that a real ML model or WRF-Chem-derived forecast can replace it later.
Include model version:
“Prototype Baseline v0.1”
==================================================
21. EXPLAINABILITY
==================================================
Every forecast must answer:
“WHY?”
Example:
Predicted PM2.5 increase due to:
+ Low wind speed
+ Low atmospheric mixing
+ High existing PM2.5
+ No rainfall
+ Upwind fire activity
Create an “Explain Forecast” button.
Do NOT use generic AI text.
Generate explanations from actual input variables.
==================================================
22. REAL DATA INTEGRATION READY
==================================================
Do NOT integrate external APIs yet.
However, design the backend so these can be connected later:
CPCB / official Indian air quality sources
ERA5 / Copernicus weather data
NASA FIRMS fire data
Create service interfaces:
AirQualityProvider
WeatherProvider
FireDataProvider
ForecastProvider
Demo providers should work now.
Real providers can replace them later.
==================================================
23. OFFLINE / DATA FAILURE HANDLING
==================================================
If external data is unavailable:
DO NOT show a blank screen.
Show:
“Live data unavailable — displaying latest cached/demo data.”
Show:
Last successful update
Data freshness
Affected services
The dashboard should continue working.
==================================================
24. PERFORMANCE
==================================================
Optimize for laptop presentation.
Map and charts must load quickly.
Avoid unnecessary API requests.
Use reusable components.
Use loading skeletons.
Use graceful error states.
Do not allow a failed chart/map/API to crash the entire application.
==================================================
25. PRESENTATION / DEMO MODE
==================================================
Create a special “Hackathon Demo Mode”.
When enabled:
Use curated scenario data.
Provide demo scenarios:
SCENARIO 1:
Normal conditions
SCENARIO 2:
Pollution spike
SCENARIO 3:
Stagnant atmosphere
SCENARIO 4:
Upwind stubble-burning event
SCENARIO 5:
Rainfall reduces pollution
Each scenario should update:
- map
- weather
- pollution
- forecast
- risk
- explanation
- alerts
This allows a reliable 5-minute judge demonstration.
==================================================
26. MAIN JUDGE DEMO FLOW
==================================================
Make sure the entire system supports this flow:
STEP 1:
Open Command Center.
STEP 2:
Show current Delhi NCR pollution.
STEP 3:
Open Coupling Intelligence.
Show:
Low wind + low atmospheric mixing → accumulation risk.
STEP 4:
Open 72-Hour Forecast.
Show pollution increasing over the next 24–48 hours.
STEP 5:
Open Risk Map.
Show affected areas.
STEP 6:
Open Pollution Movement.
Show potential upwind fire influence.
STEP 7:
Open Explain Forecast.
Show exactly WHY the forecast worsens.
STEP 8:
Open Scenario Lab.
Increase wind speed / add rainfall.
Run scenario.
Show risk reduction.
STEP 9:
Generate early warning.
STEP 10:
Generate report.
The complete demo should take approximately 5 minutes.
==================================================
27. TECH STACK
==================================================
Use:
Frontend:
React + TypeScript
UI:
Tailwind CSS
shadcn/ui
Charts:
Recharts or equivalent
Maps:
Leaflet / MapLibre / another reliable map library
Backend:
Use Lovable's recommended backend architecture.
Database:
Supabase/PostgreSQL if available.
Architecture must be modular.
Do NOT introduce unnecessary technologies.
==================================================
28. CODE QUALITY
==================================================
Use:
- TypeScript
- reusable components
- clean folder structure
- typed data models
- service layer
- API abstraction
- centralized constants
- centralized demo data
- error handling
- loading states
- responsive design
Do not create one huge component.
Do not duplicate code.
Do not hardcode values throughout the UI.
==================================================
29. SCIENTIFIC HONESTY
==================================================
This is critical.
Do NOT claim:
- production-grade atmospheric prediction
- scientifically validated mortality prediction
- official government data if demo data is used
- actual WRF-Chem simulation unless integrated
- accurate source apportionment unless scientifically implemented
- guaranteed prediction accuracy
Clearly distinguish:
OBSERVED
FORECAST
DEMO
ESTIMATED
SIMULATED
Add a small footer:
“Prototype for SIH 2026. Forecast and attribution outputs shown in Demo Mode are illustrative and require validation against official datasets and scientific models before operational deployment.”
==================================================
30. FINAL UI REQUIREMENT
==================================================
The final product should feel like:
A professional atmospheric intelligence command center.
It should NOT feel like:
- a basic AQI app
- a weather website
- a generic admin dashboard
- a student CRUD project
The first screen should immediately communicate:
“THIS SYSTEM UNDERSTANDS THE RELATIONSHIP BETWEEN WEATHER AND AIR POLLUTION.”
Prioritize:
1. Coupling Intelligence
2. 72-hour Forecast
3. Risk Map
4. Explainability
5. Scenario Simulator
6. Early Warning
7. Data transparency
Build the complete application architecture and all major screens in one coherent implementation.
Do not ask me to repeatedly specify individual pages unless absolutely necessary.
Start by implementing the full application structure, navigation, responsive UI, demo data architecture, dashboards, charts, maps, forecast interface, coupling engine, risk engine, scenario simulator, alert system and database-ready services.
==================================================
31. CRITICAL REQUIREMENT — NOTHING STATIC
==================================================
THIS IS A FUNCTIONAL PROTOTYPE, NOT A STATIC UI MOCKUP.
Every button, tab, card, dropdown, filter, map interaction, chart interaction, toggle, slider, search field, navigation item and action must WORK.
DO NOT create decorative buttons that do nothing.
DO NOT create fake interactions where clicking something only changes a visual state without actually affecting the application.
Every interaction must have a meaningful result.
--------------------------------------------------
A. NAVIGATION
--------------------------------------------------
Every sidebar navigation item must open its corresponding functional page.
Overview
→ Command Center
Live Air Quality
→ Air-quality dashboard
Weather Conditions
→ Weather dashboard
Coupling Intelligence
→ Coupling analysis
72-Hour Forecast
→ Forecast dashboard
Pollution Movement
→ Interactive transport visualization
Risk Map
→ Interactive map
Source Attribution
→ Source analysis
What-If Simulator
→ Functional simulation
Alerts
→ Alert management
Historical Analytics
→ Interactive analytics
Model/Data Health
→ System status
Reports
→ Report generation
Settings
→ Functional settings
No navigation item should lead to an empty page.
--------------------------------------------------
B. LOCATION SELECTOR
--------------------------------------------------
The location selector must actually change the displayed data.
Example:
Select:
Delhi
→ update dashboard data
Select:
Noida
→ update:
AQI
PM2.5
PM10
weather
risk
forecast
map
alerts
Select:
Gurugram
→ display Gurugram-specific demo data.
Do NOT simply change the text label.
--------------------------------------------------
C. TIME RANGE FILTER
--------------------------------------------------
Provide:
Last 6 hours
Last 24 hours
Last 48 hours
Last 72 hours
Changing the time range must update charts and displayed observations.
--------------------------------------------------
D. POLLUTANT SELECTOR
--------------------------------------------------
When user selects:
PM2.5
show PM2.5 charts/data.
When selecting:
PM10
NO2
O3
SO2
CO
update the charts, values, trends and risk information accordingly.
--------------------------------------------------
E. INTERACTIVE MAP
--------------------------------------------------
The map must be functional.
User must be able to:
- zoom
- pan
- change layers
- click monitoring stations
- click risk zones
- view station details
- view current pollution
- view forecast pollution
- view weather conditions
Clicking a station must open a detail panel.
Example:
ANAND VIHAR
Current PM2.5
PM10
AQI
Temperature
Wind
Risk
72-hour forecast
Last updated
--------------------------------------------------
F. MAP LAYERS
--------------------------------------------------
Create functional layer toggles:
AQI
PM2.5
PM10
Weather
Wind
Risk
Fire Hotspots
72-hour Forecast
Turning a layer ON/OFF must actually change what is displayed.
--------------------------------------------------
G. COUPLING INTELLIGENCE
--------------------------------------------------
The coupling page must be interactive.
Allow users to select weather variables:
Wind Speed
Humidity
Temperature
Rainfall
PBL Height
and pollutants:
PM2.5
PM10
NO2
O3
When selections change, recalculate/display:
Dispersion Potential
Accumulation Potential
Pollution Risk
Use the demo dataset and transparent calculation logic.
--------------------------------------------------
H. "WHY IS POLLUTION RISING?"
--------------------------------------------------
This button MUST work.
When clicked:
Analyze the current selected location.
Display the top contributing factors.
Example:
WHY POLLUTION IS RISING
1. Low wind speed
2. Low atmospheric mixing
3. High existing PM2.5
4. No rainfall
5. Upwind fire activity
Each factor should show its actual input value.
--------------------------------------------------
I. 72-HOUR FORECAST
--------------------------------------------------
Forecast page must be interactive.
Allow:
Location selection
Pollutant selection
Forecast horizon selection
12 hours
24 hours
48 hours
72 hours
Changing these must update:
Forecast chart
Predicted values
Risk
Confidence
Contributing factors
--------------------------------------------------
J. FORECAST POINT INTERACTION
--------------------------------------------------
Clicking any forecast point must open details.
Example:
+24 HOURS
Predicted PM2.5:
245 µg/m³
Risk:
VERY HIGH
Main factors:
Low wind
High humidity
Low mixing
Confidence:
78%
--------------------------------------------------
K. WHAT-IF SIMULATOR
--------------------------------------------------
THIS MUST BE FULLY FUNCTIONAL.
Create sliders/input controls for:
Temperature
Humidity
Wind speed
Rainfall
PBL height
Fire activity
Example:
Wind speed:
3 km/h → 8 km/h
User clicks:
RUN SCENARIO
The application must actually recalculate the scenario.
Display:
BASELINE
PM2.5 risk
Dispersion
Accumulation
VS
SCENARIO
PM2.5 risk
Dispersion
Accumulation
Show the difference.
Example:
Baseline:
PM2.5 = 280
Risk = Severe
Scenario:
PM2.5 = 220
Risk = Very High
Then explain:
"Increased wind improves dispersion potential and reduces estimated pollutant accumulation."
DO NOT fake this with a pre-written response.
Use the entered values in the calculation.
--------------------------------------------------
L. SCENARIO PRESETS
--------------------------------------------------
Presets must work.
Preset:
Calm Winter Morning
→ automatically populate scenario variables.
Strong Wind
→ update variables.
Heavy Rainfall
→ update variables.
Severe Stagnation
→ update variables.
High Fire Activity
→ update variables.
User must be able to modify the preset before running it.
--------------------------------------------------
M. ALERTS
--------------------------------------------------
Alerts must be functional.
Click an alert:
→ open alert details.
Details should include:
Location
Time
Pollutant
Current value
Predicted value
Risk
Reason
Forecast period
Allow:
Acknowledge
Dismiss
Mark as reviewed
The alert status must actually update.
--------------------------------------------------
N. ALERT FILTERS
--------------------------------------------------
Allow filtering by:
All
Info
Watch
Warning
Severe
Filtering must change the displayed alerts.
--------------------------------------------------
O. HISTORICAL ANALYTICS
--------------------------------------------------
Charts must be interactive.
Allow selecting:
Pollutant
Weather variable
Location
Date range
Update charts dynamically.
Clicking chart points should show:
timestamp
pollutant value
weather value
risk
--------------------------------------------------
P. CORRELATION EXPLORER
--------------------------------------------------
Create a functional correlation explorer.
User selects:
PM2.5 vs Wind Speed
PM2.5 vs Humidity
PM2.5 vs Rainfall
PM2.5 vs Temperature
PM10 vs Wind
The visualization must update based on the selection.
Show a correlation indicator.
IMPORTANT:
Call it correlation, not causation.
--------------------------------------------------
Q. SOURCE ATTRIBUTION
--------------------------------------------------
Source categories:
Traffic
Industry
Dust
Construction
Crop Burning
Fire Hotspots
Meteorological Stagnation
Clicking each category must display:
estimated/demo contribution
trend
affected locations
explanation
Clearly label values as prototype estimates.
--------------------------------------------------
R. POLLUTION MOVEMENT
--------------------------------------------------
The pollution movement page must respond to:
Selected location
Wind speed
Wind direction
Fire hotspot selection
Time
Changing wind direction must change the displayed transport direction.
Changing wind speed must change the visual transport speed/intensity.
This can be a simplified prototype visualization, but it must be driven by actual input values.
--------------------------------------------------
S. FIRE HOTSPOT INTERACTION
--------------------------------------------------
Clicking a fire hotspot must display:
Location
Time
Intensity
Distance from NCR
Wind direction
Potential transport direction
Provide:
"Analyze Potential Influence"
This must calculate/display whether the hotspot is upwind or downwind relative to the selected NCR region using the demo coordinates and wind direction.
--------------------------------------------------
T. REPORT GENERATION
--------------------------------------------------
"Generate Report" must actually generate a report from the CURRENT selected data.
The report must contain:
Selected location
Current AQI
Pollutants
Weather
Coupling status
72-hour forecast
Risk
Alerts
Scenario results if applicable
Do not generate a generic fixed report.
--------------------------------------------------
U. DOWNLOAD / EXPORT
--------------------------------------------------
Provide functional:
Download CSV
Export Forecast
Print Report
The downloaded data must correspond to the currently selected location/filter.
--------------------------------------------------
V. SEARCH
--------------------------------------------------
Global search must work.
Allow searching:
Station
Location
Alert ID
Pollutant
Results should be clickable and navigate to the corresponding details.
--------------------------------------------------
W. DEMO MODE
--------------------------------------------------
Demo Mode must be functional.
Create scenarios:
NORMAL
STAGNATION
POLLUTION SPIKE
HIGH FIRE ACTIVITY
RAINFALL
When a scenario is selected, update the ENTIRE APPLICATION consistently:
Dashboard
Map
Weather
Pollution
Forecast
Risk
Alerts
Coupling explanation
Do not update only one page.
--------------------------------------------------
X. DATA REFRESH
--------------------------------------------------
Create a "Refresh Data" button.
When clicked:
- refresh demo data state
- update last updated timestamp
- recalculate dependent metrics
- update charts
- update dashboard
Show loading state while refreshing.
--------------------------------------------------
Y. LOADING / ERROR STATES
--------------------------------------------------
Every data-dependent operation must have:
Loading state
Success state
Empty state
Error state
If a data source fails:
DO NOT crash the application.
Show:
"Data temporarily unavailable — displaying latest available data."
--------------------------------------------------
Z. NO DEAD UI
--------------------------------------------------
Before considering the prototype complete, audit the entire application.
Find every:
button
link
tab
dropdown
slider
toggle
filter
card
chart
map control
search field
navigation item
and ensure it performs a meaningful action.
There must be ZERO dead buttons.
There must be ZERO placeholder "Coming Soon" functionality in the core prototype.
There must be ZERO pages that exist only visually.
Every interaction must update application state, data, navigation, calculations, charts, map, alerts or reports.
==================================================
31A. FINAL FUNCTIONALITY TEST
==================================================
Before finalizing:
1. Click every sidebar item.
2. Change every location.
3. Change every pollutant.
4. Change every time range.
5. Click every map station.
6. Toggle every map layer.
7. Run every What-If scenario.
8. Modify every scenario variable.
9. Trigger forecast updates.
10. Open and acknowledge alerts.
11. Filter alerts.
12. Change analytics variables.
13. Test search.
14. Generate a report.
15. Export data.
16. Refresh data.
17. Test Demo Mode.
18. Test error states.
19. Test mobile responsiveness.
20. Ensure no console errors.
Do not consider the application finished until all core interactions work.
The goal is:
NOT A MOCKUP.
NOT A STATIC DESIGN.
NOT A COLLECTION OF SCREENS.
It must be a FUNCTIONAL, INTERACTIVE, END-TO-END SOFTWARE PROTOTYPE using realistic demo data and modular architecture ready for real data integration later.

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/ca5adb03-2a36-49cc-87f2-2d6d2aa4de80).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
