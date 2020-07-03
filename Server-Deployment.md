### Curating Data Sets

Before starting the curation process, ensure that you've normalized as much data as possible. See the [Normalize data](https://github.com/moloch--/leakdb/wiki/Normalizing-Data) page for details.

The curation process takes your normalized data sets then removes duplicates, computes indexes, and sorts the indexes so that they can be searched efficiently. You'll use the `leakdb-curator` program to do all of this. Let's say you have a single file with all of your normalized data `normalized.json`:

##### Basic Example
```
$ ./leakdb-curator --json normalized.json
```

This will produce a `leakdb/` directory with the results of the process, it should look something like:

```
drwx------ 2 moloch moloch 4.0K Jul  3 07:45 ./
drwxrwxr-x 7 moloch moloch 4.0K Jul  3 11:58 ../
-rw------- 1 moloch moloch  55G Jul  3 02:53 bloomed.json
-rw-rw-r-- 1 moloch moloch 6.2G Jul  3 08:15 email.idx
-rw-rw-r-- 1 moloch moloch 6.2G Jul  3 07:45 user.idx
```

* `bloomed.json` - The results of the bloom filter (de-duplication) process.
* `email.idx` - The email index of the `bloom.json` file
* `user.idx` - The user index of the `bloom.json`
* `domain.idx` - The domain index of the `bloom.json`, not that by default this file is not generated since it takes a very long time to index domains due to the large number of collisions inherent in this type of data (e.g., lots of people use Gmail).


### Performance

There are a lot of options that can affect the performance:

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
