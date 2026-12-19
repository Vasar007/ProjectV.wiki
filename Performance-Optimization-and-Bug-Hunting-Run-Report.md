# Performance Optimization and Bug Hunting Run Report

The review traced stalled jobs through the shell, measured repeated work in the crawlers and tested how the services handle failed requests.
The [run of December 15](#run-of-2026-12-15) covers the original fixes and the follow-up work on tests.
[[Performance-Optimization-and-Bug-Hunting]] lists the individual studies.

## Run of 2026-12-15

The review started at [3819d2d0](https://github.com/Vasar007/ProjectV/commit/3819d2d052d7cf27c153347cd993ab36a5a5fc66). The first 19 pull requests reached [a47565a8](https://github.com/Vasar007/ProjectV/commit/a47565a88ff4881cbd7a01601834920747478dfa).
Of 48 earlier findings, 30 had a path through the code, 13 needed a narrower claim and five no longer held.
The count describes decisions on the original findings. Several shared a cause. Some still need a separate decision or a test.

### Sources

| Study | Question |
| --- | --- |
| [TMDb searches and the Steam index](https://github.com/Vasar007/ProjectV/wiki/Performance-TMDb-and-Steam) | Can the client reuse configuration without changing a result? |
| [Job completion](https://github.com/Vasar007/ProjectV/wiki/Bug-Hunting-Job-Completion) | How does the pipeline handle rejected titles and early failures? |
| [Service contracts](https://github.com/Vasar007/ProjectV/wiki/Bug-Hunting-Service-Contracts) | Can a local service distinguish a bad response from a valid empty result? |

### Changes

| Area | Result | Pull requests |
| --- | --- | --- |
| Job pipeline | Rejected inputs and late results no longer keep the job open. Shell tests cover save failures. | [PR 438](https://github.com/Vasar007/ProjectV/pull/438), [PR 439](https://github.com/Vasar007/ProjectV/pull/439), [PR 442](https://github.com/Vasar007/ProjectV/pull/442), [PR 450](https://github.com/Vasar007/ProjectV/pull/450) |
| Movie providers | Parse provider data independently of local formats and reuse valid configuration. | [PR 440](https://github.com/Vasar007/ProjectV/pull/440), [PR 441](https://github.com/Vasar007/ProjectV/pull/441) |
| Steam | Preserve a full discount, select the date format by language and fill the cache only after the final page. | [PR 446](https://github.com/Vasar007/ProjectV/pull/446), [PR 454](https://github.com/Vasar007/ProjectV/pull/454) |
| Web sessions and HTTP | Keep session replacement separate from a later logout. Stop a retry after a failed login. | [PR 447](https://github.com/Vasar007/ProjectV/pull/447), [PR 451](https://github.com/Vasar007/ProjectV/pull/451) |
| Telegram | Isolate choices in group chats, bound replies and test webhook routes. | [PR 449](https://github.com/Vasar007/ProjectV/pull/449), [PR 453](https://github.com/Vasar007/ProjectV/pull/453) |
| Files | Clean up temporary downloads and preserve distinct titles, quotes and regional scores. | [PR 452](https://github.com/Vasar007/ProjectV/pull/452), [PR 455](https://github.com/Vasar007/ProjectV/pull/455) |
| Build and configuration | Use writable logs, read process variables, align packages and repair build and format failures. | [PR 443](https://github.com/Vasar007/ProjectV/pull/443), [PR 444](https://github.com/Vasar007/ProjectV/pull/444), [PR 445](https://github.com/Vasar007/ProjectV/pull/445), [PR 448](https://github.com/Vasar007/ProjectV/pull/448), [PR 457](https://github.com/Vasar007/ProjectV/pull/457) |

### Tests and coverage

The Windows Release run excluded tests that need Docker. The Linux integration job ran PostgreSQL.
The coverage comparison combined line hits from 16 test assemblies across 23 production assemblies.
The application changed between measurements, so the two totals have different denominators.

| Scope | Original | Combined fixes |
| --- | ---: | ---: |
| Main cases passed without Docker | 196 | 322 |
| Executable lines reached | 2,465 of 5,526 | 3,557 of 5,667 |
| Shell lines reached | 21 of 63 | 60 of 63 |

### Follow-up on test setup

A second pass separated the clients and test configuration from the action and assertions.
It covered [files and storage](https://github.com/Vasar007/ProjectV/issues/463), [HTTP and Drive](https://github.com/Vasar007/ProjectV/issues/461), [Telegram](https://github.com/Vasar007/ProjectV/issues/460), [providers](https://github.com/Vasar007/ProjectV/issues/458), [the gateway](https://github.com/Vasar007/ProjectV/issues/459) and [the pipeline](https://github.com/Vasar007/ProjectV/issues/462).
All 13 merges passed Windows, Linux and CodeQL. The [last merge](https://github.com/Vasar007/ProjectV/pull/476) preserved all 335 discovered names across C# and F#.
Of these cases, 322 ran locally and 13 required the database. The separate desktop and F# runs repeated 56 and nine cases.

[PR 479](https://github.com/Vasar007/ProjectV/pull/479) switched the console to the existing Acolyte exit codes at [06a7dc6e](https://github.com/Vasar007/ProjectV/commit/06a7dc6e9ae20c823b09812f9073c47184734960).
Success still returns zero. Failure still returns minus one.

### Stable packages in ProjectV 0.9.8

The [December 15 trial](https://github.com/Vasar007/ProjectV/wiki/Bug-Hunting-Service-Contracts#price-experiment) used local candidates.
On December 18, the team restored all four signed packages from nuget.org into empty caches.
[PR 482](https://github.com/Vasar007/ProjectV/pull/482) integrated Acolyte.NET 3.0.0.
[PR 483](https://github.com/Vasar007/ProjectV/pull/483) integrated SteamWebApiLib 2.0.0.

Both Release builds, the format checks and the dependency audits passed.
The main solution passed 331 tests without Docker. The desktop selection passed 56 tests. A separate F# run passed nine.
These selections overlap. The 35 Steam cases and 40 extra price cases all passed in an isolated run.

The [0.9.8 release](https://github.com/Vasar007/ProjectV/releases/tag/v0.9.8) includes both dependencies.
The SDK handles catalog pages and prices. ProjectV selects games, builds the local index and applies the rating rules.

### Open work

[Issue 8](https://github.com/Vasar007/ProjectV/issues/8) covers deployment of the services after a successful build. CI already tests the code on Windows and Linux.
[issue 55](https://github.com/Vasar007/ProjectV/issues/55) covers host profiling. The local search timings do not establish idle CPU usage for a running host.
[issue 345](https://github.com/Vasar007/ProjectV/issues/345) concerns direct callers of the input manager. The shell already supplies its handler before that path runs.
