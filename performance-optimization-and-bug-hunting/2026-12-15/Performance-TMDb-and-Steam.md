# One configuration request for 500 movie searches

Before the change, every movie search asked TMDb for the same configuration.
Five crawlers made 500 configuration requests for 500 searches. With an empty cache they needed one request in the first sample.
With a warm cache they needed none. Each search still requested its own movie.

- [Source](#source) links the implementation to its tests.
- [Point table](#point-table) distinguishes the two kinds of reuse.
- [Movie searches](#movie-searches) gives the workload and the measurements.
- [Steam index](#steam-index) compares distinct names with repeated names.
- [Limits](#limits) describes the cases that the measurements leave open.

## Source

The December 15, 2026 run started at [3819d2d0](https://github.com/Vasar007/ProjectV/commit/3819d2d052d7cf27c153347cd993ab36a5a5fc66).
The [TMDb change](https://github.com/Vasar007/ProjectV/pull/441) lets the [crawler](https://github.com/Vasar007/ProjectV/blob/06a7dc6e9ae20c823b09812f9073c47184734960/Sources/Libraries/ProjectV.Crawlers/Movie/TMDb/TmdbCrawler.cs) reuse the first valid configuration.
The [contract tests](https://github.com/Vasar007/ProjectV/blob/06a7dc6e9ae20c823b09812f9073c47184734960/Sources/Tests/ProjectV.TmdbService.Tests/TmdbCrawlerContractTests.cs) count requests and inspect the search results.

## Point table

| Point | Verdict | Place or reason |
| --- | --- | --- |
| Fetch configuration once for each title | Change | Three searches made three requests for the same configuration. |
| Cache the results of a title search | No change | The trial used different titles. Reuse of the configuration alone removed the repeated work. |
| Reserve space for the Steam index | Change | The input already gives a row count. The dictionary can avoid several resizes. |
| Treat every row as a distinct name | Reject | Two games can share a name. The first ID must survive. |

## Movie searches

Each sample ran five crawlers with 100 distinct queries per crawler. A local Kestrel server supplied the responses.
For every crawler the titles matched, the score was 7.5 and the IDs summed to 5,050.
The process included the server, the SDK and the mapping code.

| Per 500 searches | Original | With reuse |
| --- | ---: | ---: |
| Configuration requests, first cold sample | 500 | 1 |
| Configuration requests, warm sample | 500 | 0 |
| Median elapsed time | 252.990 ms | 141.202 ms |
| Median process CPU time | 406.250 ms | 210.938 ms |
| Median managed allocation | 23,908,080 B | 12,659,908 B |
| Elapsed time range | 199.504 to 292.810 ms | 128.226 to 162.608 ms |

The Windows x64 run used Release, SDK 10.0.405 and .NET 10.0.16.
Four fresh processes ran the original, the change, the change and the original. Only the crawler assembly changed.
Each process ran three warmups and nine measured samples. An earlier series overlapped a build and did not enter the results.
Across 18 measured samples per version, generation 0 collections fell from 26 to 14. Neither version triggered a higher generation.

## Steam index

The [Steam index](https://github.com/Vasar007/ProjectV/blob/06a7dc6e9ae20c823b09812f9073c47184734960/Sources/Libraries/ExternalServices/ProjectV.SteamService/Storages/SteamAppsStorage.cs) calls `EnsureCapacity` before the first insert.
A public list of games contained 206,930 rows and 203,261 distinct keys. Both versions produced the same ID sum of 589,509,166,098.

| First fill of a new index, median of 12 pairs | Normal growth | Reserved capacity |
| --- | ---: | ---: |
| Managed allocation | 49,420,136 B | 38,191,888 B |
| Estimated live memory | 20,944,288 B | 18,168,312 B |

A second input repeated one name 100,000 times. Reserving space for every row retained about 3 MB more.
The result depends on the number of unique names and the growth steps of the dictionary.

## Limits

Two users who start at the same time can still request configuration before either request finishes.
The movie timings exclude internet latency. The Steam result covers a new index of games, not a refill of an existing dictionary.
See the [run report](https://github.com/Vasar007/ProjectV/wiki/Performance-Optimization-and-Bug-Hunting-Run-Report#run-of-2026-12-15) for the related fixes and test counts.
