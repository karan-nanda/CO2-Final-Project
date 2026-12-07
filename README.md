# CO₂ Emissions Dashboard

An interactive Altair dashboard on Our World in Data's CO₂ emissions data. It compares countries' total, per-person and historical emissions across four linked charts, and was tested with four people.

**▶ [Open the live dashboard](https://karan-nanda.github.io/CO2-Final-Project/co2_dashboard.html)** · **[Read the write-up (PDF)](final_post.pdf)**

## Why it matters

"Who emits the most CO₂?" has three different answers, depending on what you measure:

| 2022 | Leader |
|---|---|
| Total emissions | China (11.7 billion tonnes) |
| Per person | Qatar (35.8 t); the US is far above China (14.8 t vs. 8.2 t) |
| Cumulative since 1750 | United States (424 billion tonnes) |

The dashboard makes the measure an explicit choice, and every chart updates when it changes.

## Screenshots

### Total emissions: China leads
![Total CO₂ emissions](screenshots/1_total.png)

### Per person: the ranking changes completely
![CO₂ per person](screenshots/2_per_person.png)

### Cumulative since 1750: the United States leads
![Cumulative CO₂ since 1750](screenshots/3_cumulative.png)

<!--
To add another screenshot:
  1. Upload the image into the screenshots/ folder.
  2. Copy the two lines below, remove the "<!" and "--" marks around them, and change the file name and title.

### Your title here
![Short description](screenshots/your_image.png)
-->

## The four views

| View | Question it answers |
|---|---|
| **Top-15 ranking** (bar chart) | Who leads on the chosen measure in a given year? |
| **Wealth vs. emissions** (scatter, log scales) | Do richer countries emit more per person? |
| **Trends 1950–2025** (line chart) | Who is rising, and who has peaked? |
| **Emissions by source** (100% stacked bars) | How much comes from coal, oil, gas and cement? |

**Controls:** use the *Measure* dropdown, the *Year* slider and the *Find a country* search below the charts. Click a bar or dot to select a country, shift-click to add more, and hover for exact values.

## Files

| File | What it is |
|---|---|
| [`final_post.pdf`](final_post.pdf) | Full write-up: goals, design decisions, evaluation and findings |
| [`co2_dashboard.html`](co2_dashboard.html) | The interactive dashboard (use the live link above to view it) |
| [`co2_explorer.ipynb`](co2_explorer.ipynb) | Python/Altair notebook that builds the dashboard |
| [`data/owid-co2-data.csv`](data/owid-co2-data.csv) | Dataset from [Our World in Data](https://github.com/owid/co2-data) |
| [`screenshots/`](screenshots/) | The dashboard under each measure |

## Run it yourself

```bash
pip install altair pandas vl-convert-python notebook
jupyter notebook co2_explorer.ipynb
```

Run all cells from the repo folder. The last cell re-exports `co2_dashboard.html`.

## Evaluation summary

Four participants did four tasks each while thinking aloud:

| Result | Target | Met? |
|---|---|---|
| **81%** of answers correct (13 of 16) | ≥ 80% | Partly: one person missed the per-person task |
| Median time **44 s** per task | < 90 s | Yes |
| **1 of 4** changed their view of who is most responsible | ≥ 2/3 | No |
| Average ease rating **4.25 / 5** | ≥ 4 | Yes |

The dashboard made it easy to find information. Its weak point was the main idea itself: the difference between total and per-person emissions needs to be more obvious. See the PDF for details.

---
*Data: Our World in Data, CO₂ and Greenhouse Gas Emissions (CC BY 4.0).*
