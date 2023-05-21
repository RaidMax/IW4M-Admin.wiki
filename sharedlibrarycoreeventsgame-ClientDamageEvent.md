# ClientDamageEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Game
  SharedLibraryCore.Events.Game.ClientDamageEvent[[ClientDamageEvent]]
  SharedLibraryCore.Events.Game.ClientGameEvent[[ClientGameEvent]]
  class SharedLibraryCore.Events.Game.ClientGameEvent abstractStyle;
  end
SharedLibraryCore.Events.Game.ClientGameEvent --> SharedLibraryCore.Events.Game.ClientDamageEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | [`Attacker`](#attacker) | `get` |
| `string` | [`AttackerClientName`](#attackerclientname) | `get` |
| `int` | [`AttackerClientSlotNumber`](#attackerclientslotnumber) | `get` |
| `string` | [`AttackerNetworkId`](#attackernetworkid) | `get` |
| `string` | [`AttackerTeamName`](#attackerteamname) | `get, init` |
| `int` | [`Damage`](#damage) | `get, init` |
| `string` | [`HitLocation`](#hitlocation) | `get, init` |
| `string` | [`MeansOfDeath`](#meansofdeath) | `get, init` |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | [`Victim`](#victim) | `get` |
| `string` | [`VictimClientName`](#victimclientname) | `get, init` |
| `int` | [`VictimClientSlotNumber`](#victimclientslotnumber) | `get, init` |
| `string` | [`VictimNetworkId`](#victimnetworkid) | `get, init` |
| `string` | [`VictimTeamName`](#victimteamname) | `get, init` |
| `string` | [`WeaponName`](#weaponname) | `get, init` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`UpdateAttacker`](#updateattacker)([`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) client) |

## Details
### Inheritance
 - [
`ClientGameEvent`
](./sharedlibrarycoreeventsgame-ClientGameEvent)

### Constructors
#### ClientDamageEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/Stats/EFClientStatistics.cs#L78)
```csharp
public ClientDamageEvent()
```

### Methods
#### UpdateAttacker
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/Game/ClientDamageEvent.cs#L10)
```csharp
public void UpdateAttacker(EFClient client)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | client |   |

### Properties
#### Attacker
```csharp
public EFClient Attacker { get; }
```

#### Victim
```csharp
public EFClient Victim { get; }
```

#### AttackerClientName
```csharp
public string AttackerClientName { get; }
```

#### AttackerNetworkId
```csharp
public string AttackerNetworkId { get; }
```

#### AttackerClientSlotNumber
```csharp
public int AttackerClientSlotNumber { get; }
```

#### AttackerTeamName
```csharp
public string AttackerTeamName { get; init; }
```

#### VictimClientName
```csharp
public string VictimClientName { get; init; }
```

#### VictimNetworkId
```csharp
public string VictimNetworkId { get; init; }
```

#### VictimClientSlotNumber
```csharp
public int VictimClientSlotNumber { get; init; }
```

#### VictimTeamName
```csharp
public string VictimTeamName { get; init; }
```

#### WeaponName
```csharp
public string WeaponName { get; init; }
```

#### Damage
```csharp
public int Damage { get; init; }
```

#### MeansOfDeath
```csharp
public string MeansOfDeath { get; init; }
```

#### HitLocation
```csharp
public string HitLocation { get; init; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
