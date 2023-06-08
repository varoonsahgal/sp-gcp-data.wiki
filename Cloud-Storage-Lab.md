By default when you delete a file in Google Cloud storage, it’s irrevocably deleted - it can’t be recovered

However, Object versioning solves this issue - instead of deleting or overwriting an object, it archives it so that it can be recovered


Navigate to Cloud Storage -> buckets -> create a new bucket 

<img width="876" alt="Screen Shot 2023-06-08 at 4 16 21 PM" src="https://github.com/varoonsahgal/sp-gcp-data/assets/25653204/82b146e8-70d6-4926-8ec3-ee2f934cfe6d">

Also go ahead and open up Cloud Shell:

<img width="858" alt="Screen Shot 2023-06-08 at 4 18 07 PM" src="https://github.com/varoonsahgal/sp-gcp-data/assets/25653204/97e834a6-3525-4db5-9864-cf2a6f5b8255">


All of the setup for versioning takes place through the command line and NOT through the web console.

By default all versioning is off. To check that versioning is turned on, we have to execute this command:

```bash
gsutil versioning get gs://<BUCKET>
```


