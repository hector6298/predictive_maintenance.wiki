# Stream Processing

This solution is heavily emphasized on scalability using modern cloud architectures. There are three phases to launch this system:

- Data acquisition
- Modeling
- Productionalization

Each phase will be explained in detail in the following sections. 

## Data Acquisition

Prior to modeling we need to gather enough data to build such models. This can be done by ingestion of IoT telemetry and maintenance logs.

![Data acquisition](https://github.com/ACM-PdM/predictive_maintenance/blob/main/assets/Data%20Acquisition.png)

1. The PLC (Programmable Logic Controller) is attached to a RPi (Raspberry Pi). Raspberry Pi will use Azure IoT Edge to be able to send telemetry data to the IoT hub.

2. The IoT hub will send data in real time using Apache Avro files.

3. Apache Structures Streaming will be used to extract features in real-time as data comes, and will append the data to a Databricks Delta Table.

4. For the modeling phase, the telemetry table and other maintenance logs and static data are consolidated to create a single dataset.


## Modeling

With the data acquisition process, we gather data to train statistical or machine learning models. There are mainly two types of models that will be covered here:

- Anomaly detection
- Estimation of time-until-service

You can see the technologies that are going to be used for this purpose in the diagram below.

![Modeling](https://github.com/ACM-PdM/predictive_maintenance/blob/main/assets/Modeling.png)


1. The input dataset will be generated after extraction and aggregation of both telemetry and maintenance logs data, stored on the delta warehouse. This will be converted into a spark dataframe for scalable feature extraction.

2. Spark SQL will be used to extract features from the Dataframe on a scalable fashion. As the telemetry data is numeric then the features involved will be:

- Rolling average
- Tumbling average
- Rolling median
- Standard deviation
- Min
- Max
- Sum

In addition, static data and maintenance logs will be used under the hypothesis that over time service required for equipment repairs will be more frequent. The resulting feature dataset will be stored on another table on the warehouse for future access and will be used for the modeling process.

3. Tensorflow will be used when there is sufficient data to generate a time-series neural network model to estimate time-until-failure of equipment. Scikit-learn will be used to generate a model capable of anomaly detection. This kind of models do not need as much data as a neural network and can be put to production earlier.

4. MlFlow will be used to track performance and register models. When the models are set to Production stage, then MLflow will allow us to serve the model both on batch mode or real-time mode.

## Scoring and Dashboard

New feature data, stored in a Databricks Delta table by the featurization job, is passed to the model to generate predictions. This process is orchestrated by a Web Job, which runs using MLflow model serving in real-time mode. Then, the predictions are written to another Delta table. Finally, this information is presented in the Dashboard, which can access and render both the predictions and real-time aggregates. The diagram for this phase is described as follows:

![dashboard](https://github.com/ACM-PdM/predictive_maintenance/blob/main/assets/dashboard.png)