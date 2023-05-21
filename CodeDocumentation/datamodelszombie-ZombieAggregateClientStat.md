# ZombieAggregateClientStat `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Zombie
  Data.Models.Zombie.ZombieAggregateClientStat[[ZombieAggregateClientStat]]
  Data.Models.Zombie.ZombieClientStat[[ZombieClientStat]]
  class Data.Models.Zombie.ZombieClientStat abstractStyle;
  end
Data.Models.Zombie.ZombieClientStat --> Data.Models.Zombie.ZombieAggregateClientStat
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `double` | [`AlivePercentage`](#alivepercentage) | `get, set` |
| `double` | [`AverageDowns`](#averagedowns) | `get, set` |
| `double` | [`AverageKillsPerDown`](#averagekillsperdown) | `get, set` |
| `double` | [`AverageMelees`](#averagemelees) | `get, set` |
| `double` | [`AveragePoints`](#averagepoints) | `get, set` |
| `double` | [`AverageRevives`](#averagerevives) | `get, set` |
| `double` | [`AverageRoundReached`](#averageroundreached) | `get, set` |
| `double` | [`HeadshotPercentage`](#headshotpercentage) | `get, set` |
| `int` | [`HighestRound`](#highestround) | `get, set` |
| `int` | [`TotalMatchesCompleted`](#totalmatchescompleted) | `get, set` |
| `int` | [`TotalMatchesPlayed`](#totalmatchesplayed) | `get, set` |
| `int` | [`TotalRoundsPlayed`](#totalroundsplayed) | `get, set` |

## Details
### Inheritance
 - [
`ZombieClientStat`
](./datamodelszombie-ZombieClientStat)

### Constructors
#### ZombieAggregateClientStat
```csharp
public ZombieAggregateClientStat()
```

### Properties
#### AverageKillsPerDown
```csharp
public double AverageKillsPerDown { get; set; }
```

#### AverageDowns
```csharp
public double AverageDowns { get; set; }
```

#### AverageRevives
```csharp
public double AverageRevives { get; set; }
```

#### HeadshotPercentage
```csharp
public double HeadshotPercentage { get; set; }
```

#### AlivePercentage
```csharp
public double AlivePercentage { get; set; }
```

#### AverageMelees
```csharp
public double AverageMelees { get; set; }
```

#### AverageRoundReached
```csharp
public double AverageRoundReached { get; set; }
```

#### AveragePoints
```csharp
public double AveragePoints { get; set; }
```

#### HighestRound
```csharp
public int HighestRound { get; set; }
```

#### TotalRoundsPlayed
```csharp
public int TotalRoundsPlayed { get; set; }
```

#### TotalMatchesPlayed
```csharp
public int TotalMatchesPlayed { get; set; }
```

#### TotalMatchesCompleted
```csharp
public int TotalMatchesCompleted { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
