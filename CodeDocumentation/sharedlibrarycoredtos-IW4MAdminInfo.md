# IW4MAdminInfo `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos
  SharedLibraryCore.Dtos.IW4MAdminInfo[[IW4MAdminInfo]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Game``[]` | [`ActiveServerGames`](#activeservergames)<br>collection of unique game names being monitored | `get, set` |
| `Nullable`&lt;`Game`&gt; | [`Game`](#game)<br>specifies the game name filter | `get, set` |
| `int` | [`MaxConcurrentClients`](#maxconcurrentclients) | `get, set` |
| `DateTime` | [`MaxConcurrentClientsTime`](#maxconcurrentclientstime) | `get, set` |
| `int` | [`RecentClientCount`](#recentclientcount) | `get, set` |
| `int` | [`TotalAvailableClientSlots`](#totalavailableclientslots) | `get, set` |
| `int` | [`TotalClientCount`](#totalclientcount) | `get, set` |
| `int` | [`TotalOccupiedClientSlots`](#totaloccupiedclientslots) | `get, set` |

## Details
### Constructors
#### IW4MAdminInfo
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/MasterCommunication.cs#L140)
```csharp
public IW4MAdminInfo()
```

### Properties
#### TotalClientCount
```csharp
public int TotalClientCount { get; set; }
```

#### RecentClientCount
```csharp
public int RecentClientCount { get; set; }
```

#### TotalOccupiedClientSlots
```csharp
public int TotalOccupiedClientSlots { get; set; }
```

#### TotalAvailableClientSlots
```csharp
public int TotalAvailableClientSlots { get; set; }
```

#### MaxConcurrentClients
```csharp
public int MaxConcurrentClients { get; set; }
```

#### MaxConcurrentClientsTime
```csharp
public DateTime MaxConcurrentClientsTime { get; set; }
```

#### Game
```csharp
public Nullable<Game> Game { get; set; }
```
##### Summary
specifies the game name filter

#### ActiveServerGames
```csharp
public Game ActiveServerGames { get; set; }
```
##### Summary
collection of unique game names being monitored

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
