# IServerDataViewer `Public interface`

## Description
Exposes methods to get analytical data about server(s)

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IServerDataViewer[[IServerDataViewer]]
  class SharedLibraryCore.Interfaces.IServerDataViewer interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;(`int` Item1, `int` Item2)&gt; | [`ClientCountsAsync`](#clientcountsasync)(`Nullable`&lt;`TimeSpan`&gt; overPeriod, `Nullable`&lt;`Game`&gt; gameCode, `CancellationToken` token) |
| `Task`&lt;`IEnumerable`&lt;[`ClientHistoryInfo`](./sharedlibrarycoredtos-ClientHistoryInfo)&gt;&gt; | [`ClientHistoryAsync`](#clienthistoryasync)(`Nullable`&lt;`TimeSpan`&gt; overPeriod, `CancellationToken` token) |
| `Task`&lt;(`Nullable`&lt;`int`&gt; Item1, `Nullable`&lt;`DateTime`&gt; Item2)&gt; | [`MaxConcurrentClientsAsync`](#maxconcurrentclientsasync)(`Nullable`&lt;`long`&gt; serverId, `Nullable`&lt;`Game`&gt; gameCode, `Nullable`&lt;`TimeSpan`&gt; overPeriod, `CancellationToken` token) |
| `Task`&lt;`int`&gt; | [`RankedClientsCountAsync`](#rankedclientscountasync)(`Nullable`&lt;`long`&gt; serverId, `CancellationToken` token) |

## Details
### Summary
Exposes methods to get analytical data about server(s)

### Methods
#### MaxConcurrentClientsAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/API/Master/IMasterApi.cs#L27)
```csharp
public Task<(Nullable<int> Item1, Nullable<DateTime> Item2)> MaxConcurrentClientsAsync(Nullable<long> serverId, Nullable<Game> gameCode, Nullable<TimeSpan> overPeriod, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Nullable`&lt;`long`&gt; | serverId |   |
| `Nullable`&lt;`Game`&gt; | gameCode |   |
| `Nullable`&lt;`TimeSpan`&gt; | overPeriod |   |
| `CancellationToken` | token |   |

#### ClientCountsAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/API/Master/IMasterApi.cs#L31)
```csharp
public Task<(int Item1, int Item2)> ClientCountsAsync(Nullable<TimeSpan> overPeriod, Nullable<Game> gameCode, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Nullable`&lt;`TimeSpan`&gt; | overPeriod |   |
| `Nullable`&lt;`Game`&gt; | gameCode |   |
| `CancellationToken` | token |   |

#### ClientHistoryAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/API/Master/IMasterApi.cs#L31)
```csharp
public Task<IEnumerable<ClientHistoryInfo>> ClientHistoryAsync(Nullable<TimeSpan> overPeriod, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Nullable`&lt;`TimeSpan`&gt; | overPeriod |   |
| `CancellationToken` | token |   |

#### RankedClientsCountAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/EFClient.cs#L66)
```csharp
public Task<int> RankedClientsCountAsync(Nullable<long> serverId, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Nullable`&lt;`long`&gt; | serverId |   |
| `CancellationToken` | token |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
