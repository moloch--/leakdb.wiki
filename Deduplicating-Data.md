## Overview

Deduplicating data in LeakDB is done via the curator's `bloom` command, which uses a bloom filter to detect duplicate values in normalized input data. The `bloom` command is generally used to consolidate the output(s) of the [normalization script](https://github.com/moloch--/leakdb/wiki/Normalizing-Data) into a single JSON file as well as remove duplicate entries. The output of this process is typically fed into the `index` command or ingested into BigQuery.

__⚠️ Performance:__ Note that we need to read the entire file to feed all values into the bloom filter. This means the performance bottle neck will likely be your disk speed.

The `bloom` command has the following options:

```
$ ./leakdb-curator bloom --help
Apply bloom filter to remove duplicates

Usage:
  leakdb-curator bloom [flags]

Flags:
  -f, --filter-hashes uint   number of bloom filter hash functions (default 4)
  -L, --filter-load string   load existing bloom filter from saved file
  -S, --filter-save string   save bloom filter to file when complete
  -s, --filter-size uint     bloom filter size in GBs (default 8)
  -h, --help                 help for bloom
  -j, --json string          target input directory of file(s)
  -o, --output string        output json file
  -w, --workers uint         number of worker threads (default 32)
```

The most important parameters are `--filter-hashes` and `--filter-size` these are the number of hashes functions to use and the total size of the bit array used by the bloom filter, which will affect the false-positive rate of the deduplication process. You can use a [bloom filter calculator](https://krisives.github.io/bloom-calculator/) to determine what the ideal values are for your input size and acceptable false-positive rate.