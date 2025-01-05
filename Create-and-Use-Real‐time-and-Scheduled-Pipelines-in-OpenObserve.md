This guide shows you how to create and use real-time and scheduled pipelines in OpenObserve.
## Table of Contents
1. [Prerequisites](#Prerequisites)
2. [Create a Pipeline](#create-a-pipeline)
3. [Use the Pipeline](#use-the-pipeline)
4. [Troubleshoot](#troubleshoot)

---

## Prerequisites

- Your OpenObserve instance is up and running.
- You have a functioning [Stream](https://openobserve.ai/docs/user-guide/streams/) where data gets ingested. This Stream will be used as a source stream in the pipeline.

---

## Create a Pipeline

### Step 1: Open the pipeline editor
1. Log in to OpenObserve.
2. From the navigation panel, select **Pipelines**.
3. In the **Pipelines** tab, click the **Add Pipeline** button in the top-right corner. 

![Pipeline in OpenObserve](https://github.com/debashisborgohain/Project2025/blob/main/images/realtime%20pipeline%201.png) 
This opens up the pipeline editor.

![Pipeline Editor in OpenObserve](https://github.com/debashisborgohain/Project2025/blob/main/images/realtime%20pipeline%202.png)
### Step 2: Enter a unique pipeline name

### Step 3: Configure the source based on the pipeline type
1. From the **Source** section, drag a **Stream** or **Query** node into the editor based on the following requirement:
   - To set up a real-time pipeline: Choose **Stream** node.
   - To set up a scheduled pipeline: Choose **Query** node.
2. Edit the source node:
   - Select **Stream Type**.
   - **For Stream node**: Use the drop-down menu under **Stream Name** to select the source stream. Ensure that the source stream is functioning. 
![source stream realtime](https://github.com/debashisborgohain/Project2025/blob/main/images/realtime%20pipeline%203.png)
   - **For Query node**: Under **SQL**, write a query to fetch data from a source. Schedule the query execution by setting the **Frequency** and **Period**. For details, visit [Pipelines in OpenObserve](https://github.com/debashisborgohain/Project2025/wiki/Pipelines-in-OpenObserve#scheduled-pipelines). In the following example, data is ingested periodically into the stream **k8s_logs**. The query runs every 2 minutes and fetches all data that was ingested into the stream **k8s_logs** in the preceding 2-minute interval.
![Query node](https://github.com/debashisborgohain/Project2025/blob/main/images/pipeline2.png)
     
3. Click **Save** to confirm the source node.


### Step 4: Set Transform Conditions
1. From the **Transform** section, drag a **Function** or **Condition** node into the pipeline editor.
2. Click the edit icon to configure the selected node.
- **For a Condition node**: From the **Associate Condition** form, add one or more conditions to refine the data. Select the field name from the drop-down menu.
     > **Note**: If the selected source is functioning, the drop-down list shows all the field names in the source stream.

![function in realtime pipeline](https://github.com/debashisborgohain/Project2025/blob/main/images/realtime%20pipeline%204.png)  
- **For a Function node**: From the **Associate Function** form, select an existing function or create a new function to associate with the pipeline. For details, see the [Functions Guide](https://openobserve.ai/docs/user-guide/functions/).

![function in realtime pipeline](https://github.com/debashisborgohain/Project2025/blob/main/images/realtime%20pipeline%205.png)

3. Click **Save** to confirm the transform node.

### Step 5: Edit the destination stream

1. Drag a **Stream** node into the editor.
2. Click the edit icon in the destination **Stream** node.
3. In the **Associate Stream** form:
   - From the **Stream Name** drop-down, select an existing stream or toggle **Create New Stream** to create a new destination stream.
   - Select the **Stream Type**.
4. Click **Save** to confirm the destination node.

![destination stream](https://github.com/debashisborgohain/Project2025/blob/main/images/realtime%20pipeline%206.png)
### Step 6: Connect the Source, Transform, and Destination nodes to complete the data flow order
- Use the **remove icon** (![remove icon](https://github.com/debashisborgohain/Project2025/blob/main/images/icon%201.png)) to remove any incorrect connection.
- Use the **connection icon** (![connection icon](https://github.com/debashisborgohain/Project2025/blob/main/images/icon%202.png)) to build a connection between two nodes.

![realtime pipeline node connection](https://github.com/debashisborgohain/Project2025/blob/main/images/realtime%20pipeline%207.png)
### Step 7: Save the pipeline

The pipeline gets activated automatically. Learn how to [manage pipelines](https://github.com/debashisborgohain/Project2025/wiki/Manage-Pipelines-in-OpenObserve).

![active pipeline](https://github.com/debashisborgohain/Project2025/blob/main/images/realtime%20pipeline%208.png)

---

## Use the Pipeline

### Prerequisite
- Ensure that the pipeline is active.

### Step 1: Data ingestion 

Use `curl` or other [data ingestion options in OpenObserve](https://openobserve.ai/docs/user-guide/ingestion/).

Example: Ingesting new data from the **k8slog_json.json** file into the **k8s_logs** stream, which is under the **default** organization:
> `curl http://localhost:5080/api/default/k8s_logs/_json -i -u 'root@example.com:Complexpass#123' --data-binary "@k8slog_json.json"`

### Step 2: Pipeline execution
- **For real-time pipelines**: As soon as you ingest data into the source stream, the pipeline gets executed, and starts fetching and processing the data in real time.
- **For scheduled pipelines**: The pipeline executes according to its predefined schedule, fetching and processing data from the source stream at the specified intervals.

### Step 3: Output verification
1. Navigate to **Streams**.
2. Select the destination stream and click the **Stream Details** icon to verify that the transformed data is present.  

![verify output](https://github.com/debashisborgohain/Project2025/blob/main/images/realtime%20pipeline%2010.png)

Your pipeline has successfully transformed the ingested data and sent them to the destination stream.

> **Note**: Real-time pipelines do not store the ingested data in the source stream.

---

## Troubleshoot

1. **Unable to view the field names while configuring Transform Condition node?**  
   - Verify if the source stream is functioning:
     1. From the navigation panel, select **Streams**.
     2. Select the desired stream and check if the **Records** and **Ingested data** fields are populated.

2. **No data in destination stream?**  
   - Ensure the pipeline is active.
   - Check the Transform node for errors.
