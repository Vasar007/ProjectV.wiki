# How a rejected title stopped a job

A job received two titles, `Up` and `Arrival`. The filter correctly refused the first one.
The job then waited until the test timed out. The missing result was `Arrival`.

- [Source](#source) identifies the path through the application.
- [Point table](#point-table) compares the failing inputs with nearby controls.
- [What changed](#what-changed) explains how each stage finishes.
- [Result](#result) gives the regression tests and their limits.

## Source

The December 15, 2026 trial used the [shell tests](https://github.com/Vasar007/ProjectV/blob/06a7dc6e9ae20c823b09812f9073c47184734960/Sources/Tests/ProjectV.Core.Tests/Scenarios/ShellRunTests.cs) and a separate probe against [3819d2d0](https://github.com/Vasar007/ProjectV/commit/3819d2d052d7cf27c153347cd993ab36a5a5fc66).
The probe ran the actual shell, the input transmitter and all four pipeline stages with local providers.
A four-second deadline bounded the probe. The regression tests allow 15 seconds.

## Point table

| Input or event | Original result | Verdict |
| --- | --- | --- |
| Ten valid titles | All ten reached the output. | Keep this control. |
| `Arrival` twice in one source | The output contained it once. | The transmitter already handles this case. |
| `Up`, then `Arrival` | Timeout | Discard the rejected input so the next one can proceed. |
| `Movie1` in two sources | Timeout | The job must keep all eleven distinct titles. |
| One provider fails | The job reports an error. | Preserve that outcome. |
| One provider fails and another replies late | Timeout | Finish the job with the original error. |
| OMDb data with only a TMDb rating rule | Timeout | An XML configuration can select this combination. |

## What changed

### The input filter

The [input stage](https://github.com/Vasar007/ProjectV/blob/06a7dc6e9ae20c823b09812f9073c47184734960/Sources/Libraries/ProjectV.DataPipeline/InputtersFlow.cs) accepts titles longer than two characters and tracks distinct titles across sources.
When the main route refused an item, the item remained at the head of the queue.
[PR 438](https://github.com/Vasar007/ProjectV/pull/438) gave rejected items a destination. It kept the length rule intact.

### A late provider

The [crawler stage](https://github.com/Vasar007/ProjectV/blob/06a7dc6e9ae20c823b09812f9073c47184734960/Sources/Libraries/ProjectV.DataPipeline/CrawlersFlow.cs) can receive a result after the consumer fails.
[PR 439](https://github.com/Vasar007/ProjectV/pull/439) gives the result a destination even then. The shell reports the failure and the caller can finish.

### A rating rule for another provider

The usual interface pairs a movie with a compatible rating rule. The XML input can choose a different pair.
[PR 450](https://github.com/Vasar007/ProjectV/pull/450) covers both a result with no matching rule and a result with a valid destination.
A fix that discards every result fails the second case.

## Result

[PR 442](https://github.com/Vasar007/ProjectV/pull/442) added tests through the public shell. The shell completed valid jobs, despite the suspected completion problem in [issue 343](https://github.com/Vasar007/ProjectV/issues/343).
Three deliberate faults did fail the tests. One lost a rating, one reported success after a failed save and one returned the wrong status after a search failed.

The issue concerned completion and error handling. These deadlines do not measure throughput.
See the [search measurements](https://github.com/Vasar007/ProjectV/wiki/Performance-TMDb-and-Steam) and the [run report](https://github.com/Vasar007/ProjectV/wiki/Performance-Optimization-and-Bug-Hunting-Run-Report#run-of-2026-12-15).
