# Service contracts that a successful build missed

In the failing case, a second login left the user linked to an old refresh token.
On a computer with a different number format, a movie with 9,876 votes failed to load.
Both failures depended on the caller and the data.

- [Source](#source) links the tests to the service code.
- [Point table](#point-table) identifies the observable failures and the fixes.
- [Price experiment](#price-experiment) separates a local trial from the published dependency.
- [Test setup](#test-setup) explains what stays visible in a test.
- [Limits](#limits) separates the trial from the tests of the released packages.
- [Stable packages](#stable-packages) records the results with the signed NuGet packages.

## Source

The December 15, 2026 review followed each call from the shell or service to its result.
The [session tests](https://github.com/Vasar007/ProjectV/blob/06a7dc6e9ae20c823b09812f9073c47184734960/Sources/Tests/ProjectV.CommunicationWebService.Tests/Scenarios/Authentication/RefreshSessionTests.cs) exercise the web application.
The [OMDb mapper](https://github.com/Vasar007/ProjectV/blob/06a7dc6e9ae20c823b09812f9073c47184734960/Sources/Libraries/ExternalServices/ProjectV.OmdbService/Mappers/DataMapperOmdbMovie.cs) converts provider text into a movie.

## Point table

| Point | Verdict | Place or reason |
| --- | --- | --- |
| Second login | Fixed | The store found the new token by ID but missed it by user. [PR 447](https://github.com/Vasar007/ProjectV/pull/447) keeps replacement, expiry and logout in the same session. |
| Late logout | Fixed | Logging out of an older session must leave the later login active. The tests also use two users. |
| OMDb votes | Fixed | The value `9,876` failed under German, French and Russian cultures. [PR 440](https://github.com/Vasar007/ProjectV/pull/440) also covers unavailable fields. |
| Failed login before a retry | Fixed | [PR 451](https://github.com/Vasar007/ProjectV/pull/451) stops the retry after failed authentication. The gateway tests inspect the next request after success. |
| Regional CSV files | Fixed | [PR 445](https://github.com/Vasar007/ProjectV/pull/445) and [PR 455](https://github.com/Vasar007/ProjectV/pull/455) cover regional separators, embedded quotes and scores. |
| Matching order of providers | No change | The output contract sorts by rating. It makes no promise about provider order. |

## Price experiment

A paid game with a final amount of zero can represent a full discount.
An absent amount gives the application no price to display.
The [Steam adapter](https://github.com/Vasar007/ProjectV/blob/06a7dc6e9ae20c823b09812f9073c47184734960/Sources/Libraries/ExternalServices/ProjectV.SteamService/SteamApiClient.cs) at [06a7dc6e](https://github.com/Vasar007/ProjectV/commit/06a7dc6e9ae20c823b09812f9073c47184734960) selects a culture for the SDK call.
That protects some prices but cannot recover a cent that the SDK already converted incorrectly.

A local HTTP server returned eight offers in each of five caller cultures.
The inputs covered 0, 1, 9, 10, 99 and 1,425 cents, an absent numeric field and an explicit null.
The offer with an absent field retained its formatted price.

| ProjectV trial | Cases passed | What the run exercised |
| --- | ---: | --- |
| Published SteamWebApiLib 1.1.0 | 25 of 40 | One and nine cents became ten and ninety. An absent amount produced a game. |
| SteamWebApiLib 2.0.0-rc.2 | 40 of 40 | The original adapter needed two null guards to compile. It still set the culture. |
| Both local package candidates | 40 of 40 | The simplified adapter used the SDK directly without changing the culture. |

The five caller cultures were invariant, US English, German, French and Russian.
The first two trials cannot establish how the SDK behaves under each culture, because the adapter selected one culture internally.

## Test setup

The [gateway fixture](https://github.com/Vasar007/ProjectV/blob/06a7dc6e9ae20c823b09812f9073c47184734960/Sources/Tests/ProjectV.CommunicationWebService.Tests/Scenarios/Infrastructure/JobScenarioBaseTest.cs) owns the host, client and service configuration.
A test supplies the relevant responses, calls the client and compares the recorded requests with independent expectations.
One deliberate fault sent the wrong bearer token. A second sent the right request to the wrong service. Different assertions caught the two faults.

## Limits

The joint trial used Acolyte.NET 3.0.0-rc.1 and SteamWebApiLib 2.0.0-rc.2.
It passed 331 main tests without Docker, 56 desktop tests and a separate run of nine F# cases.
These sets overlap. The trial used no live provider and did not publish or install a stable release.

## Stable packages

The [published dependency versions](https://github.com/Vasar007/ProjectV/blob/v0.9.8/Sources/Directory.Packages.props) passed all 40 price cases in five caller cultures.
The [adapter](https://github.com/Vasar007/ProjectV/blob/v0.9.8/Sources/Libraries/ExternalServices/ProjectV.SteamService/SteamApiClient.cs) calls the SDK without switching cultures.
The test still uses local responses. It establishes how the client handles these inputs. It cannot establish how often Steam sends them.

[PR 482](https://github.com/Vasar007/ProjectV/pull/482) and [PR 483](https://github.com/Vasar007/ProjectV/pull/483) closed the two package updates.
See the [run report](https://github.com/Vasar007/ProjectV/wiki/Performance-Optimization-and-Bug-Hunting-Run-Report#stable-packages-in-projectv-098) for the combined results.
