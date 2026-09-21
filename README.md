# DATS-4001 Capstone — Dhruv Prakash

Exploring social-media use and substance-use patterns in Monitoring the Future (MTF) survey data, with future work on behavioral clustering.

## Files

| Group | Dataset | EDA notebook |
|---|---|---|
| Grade 12, Form 3 | [CSV](work/mtf_form3_2018_2024.csv) | [Grade 12 EDA](notebooks/01_simple_eda.ipynb) |
| Grades 8 and 10, all forms | [CSV](work/mtf_grades8_10_2018_2024.csv) | [Grade 8/10 EDA](notebooks/02_lower_eda.ipynb) |

Both datasets cover 2018–2024. Grade 12 contains 10,814 responses; grades 8/10 contain 144,011. Each year samples different students.

## Run the notebooks

Use Jupyter with `pandas`, `numpy`, and `matplotlib` installed. Open a notebook in `notebooks/` and run its cells from top to bottom, with that folder as the working directory. CSV paths point to `../work/`. Saved tables and charts are included.

The notebooks contain basic checks, missingness, demographics, digital-media use, yearly patterns, correlation heatmaps, and brief findings for clustering. Percentages are unweighted and exclude missing responses for each measure. The other-drug composite needs extra care because questionnaire coverage and missingness affect which students are included; see the findings at the bottom of each notebook.

## Sources

Data are derived from the [Monitoring the Future public-use studies at ICPSR](https://www.icpsr.umich.edu/sites/nahdap/view/collections/35). Younger-grade studies: [2018](https://www.icpsr.umich.edu/web/NAHDAP/studies/37415), [2019](https://www.icpsr.umich.edu/web/NAHDAP/studies/37842), [2020](https://www.icpsr.umich.edu/web/NAHDAP/studies/38189), [2021](https://www.icpsr.umich.edu/web/NAHDAP/studies/38502), [2022](https://www.icpsr.umich.edu/web/NAHDAP/studies/38883), [2023](https://www.icpsr.umich.edu/web/NAHDAP/studies/39171), [2024](https://www.icpsr.umich.edu/web/NAHDAP/studies/39445).

Raw downloads, preparation scripts, detailed coding guides, environments, and scratch files are retained locally and excluded by `.gitignore`. This repository contains the prepared datasets and EDA, not the complete raw-data build pipeline.
