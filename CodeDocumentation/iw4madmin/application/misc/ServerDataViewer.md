# ServerDataViewer `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Misc
  IW4MAdmin.Application.Misc.ServerDataViewer[[ServerDataViewer]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IServerDataViewer[[IServerDataViewer]]
  class SharedLibraryCore.Interfaces.IServerDataViewer interfaceStyle;
  end
SharedLibraryCore.Interfaces.IServerDataViewer --> IW4MAdmin.Application.Misc.ServerDataViewer
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;(`int` Item1, `int` Item2)&gt; | [`ClientCountsAsync`](#clientcountsasync)(`Nullable`&lt;`TimeSpan`&gt; overPeriod, `Nullable`&lt;`Game`&gt; gameCode, `CancellationToken` token) |
| `Task`&lt;`IEnumerable`&lt;[`ClientHistoryInfo`](../../../sharedlibrarycore/dtos/ClientHistoryInfo.md)&gt;&gt; | [`ClientHistoryAsync`](#clienthistoryasync)(`Nullable`&lt;`TimeSpan`&gt; overPeriod, `CancellationToken` token) |
| `Task`&lt;(`Nullable`&lt;`int`&gt; Item1, `Nullable`&lt;`DateTime`&gt; Item2)&gt; | [`MaxConcurrentClientsAsync`](#maxconcurrentclientsasync)(`Nullable`&lt;`long`&gt; serverId, `Nullable`&lt;`Game`&gt; gameCode, `Nullable`&lt;`TimeSpan`&gt; overPeriod, `CancellationToken` token) |
| `Task`&lt;`int`&gt; | [`RankedClientsCountAsync`](#rankedclientscountasync)(`Nullable`&lt;`long`&gt; serverId, `CancellationToken` token) |

## Details
### Inheritance
 - [
`IServerDataViewer`
](../../../sharedlibrarycore/interfaces/IServerDataViewer.md)

### Constructors
#### ServerDataViewer
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/ServerDataViewer.cs#L29)
```csharp
public ServerDataViewer(ILogger<ServerDataViewer> logger, IDataValueCache<EFServerSnapshot, (Nullable<int> Item1, Nullable<DateTime> Item2)> snapshotCache, IDataValueCache<EFClient, (int Item1, int Item2)> serverStatsCache, IDataValueCache<EFServerSnapshot, List<ClientHistoryInfo>> clientHistoryCache, IDataValueCache<EFClientRankingHistory, int> rankedClientsCache)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`ServerDataViewer`](iw4madmin/application/misc/ServerDataViewer.md)&gt; | logger |   |
| `IDataValueCache`&lt;[`EFServerSnapshot`](../../../data/models/server/EFServerSnapshot.md), (`Nullable`&lt;`int`&gt; Item1, `Nullable`&lt;`DateTime`&gt; Item2)&gt; | snapshotCache |   |
| `IDataValueCache`&lt;[`EFClient`](../../../data/models/client/EFClient.md), (`int` Item1, `int` Item2)&gt; | serverStatsCache |   |
| `IDataValueCache`&lt;[`EFServerSnapshot`](../../../data/models/server/EFServerSnapshot.md), `List`&lt;[`ClientHistoryInfo`](../../../sharedlibrarycore/dtos/ClientHistoryInfo.md)&gt;&gt; | clientHistoryCache |   |
| [`IDataValueCache`](../../../data/abstractions/IDataValueCacheTT.md)&lt;[`EFClientRankingHistory`](../../../data/models/client/stats/EFClientRankingHistory.md), `int`&gt; | rankedClientsCache |   |

### Methods
#### MaxConcurrentClientsAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFPenalty.cs#L31)
```csharp
public virtual async Task<(Nullable<int> Item1, Nullable<DateTime> Item2)> MaxConcurrentClientsAsync(Nullable<long> serverId, Nullable<Game> gameCode, Nullable<TimeSpan> overPeriod, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Nullable`&lt;`long`&gt; | serverId |   |
| `Nullable`&lt;`Game`&gt; | gameCode |   |
| `Nullable`&lt;`TimeSpan`&gt; | overPeriod |   |
| `CancellationToken` | token |   |

#### ClientCountsAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFPenalty.cs#L33)
```csharp
public virtual async Task<(int Item1, int Item2)> ClientCountsAsync(Nullable<TimeSpan> overPeriod, Nullable<Game> gameCode, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Nullable`&lt;`TimeSpan`&gt; | overPeriod |   |
| `Nullable`&lt;`Game`&gt; | gameCode |   |
| `CancellationToken` | token |   |

#### ClientHistoryAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFPenalty.cs#L33)
```csharp
public virtual async Task<IEnumerable<ClientHistoryInfo>> ClientHistoryAsync(Nullable<TimeSpan> overPeriod, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Nullable`&lt;`TimeSpan`&gt; | overPeriod |   |
| `CancellationToken` | token |   |

#### RankedClientsCountAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFPenalty.cs#L35)
```csharp
public virtual async Task<int> RankedClientsCountAsync(Nullable<long> serverId, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Nullable`&lt;`long`&gt; | serverId |   |
| `CancellationToken` | token |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
