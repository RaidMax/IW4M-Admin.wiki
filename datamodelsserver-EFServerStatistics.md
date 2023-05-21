# EFServerStatistics `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Server
  Data.Models.Server.EFServerStatistics[[EFServerStatistics]]
  end
  subgraph Data.Models
  Data.Models.SharedEntity[[SharedEntity]]
  end
Data.Models.SharedEntity --> Data.Models.Server.EFServerStatistics
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFServer`](./datamodelsserver-EFServer) | [`Server`](#server) | `get, set` |
| `long` | [`ServerId`](#serverid) | `get, set` |
| `int` | [`StatisticId`](#statisticid) | `get, set` |
| `long` | [`TotalKills`](#totalkills) | `get, set` |
| `long` | [`TotalPlayTime`](#totalplaytime) | `get, set` |

## Details
### Inheritance
 - [
`SharedEntity`
](./datamodels-SharedEntity)

### Constructors
#### EFServerStatistics
```csharp
public EFServerStatistics()
```

### Properties
#### StatisticId
```csharp
public int StatisticId { get; set; }
```

#### ServerId
```csharp
public long ServerId { get; set; }
```

#### Server
```csharp
public virtual EFServer Server { get; set; }
```

#### TotalKills
```csharp
public long TotalKills { get; set; }
```

#### TotalPlayTime
```csharp
public long TotalPlayTime { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
