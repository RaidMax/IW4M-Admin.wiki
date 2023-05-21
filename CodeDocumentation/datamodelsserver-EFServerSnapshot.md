# EFServerSnapshot `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Server
  Data.Models.Server.EFServerSnapshot[[EFServerSnapshot]]
  end
  subgraph Data.Models
  Data.Models.SharedEntity[[SharedEntity]]
  end
Data.Models.SharedEntity --> Data.Models.Server.EFServerSnapshot
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `DateTime` | [`CapturedAt`](#capturedat) | `get, set` |
| `int` | [`ClientCount`](#clientcount) | `get, set` |
| `Nullable`&lt;`bool`&gt; | [`ConnectionInterrupted`](#connectioninterrupted) | `get, set` |
| [`EFMap`](./datamodelsclientstatsreference-EFMap) | [`Map`](#map) | `get, set` |
| `int` | [`MapId`](#mapid) | `get, set` |
| `int` | [`PeriodBlock`](#periodblock)<br>Specifies at which time block during a period the snapshot occured<br>            | 1:00      | 1:05      | 1:10      |<br>            | 5 minutes | 5 minutes | 5 minutes |<br>            | 0         | 1         | 2         | | `get, set` |
| [`EFServer`](./datamodelsserver-EFServer) | [`Server`](#server) | `get, set` |
| `long` | [`ServerId`](#serverid) | `get, set` |
| `long` | [`ServerSnapshotId`](#serversnapshotid) | `get, set` |

## Details
### Inheritance
 - [
`SharedEntity`
](./datamodels-SharedEntity)

### Constructors
#### EFServerSnapshot
```csharp
public EFServerSnapshot()
```

### Properties
#### ServerSnapshotId
```csharp
public long ServerSnapshotId { get; set; }
```

#### CapturedAt
```csharp
public DateTime CapturedAt { get; set; }
```

#### PeriodBlock
```csharp
public int PeriodBlock { get; set; }
```
##### Summary
Specifies at which time block during a period the snapshot occured
            | 1:00      | 1:05      | 1:10      |
            | 5 minutes | 5 minutes | 5 minutes |
            | 0         | 1         | 2         |

#### ServerId
```csharp
public long ServerId { get; set; }
```

#### Server
```csharp
public EFServer Server { get; set; }
```

#### MapId
```csharp
public int MapId { get; set; }
```

#### Map
```csharp
public EFMap Map { get; set; }
```

#### ClientCount
```csharp
public int ClientCount { get; set; }
```

#### ConnectionInterrupted
```csharp
public Nullable<bool> ConnectionInterrupted { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
