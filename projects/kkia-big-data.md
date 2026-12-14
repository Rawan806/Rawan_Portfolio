# RUH Flights Big Data Analytics — Apache Spark / Scala

[← Back to my portfolio](../README.md) · [Team repository](https://github.com/Rawan806/KKIA_BigData-Group4)

## The project

We used **Apache Spark and Scala** to process and analyze **153,308 flight records** associated with Riyadh air traffic. Our team explored flight patterns and built a distributed data pipeline, from preprocessing and Spark SQL to machine-learning experiments.

## My contribution

I **independently implemented the Spark ML phase**. I prepared the model features, constructed the ML pipeline, trained a **Random Forest classifier**, compared it with a baseline, and evaluated and interpreted the results.

I also contributed to data cleaning, outlier handling, and adjustments to earlier preprocessing stages so the ML phase worked with the project's data.

## Working with Spark

The larger team project involved:

- **RDDs and DataFrames** for distributed transformations.
- **Spark SQL and window functions** for grouped and time-based analysis.
- Exploration of flight volumes, peak periods, and airline/route patterns.
- Cleaning and feature preparation for downstream ML.

For my ML implementation, I focused on making the feature-processing and evaluation steps reproducible within Spark rather than exporting the data into a separate notebook-based workflow.

## Model results

| Metric | Result |
| --- | ---: |
| Flight records | **153,308** |
| Random Forest F1-score | **0.9241** |
| ROC-AUC | **0.9578** |

The most useful part of this project for me was connecting the **distributed data engineering work** to a complete **Spark ML classification pipeline**.

## Tools

Apache Spark · Scala · Spark SQL · Spark ML · RDDs · DataFrames · Random Forest

[View the team repository](https://github.com/Rawan806/KKIA_BigData-Group4)

[← Back to more projects](../README.md#more-projects)
