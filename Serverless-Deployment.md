The serverless deployment uses components from both AWS (Amazon) and GCP (Google Cloud), so you'll need accounts with both services. You'll also need [normalized](https://github.com/moloch--/leakdb/wiki/Normalizing-Data) data sets first.

### Bloom Filter

Next we'll only de-duplicate our data using the LeakDB bloom filter, you do not need to compute indexes for the serverless deployment but removing duplicates will help save on costs since BigQuery charges for storage as well as the amount of data consumed per-query.

#### Basic Example
```
$ ./leakdb-curator bloom --json normalized.json --output bloomed.json
```

You can use `./leakdb-curator bloom --help` to see all possible options. However, the most important options for the bloom filter will be `--filter-size` and `--filter-hashes`, which control the size in GBs of the bloom filter and the number of hash functions used. This will affect your false-positive rate for a given size of data. You can use a [bloom filter calculator](https://krisives.github.io/bloom-calculator/) to determine the optimal settings for the size of your data. The defaults are very conservative, but may need to be adjusted depending on your hardware and the size of your data.
