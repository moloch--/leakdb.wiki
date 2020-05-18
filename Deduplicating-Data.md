## Overview

De-duplicating data in LeakDB is done via the curator's `bloom` command, which uses a bloom filter to detect duplicate values in normalized input data. The `bloom` command is generally used to consolidate the output(s) of the [normalization script](https://github.com/moloch--/leakdb/wiki/Normalizing-Data) into a single JSON file as well as remove duplicate entries. The output of this process is also ideal for use with BigQuery.

__⚠️ Performance:__ Note that we need to read the entire file to feed all values into the bloom filter. This means the bottle neck for performances will likely be your disk speed.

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