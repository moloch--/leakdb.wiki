The serverless deployment uses components from both AWS (Amazon) and GCP (Google Cloud), so you'll need accounts with both services. You'll also want to setup the command line clients for both of these services ([aws](https://aws.amazon.com/cli/) and [gcloud](https://cloud.google.com/sdk/gcloud)). Additionally, you'll need your [normalized](https://github.com/moloch--/leakdb/wiki/Normalizing-Data) data sets.

### Bloom Filter

Next we'll only de-duplicate our data using the LeakDB bloom filter, you do not need to compute indexes for the serverless deployment but removing duplicates will help save on costs since BigQuery charges for storage as well as the amount of data consumed per-query.

#### Basic Example
```
$ ./leakdb-curator bloom --json normalized.json --output bloomed.json
```

You can use `./leakdb-curator bloom --help` to see all possible options. However, the most important options for the bloom filter will be `--filter-size` and `--filter-hashes`, which control the size in GBs of the bloom filter and the number of hash functions used. This will affect your false-positive rate for a given size of data. You can use a [bloom filter calculator](https://krisives.github.io/bloom-calculator/) to determine the optimal settings for the size of your data. The defaults are very conservative, but may need to be adjusted depending on your hardware and the size of your data.

### GCP BigQuery

Next we need to upload our `bloomed.json` to GCP Cloud Storage, you'll need to first [create a storage bucket](https://cloud.google.com/storage/docs/creating-buckets), for the sake of example I've created a bucket called `leakdb_storage` in a project called `leakdb_project`. The storage class/etc. settings for the bucket aren't particularly important as you only need to leave the data in the bucket long enough to import it into BigQuery. Assuming you've setup `gcloud`, you can use the `gsutil` command to upload the file into your bucket, additional details [here](https://cloud.google.com/storage/docs/gsutil/commands/cp):

```
gsutil cp ./bloomed.json gs://leakdb_storage/bloomed.json
```

Next we'll create a BigQuery data set, in the this example I've create a BigQuery dataset called `leakdb_dataset`, you shouldn't need to adjust any of the default settings for the service unless you want to; additional details [here](https://cloud.google.com/bigquery/docs/datasets). 

Within this dataset we'll create a new table, just click the "Create Table" option. For the table source select "Google Cloud Storage" then use the browse button to select the `bloomed.json` file we uploaded earlier (tip: you need to double click folders while browsing in this UI). Name the table whatever you want, but I like to version my tables so I'll name mine `leakdb_v1`. Once you've selected this file the File Format should automatically adjust itself to be JSONL. Next be sure you check the "Auto Detect" Schema option, this is very important. Then just click the "Create table" button and BigQuery should do it's magic.

From here you should be able to manually query the datset, go to the BigQuery query editor and run a basic query such as the following to make sure we've setup everything correctly:

```
SELECT COUNT(*) FROM leakdb_project.leakdb_dataset.leakdb_v1
```

Using the query editor we can also do analysis of the data that is not exposed in the LeakDB APIs. For example, if you wanted to create a wordlist of the 100 most common passwords in your dataset you can simply run the following query:

```
SELECT `password`, COUNT(`password`) AS `value_occurrence` FROM `leakdb_project.leakdb_dataset.leakdb_v1`
    GROUP BY `password`
    ORDER BY `value_occurrence` DESC
    LIMIT    100;
```

I may add additional APIs in the future to query this type of information, but for now you can manually run these types of queries and save the results via the GCP web UI.

### AWS Lambda & API Gateway

Next we'll setup an AWS Lambda function and API Gateway to make the service accessible via JSON API/command line client. To compile the Lambda function simply run `make lambda`, which should produce a `leakdb-lambda.zip` file in the `bin` directory.