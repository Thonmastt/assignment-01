# Assignment 01 — Data Analysis and Model Evaluation

**Ran Fanshuo · CISC7204 · Selected individual coursework**

## Research question
How do data cleaning and model complexity affect laptop-price analysis and validation performance?

## Source, permission and contribution
These are code excerpts from the owner's actual Assignment 01 notebooks, based on IBM Skills Network labs. They are not wholly original lab designs. The code and saved result excerpts retain coursework provenance; exercise statements and raw datasets are excluded from the upload pack. See [data access and usage conditions](DATA_ACCESS.md). No unrestricted redistribution license for the source course datasets was established, and no blanket license is asserted for the lab scaffold. The public derivative removes the original exercise text and identifying file paths; source originals remain untouched locally.

## Methods and tools
The actual submitted exercises cover importing, cleaning, exploratory analysis, regression and validation. The featured Module 05 Lab02 compares CPU-frequency regression, polynomial degrees, ridge regularization and grid search.

## Findings
Saved Module 05 laptop outputs report training R² 0.148 and test R² −0.066 for a CPU-frequency-only linear model. On the 50% validation split, degree 1 gives validation R² 0.053, while degree 5 falls to −1.376. Greater polynomial complexity did not improve this split. These saved values must be interpreted as validation results, not independent final-test performance.

![First chart extracted from the owner's actual saved notebook](images/chart_1.png)
![Second chart extracted from the owner's actual saved notebook](images/chart_2.png)

## Limitations
The sample has 238 rows. Reusing a validation split for degree and alpha selection makes its performance optimistic. Imputation and other upstream processing occurred in the course-prepared file. No claim of an untouched external test set is made.

## Reproduce
Use Python 3.12. Install `requirements.txt`, then run `python fetch_data.py`. See [running instructions](RUNNING.md).

## Status
Selected coursework excerpt package prepared; this is a showcase rather than a claim that every submitted screenshot or lab has been republished. The Module 05 Lab02 laptop notebook was re-executed successfully in an existing Python 3.12 environment during preparation. Other module excerpts were not all re-executed. Manual publication, public URL tests and classmate feedback remain pending.
