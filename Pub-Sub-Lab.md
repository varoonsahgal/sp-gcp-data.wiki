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

Then, navigate to Cloud Storage and create a new bucket - it needs to be globally unique so name it something like `pubsubbucket-<yourinitials>-<today's date>`




<img width="929" alt="Screen Shot 2023-06-08 at 7 34 50 PM" src="https://github.com/varoonsahgal/sp-gcp-data/assets/25653204/5c4a6abd-ed85-433d-a9af-942003efdec7">




Navigate to pub/sub then create a topic and name it `<your-initials>-streaming-topic`.

Leave the defaults alone and that will automatically create a subscription for you as well.

The subscription that it creates will have a delivery type of Pull by default which is what we want - this means our subscriber will request delivery of messages from the topic as opposed to the pub/sub topic pushing messages to the subscriber as soon as they are received :

<img width="1173" alt="Screen Shot 2023-06-08 at 6 43 14 PM" src="https://github.com/varoonsahgal/sp-gcp-data/assets/25653204/96dab772-93d3-4087-b73c-18d976e6bde5">

Remember a publisher could be anything sending data - traffic sensors, cell phones, etc.


