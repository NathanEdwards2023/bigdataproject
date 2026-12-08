# Vibe Coding for Business Analytics: From Question to Verified Results in Databricks

**How is a movie’s production budget associated with its box office revenue?** Among 18,780 movies with positive reported figures for both, a movie with a $1 million higher budget had about $2.50 million higher box office revenue on the fitted line. Movies with similar budgets still earned very different amounts.

I used this question to explore where AI-assisted coding helps a business analyst and where the analyst’s judgment matters. I gave Genie plain-English prompts, reviewed the PySpark code it drafted, and used Spark in Databricks to run the analysis. The four prompts are included alongside the code so readers can follow how each decision shaped the next step.

## From 1.54 million records to one row per movie

| Stage | Result from the project run | Decision |
| --- | ---: | --- |
| Inspect the TMDB CSV | 1,538,765 rows | Count missing, malformed, and zero financial values before choosing a filter. |
| Require positive budget and revenue | 18,793 rows (about 1.2%) | Use movies with usable figures for both sides of the comparison. |
| Check repeated movie IDs | 13 repeated IDs | Compare every repeated ID’s numeric budgets and revenues. All 13 agreed on both values. |
| Keep one record per movie | 18,780 rows and 18,780 distinct IDs | Give each movie equal weight in the regression. |

The first quality check hit a poster filename in the budget column. After I traced the error, I used Genie’s fix to change the numeric conversion to `try_cast`, which returns a null for malformed text. A much larger issue was the number of zeros. About 94% of rows had zero budget and 98% had zero revenue. The findings therefore describe the small subset with positive reported figures for both.

## What the regression showed

I used Spark ML’s `VectorAssembler` to put production budget into a single-feature vector, then fitted a simple linear regression with box office revenue as the outcome. The model used all 18,780 movies. Its **in-sample R² was 0.3164**, so budget explained about 32% of the variation in revenue within this group.

In the scatterplot, each dot represents a movie and both axes are in millions of dollars. The red line slopes upward, but the wide spread of dots at similar budgets shows why budget alone gives limited guidance about an individual film. The slope describes an association. It cannot tell a studio how much additional revenue it would earn by spending another $1 million.

## How I checked the result

The notebook checks financial values before removing duplicate records and prints the final row count alongside the distinct ID count. During the original project, I also checked the fitted line with a separate calculation. Genie’s first attempt tried to sum the feature vector. Using the numeric budget and revenue columns instead reproduced Spark ML’s slope, intercept, and R². That second calculation is documented in the project notes and is absent from this notebook export.

## Run the notebook in Databricks

1. Import the final project notebook (`.ipynb`) into Databricks and attach Python compute with PySpark, Spark ML, pandas, and Matplotlib. The saved cells contain the analysis code, so you can run them without entering the Genie prompts again.
2. Upload the TMDB movie dataset file `TMDB_movie_dataset_v11.csv` to a volume your compute can read. The first cell uses `/Volumes/workspace/default/742/TMDB_movie_dataset_v11.csv`. If you store the file elsewhere, update that path in `spark.read.csv`.
3. Run the cells from top to bottom. With the original data snapshot, the duplicate check should print `Every ID unique: True` for 18,780 rows. If it displays conflicting financial values, review those records before running the model cell.
4. Read the final cell’s printed slope, intercept, and in-sample R², then inspect the scatterplot. Use the printed slope for the dollar interpretation. The plot legend appends an extra “M” to the dollar-scaled slope, although the line itself uses the correct scaling.
