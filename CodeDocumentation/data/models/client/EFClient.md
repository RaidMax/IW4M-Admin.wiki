# EFClient `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Client
  Data.Models.Client.EFClient[[EFClient]]
  end
  subgraph Data.Models
  Data.Models.SharedEntity[[SharedEntity]]
  end
Data.Models.SharedEntity --> Data.Models.Client.EFClient
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `ICollection`&lt;[`EFPenalty`](../EFPenalty.md)&gt; | [`AdministeredPenalties`](#administeredpenalties) | `get, set` |
| [`EFAliasLink`](../EFAliasLink.md) | [`AliasLink`](#aliaslink) | `get, set` |
| `int` | [`AliasLinkId`](#aliaslinkid) | `get, set` |
| `int` | [`ClientId`](#clientid) | `get, set` |
| `int` | [`Connections`](#connections) | `get, set` |
| [`EFAlias`](../EFAlias.md) | [`CurrentAlias`](#currentalias) | `get, set` |
| `int` | [`CurrentAliasId`](#currentaliasid) | `get, set` |
| `DateTime` | [`FirstConnection`](#firstconnection) | `get, set` |
| `Game` | [`GameName`](#gamename) | `get, set` |
| `DateTime` | [`LastConnection`](#lastconnection) | `get, set` |
| `Permission` | [`Level`](#level) | `get, set` |
| `bool` | [`Masked`](#masked) | `get, set` |
| `ICollection`&lt;[`EFMeta`](../EFMeta.md)&gt; | [`Meta`](#meta) | `get, set` |
| `long` | [`NetworkId`](#networkid) | `get, set` |
| `string` | [`Password`](#password) | `get, set` |
| `string` | [`PasswordSalt`](#passwordsalt) | `get, set` |
| `ICollection`&lt;[`EFPenalty`](../EFPenalty.md)&gt; | [`ReceivedPenalties`](#receivedpenalties) | `get, set` |
| `int` | [`TotalConnectionTime`](#totalconnectiontime) | `get, set` |
| `ICollection`&lt;[`ZombieAggregateClientStat`](../zombie/ZombieAggregateClientStat.md)&gt; | [`ZombieAggregateClientStats`](#zombieaggregateclientstats) | `get, set` |
| `ICollection`&lt;[`ZombieClientStat`](../zombie/ZombieClientStat.md)&gt; | [`ZombieClientStats`](#zombieclientstats) | `get, set` |
| `ICollection`&lt;[`ZombieMatchClientStat`](../zombie/ZombieMatchClientStat.md)&gt; | [`ZombieMatchClientStats`](#zombiematchclientstats) | `get, set` |
| `ICollection`&lt;[`ZombieMatch`](../zombie/ZombieMatch.md)&gt; | [`ZombieMatches`](#zombiematches) | `get, set` |
| `ICollection`&lt;[`ZombieRoundClientStat`](../zombie/ZombieRoundClientStat.md)&gt; | [`ZombieRoundClientStats`](#zombieroundclientstats) | `get, set` |

## Details
### Inheritance
 - [
`SharedEntity`
](../SharedEntity.md)

### Nested types
#### Enums
 - `Permission`

### Constructors
#### EFClient
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Alerts/AlertManager.cs#L27)
```csharp
public EFClient()
```

### Properties
#### ClientId
```csharp
public int ClientId { get; set; }
```

#### NetworkId
```csharp
public long NetworkId { get; set; }
```

#### Connections
```csharp
public int Connections { get; set; }
```

#### TotalConnectionTime
```csharp
public int TotalConnectionTime { get; set; }
```

#### FirstConnection
```csharp
public DateTime FirstConnection { get; set; }
```

#### LastConnection
```csharp
public DateTime LastConnection { get; set; }
```

#### GameName
```csharp
public Game GameName { get; set; }
```

#### Masked
```csharp
public bool Masked { get; set; }
```

#### AliasLinkId
```csharp
public int AliasLinkId { get; set; }
```

#### AliasLink
```csharp
public virtual EFAliasLink AliasLink { get; set; }
```

#### Level
```csharp
public Permission Level { get; set; }
```

#### CurrentAliasId
```csharp
public int CurrentAliasId { get; set; }
```

#### CurrentAlias
```csharp
public virtual EFAlias CurrentAlias { get; set; }
```

#### Password
```csharp
public string Password { get; set; }
```

#### PasswordSalt
```csharp
public string PasswordSalt { get; set; }
```

#### Meta
```csharp
public virtual ICollection<EFMeta> Meta { get; set; }
```

#### ReceivedPenalties
```csharp
public virtual ICollection<EFPenalty> ReceivedPenalties { get; set; }
```

#### AdministeredPenalties
```csharp
public virtual ICollection<EFPenalty> AdministeredPenalties { get; set; }
```

#### ZombieAggregateClientStats
```csharp
public virtual ICollection<ZombieAggregateClientStat> ZombieAggregateClientStats { get; set; }
```

#### ZombieClientStats
```csharp
public virtual ICollection<ZombieClientStat> ZombieClientStats { get; set; }
```

#### ZombieMatches
```csharp
public virtual ICollection<ZombieMatch> ZombieMatches { get; set; }
```

#### ZombieMatchClientStats
```csharp
public virtual ICollection<ZombieMatchClientStat> ZombieMatchClientStats { get; set; }
```

#### ZombieRoundClientStats
```csharp
public virtual ICollection<ZombieRoundClientStat> ZombieRoundClientStats { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
