# ZombieRoundClientStat `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Zombie
  Data.Models.Zombie.ZombieRoundClientStat[[ZombieRoundClientStat]]
  Data.Models.Zombie.ZombieClientStat[[ZombieClientStat]]
  class Data.Models.Zombie.ZombieClientStat abstractStyle;
  end
Data.Models.Zombie.ZombieClientStat --> Data.Models.Zombie.ZombieRoundClientStat
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Nullable`&lt;`TimeSpan`&gt; | [`Duration`](#duration) | `get, set` |
| `Nullable`&lt;`DateTimeOffset`&gt; | [`EndTime`](#endtime) | `get, set` |
| `int` | [`Points`](#points) | `get, set` |
| `int` | [`RoundNumber`](#roundnumber) | `get, set` |
| `DateTimeOffset` | [`StartTime`](#starttime) | `get, set` |
| `Nullable`&lt;`TimeSpan`&gt; | [`TimeAlive`](#timealive) | `get, set` |

## Details
### Inheritance
 - [
`ZombieClientStat`
](./datamodelszombie-ZombieClientStat)

### Constructors
#### ZombieRoundClientStat
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/FindPlayerCommand.cs#L17)
```csharp
public ZombieRoundClientStat()
```

### Properties
#### StartTime
```csharp
public DateTimeOffset StartTime { get; set; }
```

#### EndTime
```csharp
public Nullable<DateTimeOffset> EndTime { get; set; }
```

#### Duration
```csharp
public Nullable<TimeSpan> Duration { get; set; }
```

#### TimeAlive
```csharp
public Nullable<TimeSpan> TimeAlive { get; set; }
```

#### RoundNumber
```csharp
public int RoundNumber { get; set; }
```

#### Points
```csharp
public int Points { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
