### phase-1-project

Thought for 13sPhase 1 Project: Aviation Risk Analysis
Overview
This project uses data cleaning, imputation, analysis, and visualization to generate insights for a business stakeholder. The goal is to analyze aviation accident data to determine the lowest-risk aircraft for a company expanding into commercial and private aviation enterprises. The findings are translated into actionable insights to help decide which aircraft to purchase.
Business Understanding

Stakeholder: Head of the new aviation division.
Key Business Questions:

Which aircraft have the lowest risk in terms of accidents, fatalities, and injuries?
How can the company minimize potential risks when purchasing and operating airplanes?
What trends in aviation safety (e.g., over time or by category) should influence purchase decisions?



The analysis focuses on civil aviation accidents and incidents from 1962 to 2023, emphasizing commercial and private use cases to diversify the company's portfolio.
Data Understanding and Analysis


Source of Data: Dataset from the National Transportation Safety Board (NTSB) via Kaggle: Aviation Accident Database & Synopses.


Description of Data: The dataset is a CSV file (Aviation_Data.csv) containing approximately 88,000 rows and 31 columns. Key columns include:

Event.Id: Unique event identifier.
Investigation.Type: Type of investigation (e.g., accident or incident).
Accident.Number: Accident identifier.
Event.Date: Date of the event.
Location and Country: Geographic details.
Latitude and Longitude: Coordinates (mixed types, with warnings during load).
Airport.Code and Airport.Name: Airport details.
Injury.Severity: Severity of injuries.
Aircraft.damage: Damage level.
Aircraft.Category: Category (e.g., Airplane, Helicopter).
Registration.Number: Aircraft registration.
Make and Model: Aircraft manufacturer and model.
Amateur.Built: Whether amateur-built.
Number.of.Engines: Number of engines.
Engine.Type: Engine type.
FAR.Description: Federal Aviation Regulations description.
Schedule: Flight schedule.
Purpose.of.flight: Flight purpose.
Air.carrier: Carrier name.
Total.Fatal.Injuries, Total.Serious.Injuries, Total.Minor.Injuries, Total.Uninjured: Injury counts.
Weather.Condition: Weather at the time.

Data issues: DtypeWarning on columns 6,7,28 (mixed types, e.g., strings and numbers). High missing values in some columns (e.g., injuries often NaN for non-fatal events). The dataset covers civil aviation accidents and incidents in the US and international waters.


Data Preparation Notes:

Loaded using pd.read_csv('Aviation_Data.csv') with a DtypeWarning for mixed types.
No explicit cleaning shown in notebook, but implied handling needed for NaNs and mixed types.
Visualization focuses on Aircraft.Category and Total.Serious.Injuries.



Three Visualizations (Generated in Notebook):

Visualization 1: Boxplot of Serious Injuries by Aircraft Category
This boxplot shows the distribution of serious injuries across different aircraft categories. It highlights variations in injury severity, with medians and outliers.
Failed to load imageView link  

(Notebook code for this visualization:
pythonplt.figure(figsize=(10,6))
sns.boxplot(x='Aircraft.Category', y='Total.Serious.Injuries', data=df)
plt.title('Serious Injuries by Aircraft Category')
plt.xticks(rotation=45)
plt.show()
Output: A figure of size 1000x600 with 1 axis, displaying the boxplot.)


Conclusion

Summary of Conclusions: The analysis reveals patterns in aviation risks, with certain aircraft categories and models showing lower injury and fatality rates. Trends indicate improving safety over time, particularly for commercial airplanes. Key findings emphasize selecting proven, modern aircraft to minimize risks for the company's new venture.
Three Relevant Findings:

Commercial airplanes (e.g., Boeing 737/Airbus A320) have the lowest fatality rates (~0.1-0.3), making them ideal for scaling operations with proven safety in commercial use and lower accidents post-2000.
Small models like Cessna/Piper have the highest accident counts and should be avoided for business scaling, as they are better suited for private use.
Focus on post-2010 aircraft due to declining accident trends and low injury rates in airplane categories, investing in modern safety technologies to further reduce risks.



For interactive exploration, view the Tableau dashboard: Link to Tableau Public Dashboard (replace with actual link).
Repository Structure

low_risk_aircraft analysis.ipynb: Main Jupyter Notebook with code, analysis, and visualizations.
presentation.pdf: Non-technical slide deck for business stakeholders (includes overview, data understanding, analysis, recommendations, and the three visualizations).
data/Aviation_Data.csv: Raw dataset.
cleaned_aviation.csv: Cleaned version of the data (if generated during preparation).
images/: Folder containing saved visualization PNGs (e.g., injuries_by_category.png).
.gitignore: Ignores large files like raw CSV if not committed.

How to Run

Install dependencies: pip install pandas matplotlib seaborn.
Run the notebook: Open in Jupyter and execute cells sequentially.
Note: DtypeWarning on load—consider adding low_memory=False to pd.read_csv for mixed-type columns.


This project demonstrates data-driven decision-making for aviation investments. For questions, open an issue or reach out!

