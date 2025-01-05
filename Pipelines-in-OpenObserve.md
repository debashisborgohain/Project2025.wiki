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

**Screen Path**: To add a pipeline, navigate to `Pipelines > Pipelines > Add Pipeline`.

---

## Types of Pipelines

OpenObserve supports two types of pipelines to cater to different data processing needs:
- **Real-Time Pipelines**
- **Scheduled Pipelines**

---

### Real-Time Pipelines

- **What they do**: Real-time pipelines process data instantly as it is ingested into a stream, called the source stream. They apply transformation functions or filtering conditions to refine the data before sending it to another stream, called the destination stream.
- **When to use**: Use real-time pipelines when you need immediate processing, such as monitoring live data, cleaning logs, or applying transformations on the fly.

#### How it works:
1. **Source stream**: Data enters the pipeline through the source stream.
2. **Transformation**: The pipeline applies conditions or functions to filter and transform the data.
3. **Destination stream**: The transformed data is sent to the destination stream for further use or storage.

---

### Scheduled Pipelines

- **What they do**: Scheduled pipelines operate periodically. They fetch data at user-defined time intervals, apply transformations, and send the processed data to the destination stream.
- **When to use**: Use scheduled pipelines for tasks that do not require immediate processing, such as generating periodic reports or processing historical data in batches.

#### How it works:
1. **Source query**: Data gets ingested into a stream periodically. Using an SQL query, the pipeline fetches all data ingested within a specific period. The query runs automatically at the defined interval.
2. **Set the schedule**: Users define how frequently the query runs and fetches data using the following options:
3. **Transformation**: The pipeline applies conditions or functions to refine the fetched data as needed.
4. **Destination stream**: The pipeline sends the transformed data to the destination stream for further use or storage.

---

## Next Steps

- [Create and Use Real-Time Pipelines](#)
- [Create and Use Scheduled Pipelines](#)
- [Manage Pipelines](#)

---

## Related Links
- [Streams](#)
- [Functions](#)


