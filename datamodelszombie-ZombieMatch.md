# ZombieMatch `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Zombie
  Data.Models.Zombie.ZombieMatch[[ZombieMatch]]
  end
  subgraph Data.Models
  Data.Models.DatedRecord[[DatedRecord]]
  end
Data.Models.DatedRecord --> Data.Models.Zombie.ZombieMatch
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`ClientsCompleted`](#clientscompleted) | `get, set` |
| [`EFMap`](./datamodelsclientstatsreference-EFMap) | [`Map`](#map) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`MapId`](#mapid) | `get, set` |
| `Nullable`&lt;`DateTimeOffset`&gt; | [`MatchEndDate`](#matchenddate) | `get, set` |
| `DateTimeOffset` | [`MatchStartDate`](#matchstartdate) | `get, set` |
| [`EFServer`](./datamodelsserver-EFServer) | [`Server`](#server) | `get, set` |
| `Nullable`&lt;`long`&gt; | [`ServerId`](#serverid) | `get, set` |
| `int` | [`ZombieMatchId`](#zombiematchid) | `get, set` |

## Details
### Inheritance
 - [
`DatedRecord`
](./datamodels-DatedRecord)

### Constructors
#### ZombieMatch
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L26)
```csharp
public ZombieMatch()
```

### Properties
#### ZombieMatchId
```csharp
public int ZombieMatchId { get; set; }
```

#### MapId
```csharp
public Nullable<int> MapId { get; set; }
```

#### Map
```csharp
public virtual EFMap Map { get; set; }
```

#### ServerId
```csharp
public Nullable<long> ServerId { get; set; }
```

#### Server
```csharp
public virtual EFServer Server { get; set; }
```

#### ClientsCompleted
```csharp
public int ClientsCompleted { get; set; }
```

#### MatchStartDate
```csharp
public DateTimeOffset MatchStartDate { get; set; }
```

#### MatchEndDate
```csharp
public Nullable<DateTimeOffset> MatchEndDate { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
