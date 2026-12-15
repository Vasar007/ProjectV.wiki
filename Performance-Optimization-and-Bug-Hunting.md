# Performance Optimization and Bug Hunting

A rejected title stopped a job. A repeated configuration request also cost one HTTP call per movie search.
Each study links to the code, the tests and the changes that explain the result.

The date is the start of the run. The wiki repository keeps its studies under `performance-optimization-and-bug-hunting/<date>/`.

## Run report

| Source | Result | Page |
| --- | --- | --- |
| All runs | Findings, changes, measurements and open questions for ProjectV. | [[Performance-Optimization-and-Bug-Hunting-Run-Report]] |

## 2026-12-15

| Source | Result | Page |
| --- | --- | --- |
| TMDb searches and the Steam index | Five hundred warm searches needed no configuration requests. The first Steam index used less memory on a list of games. | [[Performance-TMDb-and-Steam]] |
| Job completion | A short title, a duplicate from another source and a late provider result exposed three causes of stalled jobs. | [[Bug-Hunting-Job-Completion]] |
| Service contracts | Session replacement, regional formats and local HTTP responses exposed errors that a successful build missed. | [[Bug-Hunting-Service-Contracts]] |
