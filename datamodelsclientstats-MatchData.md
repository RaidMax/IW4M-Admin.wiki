# MatchData `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Client.Stats
  Data.Models.Client.Stats.MatchData[[MatchData]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`Deaths`](#deaths) | `get, set` |
| `double` | [`Kdr`](#kdr) | `get` |
| `int` | [`Kills`](#kills) | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`StartNewMatch`](#startnewmatch)() |

## Details
### Constructors
#### MatchData
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/Game/GameScriptEvent.cs#L5)
```csharp
public MatchData()
```

### Methods
#### StartNewMatch
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/Stats/EFClientStatistics.cs#L125)
```csharp
public void StartNewMatch()
```

### Properties
#### Kills
```csharp
public int Kills { get; set; }
```

#### Deaths
```csharp
public int Deaths { get; set; }
```

#### Kdr
```csharp
public double Kdr { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
