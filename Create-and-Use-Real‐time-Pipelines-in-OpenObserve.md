This guide walks you through the steps to create and use real-time pipelines in OpenObserve.
## Table of Contents
1. [Prerequisites](#Prerequisites)
2. [Create a Real-Time Pipeline](#create-a-real-time-pipeline)
3. [Use the Real-Time Pipeline](#use-the-real-time-pipeline)
4. [Troubleshoot](#troubleshoot)

---

## Prerequisites

- Your OpenObserve instance is up and running.
- You have a functioning [Stream](https://openobserve.ai/docs/user-guide/streams/) where data gets ingested. This Stream be used as a source stream in the pipeline.

---

## Create a Real-Time Pipeline

### Step 1: Open the pipeline editor
1. Log in to OpenObserve.
2. From the navigation panel, select **Pipelines**.
3. In the **Pipelines** tab, click the **Add Pipeline** button in the top-right corner. 

![Pipeline in OpenObserve](https://github.com/debashisborgohain/Project2025/blob/main/images/realtime%20pipeline%201.png) 
This opens up the pipeline editor.

![Pipeline Editor in OpenObserve](https://github.com/debashisborgohain/Project2025/blob/main/images/realtime%20pipeline%202.png)
### Step 2: Enter a unique pipeline name

### Step 3: Configure the source stream
1. From the **Source** section, drag a **Stream** node into the editor.
2. In the **Associate Stream** form:
   - Select **Stream Type**.
   - Use the drop-down menu under **Stream Name** to select the source stream.  
     Ensure that the stream is functioning.
3. Click **Save** to confirm the source node.

![source stream realtime](https://github.com/debashisborgohain/Project2025/blob/main/images/realtime%20pipeline%203.png)
### Step 4: Set transformation conditions
1. From the **Transformation** section, drag a **Function** or **Condition** node into the pipeline editor.
2. Click the edit icon to configure the selected node.
- **For a Condition node**: From the **Associate Condition** form, add one or more conditions to refine the data. Select the field name from the drop-down menu.
     > **Note**: If the selected source is functioning, the drop-down list shows all the field names in the source stream.

![function in realtime pipeline](https://github.com/debashisborgohain/Project2025/blob/main/images/realtime%20pipeline%204.png)  
- **For a Function node**: From the **Associate Function** form, select an existing function or create a new function to associate with the pipeline. For details, see the [Functions Guide](https://openobserve.ai/docs/user-guide/functions/).

![function in realtime pipeline](https://github.com/debashisborgohain/Project2025/blob/main/images/realtime%20pipeline%205.png)

3. Click **Save** to confirm the transformation node.

### Step 5: Edit the destination stream
The pipeline editor adds a default destination stream automatically after the source stream is configured. If you wish to send the transformed data back to the source stream, no changes are required.

To send data to a different stream:
1. Click the edit icon in the destination node.
2. In the **Associate Stream** form:
   - From the **Stream Name** drop-down, select an existing stream or toggle **Create New Stream** to create a new destination stream.
   - Select the **Stream Type**.
3. Click **Save** to confirm the destination node.

![destination stream](https://github.com/debashisborgohain/Project2025/blob/main/images/realtime%20pipeline%206.png)
### Step 6: Connect the Source, Transformation, and Destination nodes to complete the data flow order
- Use the **remove icon** (![remove icon](https://github.com/debashisborgohain/Project2025/blob/main/images/icon%201.png)) to remove any incorrect connection.
- Use the **connection icon** (![connection icon](https://github.com/debashisborgohain/Project2025/blob/main/images/icon%202.png)) to build a connection between two nodes.

![realtime pipeline node connection](https://github.com/debashisborgohain/Project2025/blob/main/images/realtime%20pipeline%207.png)
### Step 7: Save the pipeline

The pipeline gets activated automatically. Learn how to [manage pipelines](https://github.com/debashisborgohain/Project2025/wiki/Manage-Pipelines-in-OpenObserve).

![active pipeline](https://github.com/debashisborgohain/Project2025/blob/main/images/realtime%20pipeline%208.png)
---

## Use the Real-Time Pipeline

### Prerequisite
- Ensure that the pipeline is active.

### Steps

#### Step 1: Ingest new data into the source stream

Use `curl` or other [data ingestion options in OpenObserve](https://openobserve.ai/docs/user-guide/ingestion/).

Example: Ingesting new data from the **K8slog_json.json** file into the **K8s_logs** stream, which is under the **default** organization:
> `curl http://localhost:5080/api/default/k8s_logs/_json -i -u 'root@example.com:Complexpass#123' --data-binary "@k8slog_json.json"`

#### Step 2: Monitor the pipeline
As soon as the data gets ingested into the source stream, the pipeline starts fetching and processing the data in real time.

#### Step 3: Verify the output
1. Navigate to **Streams**.
2. Select the destination stream and click the **Stream Details** icon to verify that the transformed data is present.  

![verify output](https://github.com/debashisborgohain/Project2025/blob/main/images/realtime%20pipeline%2010.png)

Your pipeline has successfully transformed the ingested data and sent them to the destination stream.

> **Note**: Real-time pipelines do not store the ingested data in the source stream.

---

## Troubleshoot

1. **Unable to view the field names while configuring transformation Condition node?**  
   - Verify if the stream is functioning:
     1. From the navigation panel, select **Streams**.
     2. Select the desired stream and check if the **Records** and **Ingested data** fields are populated.

2. **No data in destination stream?**  
   - Ensure the pipeline is active.
   - Check the transformation node for errors.
