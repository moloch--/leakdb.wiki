## Overview

De-duplicating data in LeakDB is done via the curator's `bloom` command, which uses a bloom filter to detect duplicate values in normalized input data.

__⚠️ Performance: __ Note that we need to read the entire file to feed all values into the bloom filter. This means the bottle neck for performances will likely be your disk speed.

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