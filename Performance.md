Performance is a complicated and nuanced topic, here are some considerations when tweaking LeakDB performance.

### Bloom Filter Performance

There are two main performance metrics we're concerned with while using the bloom filter:
1. False-positive rate
1. Execution time

#### False-positive Rate

The false-positive rate can be adjusted using `--filter-size`, which controls the size of the bloom filter in GBs and `--filter-hashes`, which controls the number of hash functions used by the filter. If you know the size of your dataset you can calculate these variables for a desired false-positive rate using a [bloom filter calculator](https://krisives.github.io/bloom-calculator/), but generally speaking the high these two numbers the lower the false positive rate.

#### Execution Time

The bloom filter provides a `--workers` option to adjust the number of worker threads that run in parallel during the bloom filter processes. However, the limiting factor is most likely your storage device not your CPU so increasing the number of workers is unlikely to yield better performance unless your storage device is out running your CPU. Additionally, increasing the number of workers also increases lock contention so there's a real chance that increasing this number my decrease execution time if you're not careful.
