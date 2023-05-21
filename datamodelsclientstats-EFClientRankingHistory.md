# EFClientRankingHistory `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Client.Stats
  Data.Models.Client.Stats.EFClientRankingHistory[[EFClientRankingHistory]]
  end
  subgraph Stats.Models
  Stats.Models.AuditFields[[AuditFields]]
  end
Stats.Models.AuditFields --> Data.Models.Client.Stats.EFClientRankingHistory
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFClient`](./datamodelsclient-EFClient) | [`Client`](#client) | `get, set` |
| `int` | [`ClientId`](#clientid) | `get, set` |
| `long` | [`ClientRankingHistoryId`](#clientrankinghistoryid) | `get, set` |
| `bool` | [`Newest`](#newest) | `get, set` |
| `string` | [`PerformanceBucket`](#performancebucket) | `get, set` |
| `Nullable`&lt;`double`&gt; | [`PerformanceMetric`](#performancemetric) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`Ranking`](#ranking) | `get, set` |
| [`EFServer`](./datamodelsserver-EFServer) | [`Server`](#server) | `get, set` |
| `Nullable`&lt;`long`&gt; | [`ServerId`](#serverid) | `get, set` |
| `Nullable`&lt;`double`&gt; | [`ZScore`](#zscore) | `get, set` |

## Details
### Inheritance
 - [
`AuditFields`
](./statsmodels-AuditFields)

### Constructors
#### EFClientRankingHistory
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/Server/ServerValueSetRequestEvent.cs#L16)
```csharp
public EFClientRankingHistory()
```

### Properties
#### ClientRankingHistoryId
```csharp
public long ClientRankingHistoryId { get; set; }
```

#### ClientId
```csharp
public int ClientId { get; set; }
```

#### Client
```csharp
public virtual EFClient Client { get; set; }
```

#### ServerId
```csharp
public Nullable<long> ServerId { get; set; }
```

#### Server
```csharp
public virtual EFServer Server { get; set; }
```

#### Newest
```csharp
public bool Newest { get; set; }
```

#### Ranking
```csharp
public Nullable<int> Ranking { get; set; }
```

#### ZScore
```csharp
public Nullable<double> ZScore { get; set; }
```

#### PerformanceMetric
```csharp
public Nullable<double> PerformanceMetric { get; set; }
```

#### PerformanceBucket
```csharp
public string PerformanceBucket { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
