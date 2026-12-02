# Ford Safety Incident Explorer: 139K NHTSA Records in Power BI

An interactive Power BI report built on **NHTSA** data covering **139,120 incident records** for Ford vehicles, combined with NHTSA vehicle-specification data (body style, vehicle type, safety equipment) through a composite model-year + model key.

![Power BI dashboard](ford_incident_dashboard.png)

**What the report includes:**
- **Incident statistics by model and year** (a table that excludes records with a missing vehicle type) plus a ranked bar chart. The 2010 Fusion leads with about 7,000 incidents, followed by the 2000 and 2012 Focus.
- **Incidents by vehicle type:** multipurpose vehicles (MPVs) 41.4%, passenger cars 32.4%, trucks 25.8%, buses and vans under 0.1%.
- **Slicers** for vehicle type and model year, so any view can be filtered interactively.

**Skills:** data modeling across two NHTSA sources, a composite `YEAR_MODEL_ID` key for the join, cleaning records with missing types, and Power BI visual design.

<sub>The `.pbix` file (84 MB) is kept out of the repository; this page shows the finished report. Built for Data Management at Scale (DX604), M.S. in Data Science and Artificial Intelligence, Boston University, Spring 2026.</sub>
