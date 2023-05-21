# EFClientKill `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Client
  Data.Models.Client.EFClientKill[[EFClientKill]]
  end
  subgraph Data.Models
  Data.Models.SharedEntity[[SharedEntity]]
  end
Data.Models.SharedEntity --> Data.Models.Client.EFClientKill
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `float` | [`AdsPercent`](#adspercent) | `get, set` |
| `List`&lt;[`Vector3`](./datamodels-Vector3)&gt; | [`AnglesList`](#angleslist) | `get, set` |
| [`EFClient`](./datamodelsclient-EFClient) | [`Attacker`](#attacker) | `get, set` |
| `int` | [`AttackerId`](#attackerid) | `get, set` |
| `int` | [`Damage`](#damage) | `get, set` |
| [`Vector3`](./datamodels-Vector3) | [`DeathOrigin`](#deathorigin) | `get, set` |
| `int` | [`DeathType`](#deathtype) | `get, set` |
| `double` | [`Distance`](#distance) | `get` |
| `double` | [`Fraction`](#fraction) | `get, set` |
| `int` | [`GameName`](#gamename) | `get, set` |
| `int` | [`HitLoc`](#hitloc) | `get, set` |
| `bool` | [`IsAlive`](#isalive)<br>Indicates if the attacker was alive after last captured angle | `get, set` |
| `bool` | [`IsKill`](#iskill) | `get, set` |
| `bool` | [`IsKillstreakKill`](#iskillstreakkill) | `get, set` |
| `long` | [`KillId`](#killid) | `get, set` |
| [`Vector3`](./datamodels-Vector3) | [`KillOrigin`](#killorigin) | `get, set` |
| `int` | [`Map`](#map) | `get, set` |
| [`EFServer`](./datamodelsserver-EFServer) | [`Server`](#server) | `get, set` |
| `long` | [`ServerId`](#serverid) | `get, set` |
| `long` | [`TimeOffset`](#timeoffset) | `get, set` |
| `long` | [`TimeSinceLastAttack`](#timesincelastattack)<br>Specifies the last time the attack button was detected as pressed | `get, set` |
| [`EFClient`](./datamodelsclient-EFClient) | [`Victim`](#victim) | `get, set` |
| `int` | [`VictimId`](#victimid) | `get, set` |
| [`Vector3`](./datamodels-Vector3) | [`ViewAngles`](#viewangles) | `get, set` |
| `double` | [`VisibilityPercentage`](#visibilitypercentage) | `get, set` |
| `int` | [`Weapon`](#weapon) | `get, set` |
| `string` | [`WeaponReference`](#weaponreference) | `get, set` |
| `DateTime` | [`When`](#when) | `get, set` |

## Details
### Inheritance
 - [
`SharedEntity`
](./datamodels-SharedEntity)

### Constructors
#### EFClientKill
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/BuildNumberJsonConverter.cs#L23)
```csharp
public EFClientKill()
```

### Properties
#### KillId
```csharp
public long KillId { get; set; }
```

#### VictimId
```csharp
public int VictimId { get; set; }
```

#### Victim
```csharp
public virtual EFClient Victim { get; set; }
```

#### AttackerId
```csharp
public int AttackerId { get; set; }
```

#### Attacker
```csharp
public virtual EFClient Attacker { get; set; }
```

#### ServerId
```csharp
public long ServerId { get; set; }
```

#### Server
```csharp
public virtual EFServer Server { get; set; }
```

#### HitLoc
```csharp
public int HitLoc { get; set; }
```

#### DeathType
```csharp
public int DeathType { get; set; }
```

#### Damage
```csharp
public int Damage { get; set; }
```

#### Weapon
```csharp
public int Weapon { get; set; }
```

#### WeaponReference
```csharp
public string WeaponReference { get; set; }
```

#### KillOrigin
```csharp
public Vector3 KillOrigin { get; set; }
```

#### DeathOrigin
```csharp
public Vector3 DeathOrigin { get; set; }
```

#### ViewAngles
```csharp
public Vector3 ViewAngles { get; set; }
```

#### When
```csharp
public DateTime When { get; set; }
```

#### Fraction
```csharp
public double Fraction { get; set; }
```

#### IsKill
```csharp
public bool IsKill { get; set; }
```

#### VisibilityPercentage
```csharp
public double VisibilityPercentage { get; set; }
```

#### Distance
```csharp
public double Distance { get; }
```

#### Map
```csharp
public int Map { get; set; }
```

#### TimeOffset
```csharp
public long TimeOffset { get; set; }
```

#### IsKillstreakKill
```csharp
public bool IsKillstreakKill { get; set; }
```

#### AdsPercent
```csharp
public float AdsPercent { get; set; }
```

#### AnglesList
```csharp
public List<Vector3> AnglesList { get; set; }
```

#### GameName
```csharp
public int GameName { get; set; }
```

#### IsAlive
```csharp
public bool IsAlive { get; set; }
```
##### Summary
Indicates if the attacker was alive after last captured angle

#### TimeSinceLastAttack
```csharp
public long TimeSinceLastAttack { get; set; }
```
##### Summary
Specifies the last time the attack button was detected as pressed

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
