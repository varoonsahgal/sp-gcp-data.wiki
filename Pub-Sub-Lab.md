Navigate to pub/sub then create a topic and name it `<your-initials>-streaming-topic`.

Leave the defaults alone and that will automatically create a subscription for you as well.

The subscription that it creates will have a delivery type of Pull by default which is what we want - this means our subscriber will request delivery of messages from the topic as opposed to the pub/sub topic pushing messages to the subscriber as soon as they are received :

<img width="1173" alt="Screen Shot 2023-06-08 at 6 43 14 PM" src="https://github.com/varoonsahgal/sp-gcp-data/assets/25653204/96dab772-93d3-4087-b73c-18d976e6bde5">

Remember a publisher could be anything sending data - traffic sensors, cell phones, etc.


