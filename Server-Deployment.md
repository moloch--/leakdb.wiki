### Curating Data Sets

Before starting the curation process, ensure that you've normalized as much data as possible. See the [Normalize data](https://github.com/moloch--/leakdb/wiki/Normalizing-Data) page for details.

The curation process takes your normalized data sets then removes duplicates, computes indexes, and sorts the indexes so that they can be searched efficiently. You'll use the `leakdb-curator` program to do all of this.


### Performance

There are a lot of options that can affect the performance.

```
$ ./leakdb-curator --help
Curate data sets for use with LeakDB

Usage:
  leakdb-curator [flags]
  leakdb-curator [command]

Available Commands:
  bloom       Bloom filter
  help        Help about any command
  index       Index a target file
  normalize   Normalize data sets
  search      Search an index for an entry
  sort        Sort an index file
  version     Display version information

Flags:
  -f, --filter-hashes uint    number of bloom filter hash functions (default 14)
  -L, --filter-load string    load existing bloom filter from saved file
  -S, --filter-save string    save bloom filter to file when complete
  -s, --filter-size uint      bloom filter size in GBs (default 8)
  -h, --help                  help for leakdb-curator
  -j, --json string           input file/directory of normalized json file(s)
  -k, --keys strings          Specify keys for index (email, user, domain) (default [user,email])
  -g, --max-goroutines uint   max number of goroutines (default 10000)
  -m, --max-memory uint       max memory in MBs per worker (not exact!) (default 1024)
  -o, --output string         output directory
  -T, --temp string           directory for temp files (default: cwd)
  -w, --workers uint          max number of workers (default 16)

Use "leakdb-curator [command] --help" for more information about a command.
```
