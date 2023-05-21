# ZombieClientStat `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Zombie
  Data.Models.Zombie.ZombieClientStat[[ZombieClientStat]]
  class Data.Models.Zombie.ZombieClientStat abstractStyle;
  end
  subgraph Data.Models
  Data.Models.DatedRecord[[DatedRecord]]
  end
Data.Models.DatedRecord --> Data.Models.Zombie.ZombieClientStat
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFClient`](./datamodelsclient-EFClient) | [`Client`](#client) | `get, set` |
| `int` | [`ClientId`](#clientid) | `get, set` |
| `long` | [`DamageDealt`](#damagedealt) | `get, set` |
| `int` | [`DamageReceived`](#damagereceived) | `get, set` |
| `int` | [`Deaths`](#deaths) | `get, set` |
| `int` | [`Downs`](#downs) | `get, set` |
| `int` | [`Headshots`](#headshots) | `get, set` |
| `int` | [`Kills`](#kills) | `get, set` |
| [`ZombieMatch`](./datamodelszombie-ZombieMatch) | [`Match`](#match) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`MatchId`](#matchid) | `get, set` |
| `int` | [`Melees`](#melees) | `get, set` |
| `int` | [`PerksConsumed`](#perksconsumed) | `get, set` |
| `long` | [`PointsEarned`](#pointsearned) | `get, set` |
| `long` | [`PointsSpent`](#pointsspent) | `get, set` |
| `int` | [`PowerupsGrabbed`](#powerupsgrabbed) | `get, set` |
| `int` | [`Revives`](#revives) | `get, set` |
| `long` | [`ZombieClientStatId`](#zombieclientstatid) | `get, set` |

## Details
### Inheritance
 - [
`DatedRecord`
](./datamodels-DatedRecord)

### Constructors
#### ZombieClientStat
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/BaseEventParser.cs#L236)
```csharp
protected ZombieClientStat()
```

### Properties
#### ZombieClientStatId
```csharp
public long ZombieClientStatId { get; set; }
```

#### MatchId
```csharp
public Nullable<int> MatchId { get; set; }
```

#### Match
```csharp
public virtual ZombieMatch Match { get; set; }
```

#### ClientId
```csharp
public int ClientId { get; set; }
```

#### Client
```csharp
public virtual EFClient Client { get; set; }
```

#### Kills
```csharp
public int Kills { get; set; }
```

#### Deaths
```csharp
public int Deaths { get; set; }
```

#### DamageDealt
```csharp
public long DamageDealt { get; set; }
```

#### DamageReceived
```csharp
public int DamageReceived { get; set; }
```

#### Headshots
```csharp
public int Headshots { get; set; }
```

#### Melees
```csharp
public int Melees { get; set; }
```

#### Downs
```csharp
public int Downs { get; set; }
```

#### Revives
```csharp
public int Revives { get; set; }
```

#### PointsEarned
```csharp
public long PointsEarned { get; set; }
```

#### PointsSpent
```csharp
public long PointsSpent { get; set; }
```

#### PerksConsumed
```csharp
public int PerksConsumed { get; set; }
```

#### PowerupsGrabbed
```csharp
public int PowerupsGrabbed { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
