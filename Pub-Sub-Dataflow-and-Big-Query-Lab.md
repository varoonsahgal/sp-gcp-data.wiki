In this lab we will set up pub/sub and use Dataflow as a subscriber which will then send data over to BigQuery.

We will have to enable some APIs - but why do we have to enable API's in the first place?  Why are they not enabled by default?

There's a few reasons why we have to enable APIs:

Security: Enabling APIs inherently introduces potential security risks. By not enabling APIs by default, GCP ensures that users have control over which APIs are enabled and can manage the associated security implications. It allows users to carefully evaluate and choose the APIs that they actually need for their specific use cases, reducing the attack surface and potential vulnerabilities.

Cost Management: Enabling APIs can result in additional costs, especially for services that are billed based on API usage. By not enabling APIs by default, GCP helps users avoid unintended costs that may arise from inadvertently enabling APIs that they do not require. Users can enable specific APIs as needed, ensuring they have full visibility and control over their usage and associated costs.

Resource Utilization: Enabling APIs consumes system resources, such as CPU, memory, and network bandwidth. By not enabling APIs by default, GCP minimizes resource consumption until explicitly requested by users. This approach helps ensure optimal resource allocation and avoids unnecessary resource utilization for services that may not be relevant to every user.

With that said, let's enable a couple of API's that we will need - you can navigate to API & Services in the left hand menu and then you can see an option to enable API and services in the middle of the page.  Go ahead and enable both Cloud Dataflow and PubSub.

Note that alternatively you could enable the API's through the command line:

```bash
gcloud services enable dataflow.googleapis.com
gcloud services enable pubsub.googleapis.com
```

Next we will create a Cloud Storage bucket that Dataflow will use for it's staging needs.

It needs to be a globally unique name (across all buckets created by ALL users of GCP), so let's just use your project ID to ensure that it's fully unique:

You could use this command to create a bucket with a name of your project ID so that it's unique:

```bash
gsutil mb gs://$DEVSHELL_PROJECT_ID
```

Note that gsutil is only used with the Google Cloud Storage service.  `mb` is shorthand for make bucket and then after that we provide the name of course.


## Clone Github repository
We next want to clone a Github repository, go ahead and run these commands - the repository has some data from Google that we will utilize:

```bash
cd ~
git clone https://github.com/varoonsahgal/gcp-data.git
```


## Create a Pub/Sub Topic


Create a topic in cloud shell like so:

```bash
gcloud pubsub topics create sandiego
```
It should create the topic pretty quickly.

Navigate back to the console and if you search for "pub/sub" you should be able to find the topic that you just created.  

We do not currently have any subscriptions, which we will fix when we create a streaming Dataflow job.

## Create a BigQuery dataset

We will create a dataset in BigQuery - but first, what is BigQuery again?

Imagine you have a massive amount of data, like customer information, sales records, or website logs. BigQuery allows you to store all that data in a structured and organized manner so that it can be easily accessed and analyzed later.

Once your data is stored in BigQuery, you can perform complex queries on it. Queries are like questions you ask the data, such as "What were the total sales last month?" or "Which products are most popular among our customers?" BigQuery processes these queries extremely fast, even with terabytes or petabytes of data, allowing you to get answers in seconds or minutes.

In BigQuery, a dataset is a container that holds and organizes your data.

It acts as a logical grouping of related tables, views, and other BigQuery objects.

Think of a dataset as a folder that allows you to organize and manage your data within BigQuery.


Let's create a BigQuery dataset to stream data into - run this command in Cloud Shell:

```bash
bq mk --dataset $DEVSHELL_PROJECT_ID:demos
```

Note that you may have to enable the BigQuery API which you can do through the console.

The name of the dataset will be demos that will live within our project ID.  You can navigate to BigQuery in the console and you should be able to see the demos folder within your project.

The table that we will be using will be named average_speeds (it does not exist yet). We do not create the table yet, but Dataflow will create it within the BigQuery dataset for us.


We now have our pub/sub topic and biquery dataset created - now we need to create the Dataflow streaming job.

## View the Dataflow template

Cloud Dataflow uses Apache Beam.  Let's take a look at the AverageSpeeds.java file - this is the Apache Beam template that Dataflow is going to use.

We will not be interacting with the template directly. We will be using a script that will install the Java environment and execute the template as a Dataflow job - but go ahead and take a look at the template:

