# EFHitLocationCount `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Client.Stats
  Data.Models.Client.Stats.EFHitLocationCount[[EFHitLocationCount]]
  end
  subgraph Data.Models
  Data.Models.SharedEntity[[SharedEntity]]
  end
Data.Models.SharedEntity --> Data.Models.Client.Stats.EFHitLocationCount
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFClient`](./datamodelsclient-EFClient) | [`Client`](#client) | `get, set` |
| `int` | [`EFClientStatisticsClientId`](#efclientstatisticsclientid) | `get, set` |
| `long` | [`EFClientStatisticsServerId`](#efclientstatisticsserverid) | `get, set` |
| `int` | [`HitCount`](#hitcount) | `get, set` |
| `int` | [`HitLocationCountId`](#hitlocationcountid) | `get, set` |
| `float` | [`HitOffsetAverage`](#hitoffsetaverage) | `get, set` |
| `int` | [`Location`](#location) | `get, set` |
| `float` | [`MaxAngleDistance`](#maxangledistance) | `get, set` |
| [`EFServer`](./datamodelsserver-EFServer) | [`Server`](#server) | `get, set` |

## Details
### Inheritance
 - [
`SharedEntity`
](./datamodels-SharedEntity)

### Constructors
#### EFHitLocationCount
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/Game/GameScript/Zombie/PlayerKilledGameEvent.cs#L5)
```csharp
public EFHitLocationCount()
```

### Properties
#### HitLocationCountId
```csharp
public int HitLocationCountId { get; set; }
```

#### Location
```csharp
public int Location { get; set; }
```

#### HitCount
```csharp
public int HitCount { get; set; }
```

#### HitOffsetAverage
```csharp
public float HitOffsetAverage { get; set; }
```

#### MaxAngleDistance
```csharp
public float MaxAngleDistance { get; set; }
```

#### EFClientStatisticsClientId
```csharp
public int EFClientStatisticsClientId { get; set; }
```

#### Client
```csharp
public EFClient Client { get; set; }
```

#### EFClientStatisticsServerId
```csharp
public long EFClientStatisticsServerId { get; set; }
```

#### Server
```csharp
public EFServer Server { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
