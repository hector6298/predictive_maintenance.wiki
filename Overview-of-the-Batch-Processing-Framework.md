
# Batch Processing

This solution is heavily emphasized on scalability using modern cloud architectures. There are three phases to launch this system:

- Data acquisition
- Modeling
- Productionalization

These are the same three phases as the Stream processing pipeline. However, the processing will not be performed in real time, rather there will be periodic executions, according to the client's needs. Each phase of the framework will be explained in detail in the following sections.


## Data Acquisition

Regardless of the processing flavor, enough data must be collected to build the models. In this case, we get batches of data from sensors periodically. How frequent these batches of data must be generated is up to the client's needs.

![batch data acquisition](https://github.com/ACM-PdM/predictive_maintenance/blob/main/assets/Batch%20Data%20Acquisition.png)


1. A scheduled job is created to send the file containing the data to the staging area in the Databricks environment for further processing.
2. Inside Databricks, data is cleaned and features are extracted from raw data using Spark.
3. After the data is processed, then it is appended to the corresponding Delta table on the warehouse.
4. This workflow will be triggered regularly using a scheduled job on Databricks.
5. Whenever needed, sensor data can be joined with maintenance logs to form a training dataset for modeling.
