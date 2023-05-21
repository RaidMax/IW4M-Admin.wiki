# EFClientStatistics `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Client.Stats
  Data.Models.Client.Stats.EFClientStatistics[[EFClientStatistics]]
  end
  subgraph Data.Models
  Data.Models.SharedEntity[[SharedEntity]]
  end
Data.Models.SharedEntity --> Data.Models.Client.Stats.EFClientStatistics
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `float` | [`AverageHitOffset`](#averagehitoffset) | `get` |
| `double` | [`AverageSnapValue`](#averagesnapvalue) | `get, set` |
| [`EFClient`](./datamodelsclient-EFClient) | [`Client`](#client) | `get, set` |
| `int` | [`ClientId`](#clientid) | `get, set` |
| `int` | [`DeathStreak`](#deathstreak) | `get, set` |
| `int` | [`Deaths`](#deaths) | `get, set` |
| `double` | [`EloRating`](#elorating) | `get, set` |
| `ICollection`&lt;[`EFHitLocationCount`](./datamodelsclientstats-EFHitLocationCount)&gt; | [`HitLocations`](#hitlocations) | `get, set` |
| `double` | [`KDR`](#kdr) | `get` |
| `int` | [`KillStreak`](#killstreak) | `get, set` |
| `int` | [`Kills`](#kills) | `get, set` |
| `DateTime` | [`LastActive`](#lastactive) | `get, set` |
| `int` | [`LastScore`](#lastscore) | `get, set` |
| `DateTime` | [`LastStatCalculation`](#laststatcalculation) | `get, set` |
| `DateTime` | [`LastStatHistoryUpdate`](#laststathistoryupdate) | `get, set` |
| [`MatchData`](./datamodelsclientstats-MatchData) | [`MatchData`](#matchdata) | `get` |
| `double` | [`MaxSessionStrain`](#maxsessionstrain) | `get, set` |
| `double` | [`MaxStrain`](#maxstrain) | `get, set` |
| `double` | [`Performance`](#performance) | `get` |
| `SemaphoreSlim` | [`ProcessingHit`](#processinghit) | `get` |
| `double` | [`RollingWeightedKDR`](#rollingweightedkdr) | `get, set` |
| `int` | [`RoundScore`](#roundscore) | `get` |
| `double` | [`SPM`](#spm) | `get, set` |
| [`EFServer`](./datamodelsserver-EFServer) | [`Server`](#server) | `get, set` |
| `long` | [`ServerId`](#serverid) | `get, set` |
| `int` | [`SessionDeaths`](#sessiondeaths) | `get, set` |
| `int` | [`SessionKills`](#sessionkills) | `get, set` |
| `double` | [`SessionSPM`](#sessionspm) | `get, set` |
| `int` | [`SessionScore`](#sessionscore) | `get, set` |
| `double` | [`Skill`](#skill) | `get, set` |
| `int` | [`SnapHitCount`](#snaphitcount) | `get, set` |
| `int` | [`Team`](#team) | `get, set` |
| `int` | [`TimePlayed`](#timeplayed) | `get, set` |
| `Nullable`&lt;`DateTime`&gt; | [`UpdatedAt`](#updatedat) | `get, set` |
| `double` | [`ZScore`](#zscore) | `get, set` |

### Methods
#### Protected  methods
| Returns | Name |
| --- | --- |
| `void` | [`Finalize`](#finalize)() |

#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`StartNewSession`](#startnewsession)() |

## Details
### Inheritance
 - [
`SharedEntity`
](./datamodels-SharedEntity)

### Constructors
#### EFClientStatistics
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/Management/ClientPenaltyEvent.cs#L9)
```csharp
public EFClientStatistics()
```

### Methods
#### Finalize
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/Management/ClientPenaltyEvent.cs#L9)
```csharp
protected override void Finalize()
```

#### StartNewSession
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/Game/ClientGameEvent.cs#L7)
```csharp
public void StartNewSession()
```

### Properties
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
public long ServerId { get; set; }
```

#### Server
```csharp
public virtual EFServer Server { get; set; }
```

#### Kills
```csharp
public int Kills { get; set; }
```

#### Deaths
```csharp
public int Deaths { get; set; }
```

#### EloRating
```csharp
public double EloRating { get; set; }
```

#### ZScore
```csharp
public double ZScore { get; set; }
```

#### UpdatedAt
```csharp
public Nullable<DateTime> UpdatedAt { get; set; }
```

#### HitLocations
```csharp
public virtual ICollection<EFHitLocationCount> HitLocations { get; set; }
```

#### RollingWeightedKDR
```csharp
public double RollingWeightedKDR { get; set; }
```

#### AverageSnapValue
```csharp
public double AverageSnapValue { get; set; }
```

#### SnapHitCount
```csharp
public int SnapHitCount { get; set; }
```

#### Performance
```csharp
public double Performance { get; }
```

#### KDR
```csharp
public double KDR { get; }
```

#### SPM
```csharp
public double SPM { get; set; }
```

#### Skill
```csharp
public double Skill { get; set; }
```

#### TimePlayed
```csharp
public int TimePlayed { get; set; }
```

#### MaxStrain
```csharp
public double MaxStrain { get; set; }
```

#### AverageHitOffset
```csharp
public float AverageHitOffset { get; }
```

#### SessionKills
```csharp
public int SessionKills { get; set; }
```

#### SessionDeaths
```csharp
public int SessionDeaths { get; set; }
```

#### KillStreak
```csharp
public int KillStreak { get; set; }
```

#### DeathStreak
```csharp
public int DeathStreak { get; set; }
```

#### LastStatCalculation
```csharp
public DateTime LastStatCalculation { get; set; }
```

#### LastScore
```csharp
public int LastScore { get; set; }
```

#### LastActive
```csharp
public DateTime LastActive { get; set; }
```

#### MaxSessionStrain
```csharp
public double MaxSessionStrain { get; set; }
```

#### SessionScore
```csharp
public int SessionScore { get; set; }
```

#### RoundScore
```csharp
public int RoundScore { get; }
```

#### Team
```csharp
public int Team { get; set; }
```

#### LastStatHistoryUpdate
```csharp
public DateTime LastStatHistoryUpdate { get; set; }
```

#### SessionSPM
```csharp
public double SessionSPM { get; set; }
```

#### ProcessingHit
```csharp
public SemaphoreSlim ProcessingHit { get; }
```

#### MatchData
```csharp
public MatchData MatchData { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
