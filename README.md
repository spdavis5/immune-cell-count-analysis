# Immune Cell Count Analysis

Analysis of immune cell counts from a clinical trial dataset: a normalized
SQLite database, statistical testing across cell populations, and a
Streamlit dashboard for exploring the results.

**Live dashboard:** https://teikotechnical-spencerdavis.streamlit.app/

## Key finding

Of the five immune cell populations tested, only CD4 T cells differed
significantly between responders and non-responders after Bonferroni
correction for multiple comparisons (adjusted p = 0.025), and the effect
is small: 30.5% vs 29.9% average share. A caveat worth stating plainly:
each patient contributes up to 3 samples, so samples are not fully
independent observations.

## Approach

The source CSV repeats patient details on every row. I normalized it into
three tables so patient attributes live in one place and each cell count
is one row per population, which keeps the percentage calculations simple
and correct:

```
subjects ---< samples ---< cell_counts
```

- `subjects`: subject_id, project, condition, age, sex, treatment, response
- `samples`: sample_id, subject_id, sample_type, time_from_treatment_start
- `cell_counts`: sample_id, population, count

For each population, I compared responders against non-responders with a
t-test and multiplied the p-values by 5 to correct for running five tests.

## Subset summary

For melanoma PBMC samples at time 0 in the treatment arm:

- Samples per project: prj1 = 384, prj3 = 272
- Subjects by response: yes = 331, no = 325
- Subjects by sex: M = 344, F = 312
- Average B cells, melanoma male responders at time 0: **10206.15**

## Run it

```
make setup
make pipeline
make dashboard
```

`make pipeline` builds `cell_counts.db` and saves results to `outputs/`.
The dashboard opens at http://localhost:8501.

## Files

- `load_data.py`: creates the database and loads the CSV
- `analysis.py`: queries and statistics
- `pipeline.py`: runs the analysis and saves the results
- `dashboard.py`: the Streamlit dashboard
