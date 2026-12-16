# testingmlp: Testing memory-level parallelism

Processor cores can issue multiple memory requests. How many concurrent memory requests can your processor cores support?

The answer seem to vary between 1 and 25, more or less. 

To assess memory-level parallelism, we designed a pointer-chasing benchmark that relies on multiple "lanes" (independent pointer-chasing routines). By increasing the number of "lanes" up to the point where performance stops increasing, we can measure the level parallelism in your processor.

Our benchmark is designed for Linux. It won't work on Windows.

One limitation of our approach has to do with page walking: we work we are RAM-size array and the translation lookaside buffer (TLB) is put to work. If at all possible, you should run this benchmark with transparent huge pages. If you cannot, then report this limitation along with your numbers.




## Usage

```
make
./testingmlp
```

You can configure the benchmark with environment variables:

| Variable | Default | Meaning |
|---|---|---|
| `MLP_START` | 32768 | Smallest array size, in units of 8 KiB (1024 64-bit words). The default is 256 MiB. |
| `MLP_STOP` | 32768 | Largest array size, in the same units. It must be at least `MLP_START`. |
| `MLP_MAX_MLP` | 40 | Largest number of lanes to test (at most 200). |
| `MLP_REPEAT` | 30 | Number of runs for each number of lanes. We keep the fastest. |
| `MLP_CSV` | 0 | `1`: output bandwidths (MB/s) as CSV. `2`: output speedups as CSV. |
| `MLP_DISTRIBUTION` | 0 | `1`: also print timing statistics for each number of lanes. |

From `MLP_START` to `MLP_STOP`, the size grows by a factor of 2^(1/4) at each step. The benchmark uses
twice the array size in memory, because it needs an index as large as the array.

The array should be much larger than the last-level cache, otherwise you are measuring the cache and not
the RAM. Under Linux and macOS, the benchmark queries the size of the last-level cache and prints a warning
(to the standard error) if the smallest array is less than 8 times larger. On Apple Silicon, the check relies
on the L2 cache of the performance cores, because macOS does not report the size of the system-level cache.

For example, to test a 1 GiB array with up to 99 lanes, pinned to one core:

```
MLP_START=131072 MLP_STOP=131072 MLP_MAX_MLP=99 MLP_REPEAT=5 MLP_CSV=1 taskset -c 0 ./testingmlp > mlp.csv
```

The CSV mode skips a check done for each number of lanes, which is slow on large arrays.


## Sample output

```
$ ./testingmlp
Initializing array made of 33554432 64-bit words.
Applying Sattolo's algorithm.
Surgery on the long cycle.
Verifying the neighboring distance...
mindist = 335544 vs 335544
Time to sum up the array (linear scan) 0.011 s (x 8 = 0.084 s), bandwidth = 24256.2 MB/s
Legend:
  BandW: Implied bandwidth (assuming 64-byte cache line) in MB/s
  % Eff: Effectiness of this lane count compared to the prior, as a % of ideal
  Speedup: Speedup factor for this many lanes versus one lane
---------------------------------------------------------------------
- # of lanes --- time (s) ---- BandW -- ns/hit -- % Eff -- Speedup --
---------------------------------------------------------------------
           1     2.719856        753      81.1       0%        1.0
           2     1.366652       1499      40.7     100%        2.0
           3     0.915235       2238      27.3      99%        3.0
           4     0.690618       2965      20.6      98%        3.9
           5     0.556533       3680      16.6      97%        4.9
           6     0.469215       4365      14.0      94%        5.8
           7     0.406813       5034      12.1      93%        6.7
           8     0.359100       5703      10.7      94%        7.6
           9     0.323974       6321       9.7      88%        8.4
          10     0.296101       6917       8.8      86%        9.2
          11     0.278978       7341       8.3      64%        9.7
          12     0.269778       7591       8.0      40%       10.1
```
