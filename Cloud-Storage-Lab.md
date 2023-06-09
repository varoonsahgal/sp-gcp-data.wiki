# Cloud Storage - object versioning lab

First go ahead and navigate to Cloud Storage and create a new bucket.

By default when you delete a file in Google Cloud storage, it’s irrevocably deleted - it can’t be recovered

However, Object versioning solves this issue - instead of deleting or overwriting an object, it archives it so that it can be recovered


Navigate to Cloud Storage -> buckets -> create a new bucket 

<img width="876" alt="Screen Shot 2023-06-08 at 4 16 21 PM" src="https://github.com/varoonsahgal/sp-gcp-data/assets/25653204/82b146e8-70d6-4926-8ec3-ee2f934cfe6d">

Also go ahead and open up Cloud Shell:

<img width="858" alt="Screen Shot 2023-06-08 at 4 18 07 PM" src="https://github.com/varoonsahgal/sp-gcp-data/assets/25653204/97e834a6-3525-4db5-9864-cf2a6f5b8255">


We can setup versioning for our bucket either through the command line or through the web console.

Let's try the command line to get some familiarity working with the GCP CLI.

By default all versioning is off. To check that versioning is turned on, we have to execute this command - where you replace `<BUCKET>` with the name of the bucket.

```bash
gsutil versioning get gs://<BUCKET>
```

You should get some output like this - telling us that versioning is indeed turned off:


<img width="856" alt="Screen Shot 2023-06-08 at 4 41 10 PM" src="https://github.com/varoonsahgal/sp-gcp-data/assets/25653204/e3432204-b2fc-481e-aaf1-7643cbd460c2">

To enable Object versioning on your bucket you can run this - go ahead and run it:

```bash
gsutil versioning set on gs://<BUCKET>
```

Note that to turn it back off you simply run the same command above, just replacing `on` with `off`.

Now, go ahead and re-check the versioning policy by running this again:

```bash
gsutil versioning get gs://<BUCKET>
```
It should now say versioning is enabled as opposed to suspended - what it said earlier.


Now with versioning enabled, let's experiment by adding a file to our bucket, then delete it, and then we can work with the archived version.

Go ahead and run this in Cloudshell:

```bash
touch somefile
```

Now, how would we copy that file over to our bucket?  We could run this:

```bash
gsutil cp somefile gs://<BUCKET>
```

Refresh the bucket in the console and you should see the file.

We can see the full details of objects in the bucket by running this command:

```bash
gsutil ls -a gs://<BUCKET>
```

You will note that it outputs the name of the file followed by the pound key and some long set of numbers  - those numbers represent the `generation number` of the object.  When you have multiple versions of an archived object, that means multiple generation numbers.

Go ahead and delete the object and you should no longer see it in the console.  

However, that does not mean it's actually deleted from the bucket.

Go ahead and re-run this command:

```bash
gsutil ls -a gs://<BUCKET>
```

You will see that the console will output the object with information - so it's still in the bucket - its just archived!!

If you want to make the archived version a live version again






For other considerations when versioning objects, read here: https://cloud.google.com/storage/docs/object-versioning





## Utilizing the console for versioning

