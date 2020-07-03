The serverless deployment uses components from both AWS (Amazon) and GCP (Google Cloud), so you'll need accounts with both services. You'll also want to setup the command line clients for both of these services ([aws](https://aws.amazon.com/cli/) and [gcloud](https://cloud.google.com/sdk/gcloud)). Additionally, you'll need your [normalized](https://github.com/moloch--/leakdb/wiki/Normalizing-Data) data sets.

### Bloom Filter

Next we'll only de-duplicate our data using the LeakDB bloom filter, you do not need to compute indexes for the serverless deployment but removing duplicates will help save on costs since BigQuery charges for storage as well as the amount of data consumed per-query.

#### Basic Example
```
$ ./leakdb-curator bloom --json normalized.json --output bloomed.json
```

You can use `./leakdb-curator bloom --help` to see all possible options. However, the most important options for the bloom filter will be `--filter-size` and `--filter-hashes`, which control the size in GBs of the bloom filter and the number of hash functions used. This will affect your false-positive rate for a given size of data. You can use a [bloom filter calculator](https://krisives.github.io/bloom-calculator/) to determine the optimal settings for the size of your data. The defaults are very conservative, but may need to be adjusted depending on your hardware and the size of your data.

### GCP BigQuery

Next we need to upload our `bloomed.json` to GCP Cloud Storage, you'll need to first [create a storage bucket](https://cloud.google.com/storage/docs/creating-buckets), for the sake of example I've created a bucket called `leakdb-storage` in a project called `leakdb-project`. The storage class/etc. settings for the bucket aren't particularly important as you only need to leave the data in the bucket long enough to import it into BigQuery. Assuming you've setup `gcloud`, you can use the `gsutil` command to upload the file into your bucket, additional details [here](https://cloud.google.com/storage/docs/gsutil/commands/cp):

```
gsutil cp ./bloomed.json gs://leakdb-storage/bloomed.json
```