```bash
vim gcp-data/courses/streaming/process/sandiego/src/main/java/com/google/cloud/training/dataanalyst/sandiego/AverageSpeeds.java
```

Towards the bottom is where it inserts into a BigQuery table.

You will see various references to Apache Beam constructs - read here for more info: https://cloud.google.com/dataflow/docs/concepts/beam-programming-model#:~:text=A%20PCollection%20represents%20a%20potentially,each%20step%20in%20your%20pipeline.



## Create the Dataflow streaming job

Go to the Dataflow job script directory:

```bash
cd ~/gcp-data/courses/streaming/process/sandiego 
```

Execute the script that creates the Dataflow streaming job, and subscribe to the Pub/Sub topic.

This script passes along the Project ID, staging bucket (also the Project ID), and the name of the Java template to use:

```bash
./run_oncloud.sh $DEVSHELL_PROJECT_ID $DEVSHELL_PROJECT_ID AverageSpeeds
```

When complete, the streaming job will be subscribed to our Pub/Sub topic, and waiting for streaming input from our simulated sensor data.

In the console, navigate to Cloud Dataflow and you can see the streaming job there.  There is no data streaming into it yet.  Click on the name of the Dataflow job and you can see the series of PCollection steps.  Recall that this is our data processing phase!

Dataflow will basically be our ETL phase - it will convert/transform the data so that it's in an "analysis-ready" format for BigQuery.  Then, of course Dataflow will send the transformed data over to BigQuery.

Navigate to pub/sub and then subscribers - you should see that our Dataflow job is subscribed to our pub/sub topic and waiting for data from it!

Now, the next step is to send some simulated traffic data to this pipeline - for this we have a Python script...in the next step we will run that script...

## Publish Simulated Traffic Sensor Data to Pub/Sub via a Python Script and Pre-Created Dataset


Browse to the Python script directory:

```bash
cd ~/gcp-data/courses/streaming/publish
```

Inside

Install any requirements for the Python script:

```bash
pip install -U google-cloud-pubsub
```

Download the simulated sensor data which will be used by the Python script:

```bash
gsutil cp gs://la-gcloud-course-resources/sandiego/sensor_obs2008.csv.gz .
```

Execute the Python script to publish simulated streaming data to Pub/Sub - every 5 seconds this script will send hundreds of messages to our pub/sub topic :

```bash
./send_sensor_data.py --speedFactor=60 --project=$DEVSHELL_PROJECT_ID
```

Once the data gets sent to pub/sub, Dataflow (our subscriber) will take the messages, transform them and put them into our BigQuery dataset. 

You can leave the script running for now, but please be sure to kill it later with CTRL-C. 

Go ahead and navigate to Dataflow and you should see the different stages being triggered in real time.

## View the Streamed Data in BigQuery

In BigQuery, navigate to demos and then to the average_speeds table.  You may or may not be able to see/preview data in the table depending on how quickly you view the data.

Regardless, you should be able to query the table in BigQuery.  Go ahead and execute the following query against this table to view the current streamed data, both in the table and in the streaming buffer:

```bash
SELECT *
FROM `demos.average_speeds` LIMIT 1000
```


Notice the total count of records at the bottom. Wait about a minute and run the same query again (be sure to uncheck use cached results in query options) and notice that the number has increased.


## Use Aggregated Queries to Gain Insights

Let's get some use out of this data. If we wanted to forecast some necessary road maintenance, we would need to know which lanes have the most traffic, to know which ones will require resurfacing first.  In this data, we have 6 different lanes.

Enter the following query to view which lanes have the most sensor counts:

```sql
SELECT lane, count(lane) as total
FROM `demos.average_speeds`
GROUP BY lane
ORDER BY total DESC
```

We can also view which lanes have the highest average speeds:

```sql
SELECT lane, avg(speed) as average_speed
FROM `demos.average_speeds`
GROUP BY lane
ORDER BY average_speed DESC
```

## Kill the job

Please be sure to kill the script in cloud shell by running CTRL-C


## Flow of events for the lab
This is the set of events in this lab:


<img width="769" alt="Streaming Traffic Sensor Pipeline" src="https://github.com/varoonsahgal/sp-gcp-data/assets/25653204/ac31e06d-5cc7-4506-a16f-70d6200ab15a">




