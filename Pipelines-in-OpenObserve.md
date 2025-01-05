This page provides an overview of pipelines, their types, and how they work.

## Table of Contents
1. [Overview of Pipelines](#overview-of-pipelines)
2. [Types of Pipelines](#types-of-pipelines)
3. [Real-Time Pipelines](#real-time-pipelines)
4. [Scheduled Pipelines](#scheduled-pipelines)
5. [Next Steps](#next-steps)

---

## Overview of Pipelines

Pipelines in OpenObserve enable seamless data ingestion, transformation, and output using an intuitive drag-and-drop interface.

![Pipelines in OpenObserve](https://github.com/debashisborgohain/Project2025/blob/main/images/Pipelines%20in%20O2.png)
**Screen Path**: To add a pipeline, navigate to `Pipelines > Pipelines > Add Pipeline`.

---

## Types of Pipelines

OpenObserve supports two types of pipelines to cater to different data processing needs:
- **Real-time pipelines**
- **Scheduled pipelines**

---

### Real-Time Pipelines

#### What they do 
Real-time pipelines process data instantly as it is ingested into a stream, called the source stream. They apply transformation functions or filtering conditions to refine the data before sending it to another stream, called the destination stream.
#### When to use
Use real-time pipelines when you need immediate processing, such as monitoring live data, cleaning logs, or applying transformations on the fly.

#### How they work
1. **Source stream**: Data enters the pipeline through the source stream.
2. **Transformation**: The pipeline applies conditions or functions to filter and transform the data.
3. **Destination stream**: The transformed data is sent to the destination stream for further use or storage.

---

### Scheduled Pipelines

#### What they do
Scheduled pipelines operate periodically. They fetch data at user-defined time intervals, apply transformations, and send the processed data to the destination stream.
#### When to use
Use scheduled pipelines for tasks that do not require immediate processing, such as generating periodic reports or processing historical data in batches.

#### How they work
1. **Source query**: Data gets ingested into a stream periodically. Using an SQL query, the pipeline fetches all data ingested within a specific period. The query runs automatically at the defined interval.
2. **Set the schedule**: Users define how frequently the query runs and fetches data using the following options:

| Parameter          | Description                                                                                             | Example                                                                                              |
|--------------------|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| Frequency          | Defines how often the query should be executed.                                                        | **Frequency**: 2 minutes<br>It ensures the query runs every 2 minutes.                              |
| Period             | Defines the period for which the query fetches the data.<br>**Note**: The period should be the same as frequency. | **Period**: 2 minutes<br>It ensures the query fetches the data that was ingested in the last 2 minutes. |
| Frequency with Cron| Cron allows you to define custom execution schedules based on specific expressions and timezones. It is ideal for scenarios requiring tasks to run at predefined times. | **Cron Expression**: `0 0 1 * *`<br>**Timezone**: Asia/Kolkata<br>It ensures the query runs at 12:00 AM IST (00:00 in 24-hour format) on the first day of the month. |

3. **Transformation**: The pipeline applies conditions or functions to refine the fetched data as needed.
4. **Destination stream**: The pipeline sends the transformed data to the destination stream for further use or storage.

---

## Next Steps

- [Create and Use Real‐time and Scheduled Pipelines in OpenObserve](https://github.com/debashisborgohain/Project2025/wiki/Create-and-Use-Real%E2%80%90time-and-Scheduled-Pipelines-in-OpenObserve)
- [Manage Pipelines](#)

---

## Related Links
- [Streams](https://openobserve.ai/docs/user-guide/streams/)
- [Functions](https://openobserve.ai/docs/user-guide/functions/)


---