# CO2-Final-Project
An interactive Altair dashboard on Our World in Data's CO₂ emissions data. It compares countries' total, per-person and historical emissions across four linked charts.


CO2 Emissions Dashboard - Final Project
=======================================

An interactive Altair dashboard on Our World in Data's CO2 emissions data.
It compares countries' total, per-person and historical emissions across
four linked charts, and was tested with four people.

Start here: open final_post.pdf (the full write-up), then open
co2_dashboard.html in a web browser to try the dashboard.


FILES
-----
final_post.pdf
    The final project write-up: data, goals and tasks; screenshots; design
    decisions and their justification; the evaluation (procedure,
    participants, results); and the synthesis of findings.

co2_dashboard.html
    The interactive dashboard. Double-click to open it in any web browser;
    no installation needed (an internet connection is needed to load the
    charting library).

co2_explorer.ipynb
    The Jupyter notebook that builds the dashboard with Python and Altair.
    It loads and cleans the data, defines the four linked charts with notes
    on each design decision, and exports co2_dashboard.html.

data/owid-co2-data.csv
    The dataset: Our World in Data, "CO2 and Greenhouse Gas Emissions"
    (https://github.com/owid/co2-data). One row per country per year.

screenshots/1_total.png
screenshots/2_per_person.png
screenshots/3_cumulative.png
    The dashboard under each of the three measures (total, per person,
    cumulative since 1750), showing how the rankings change.


USING THE DASHBOARD
-------------------
The controls are below the charts:
  - Measure:         switch between total, per-person and cumulative CO2.
                     Every chart updates.
  - Year:            choose the year shown in the ranking, the scatter plot
                     and the source breakdown.
  - Find a country:  highlight any country in all four charts.

Click a bar or dot to select a country, shift-click to add more, and
double-click empty space to clear. Hover over any mark for exact values.


RUNNING THE NOTEBOOK
--------------------
  pip install altair pandas vl-convert-python notebook
  jupyter notebook co2_explorer.ipynb

Run all cells from this folder (the notebook reads data/owid-co2-data.csv).
The last cell re-exports co2_dashboard.html.
