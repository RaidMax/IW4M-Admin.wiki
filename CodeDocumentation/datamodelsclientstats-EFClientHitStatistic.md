# EFClientHitStatistic `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Client.Stats
  Data.Models.Client.Stats.EFClientHitStatistic[[EFClientHitStatistic]]
  end
  subgraph Stats.Models
  Stats.Models.AuditFields[[AuditFields]]
  end
Stats.Models.AuditFields --> Data.Models.Client.Stats.EFClientHitStatistic
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFClient`](./datamodelsclient-EFClient) | [`Client`](#client) | `get, set` |
| `int` | [`ClientHitStatisticId`](#clienthitstatisticid) | `get, set` |
| `int` | [`ClientId`](#clientid) | `get, set` |
| `int` | [`DamageInflicted`](#damageinflicted)<br>how much damage the player inflicted | `get, set` |
| `int` | [`DamageReceived`](#damagereceived)<br>how much damage the player received | `get, set` |
| `int` | [`DeathCount`](#deathcount)<br>how many kills the player received | `get, set` |
| `int` | [`HitCount`](#hitcount)<br>how many hits the player got | `get, set` |
| [`EFHitLocation`](./datamodelsclientstatsreference-EFHitLocation) | [`HitLocation`](#hitlocation) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`HitLocationId`](#hitlocationid) | `get, set` |
| `int` | [`KillCount`](#killcount)<br>how many kills the player got | `get, set` |
| [`EFMeansOfDeath`](./datamodelsclientstatsreference-EFMeansOfDeath) | [`MeansOfDeath`](#meansofdeath) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`MeansOfDeathId`](#meansofdeathid) | `get, set` |
| `int` | [`ReceivedHitCount`](#receivedhitcount)<br>how many hits the player received | `get, set` |
| `Nullable`&lt;`int`&gt; | [`Score`](#score)<br>total in-game score | `get, set` |
| [`EFServer`](./datamodelsserver-EFServer) | [`Server`](#server) | `get, set` |
| `Nullable`&lt;`long`&gt; | [`ServerId`](#serverid) | `get, set` |
| `int` | [`SuicideCount`](#suicidecount)<br>how many times the player killed themself | `get, set` |
| `Nullable`&lt;`int`&gt; | [`UsageSeconds`](#usageseconds)<br>estimation of time spent with the configuration | `get, set` |
| [`EFWeapon`](./datamodelsclientstatsreference-EFWeapon) | [`Weapon`](#weapon) | `get, set` |
| [`EFWeaponAttachmentCombo`](./datamodelsclientstatsreference-EFWeaponAttachmentCombo) | [`WeaponAttachmentCombo`](#weaponattachmentcombo) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`WeaponAttachmentComboId`](#weaponattachmentcomboid) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`WeaponId`](#weaponid) | `get, set` |

## Details
### Inheritance
 - [
`AuditFields`
](./statsmodels-AuditFields)

### Constructors
#### EFClientHitStatistic
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/Server/ServerValueRequestEvent.cs#L13)
```csharp
public EFClientHitStatistic()
```

### Properties
#### ClientHitStatisticId
```csharp
public int ClientHitStatisticId { get; set; }
```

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
public Nullable<long> ServerId { get; set; }
```

#### Server
```csharp
public virtual EFServer Server { get; set; }
```

#### HitLocationId
```csharp
public Nullable<int> HitLocationId { get; set; }
```

#### HitLocation
```csharp
public virtual EFHitLocation HitLocation { get; set; }
```

#### MeansOfDeathId
```csharp
public Nullable<int> MeansOfDeathId { get; set; }
```

#### MeansOfDeath
```csharp
public virtual EFMeansOfDeath MeansOfDeath { get; set; }
```

#### WeaponId
```csharp
public Nullable<int> WeaponId { get; set; }
```

#### Weapon
```csharp
public virtual EFWeapon Weapon { get; set; }
```

#### WeaponAttachmentComboId
```csharp
public Nullable<int> WeaponAttachmentComboId { get; set; }
```

#### WeaponAttachmentCombo
```csharp
public virtual EFWeaponAttachmentCombo WeaponAttachmentCombo { get; set; }
```

#### HitCount
```csharp
public int HitCount { get; set; }
```
##### Summary
how many hits the player got

#### KillCount
```csharp
public int KillCount { get; set; }
```
##### Summary
how many kills the player got

#### DamageInflicted
```csharp
public int DamageInflicted { get; set; }
```
##### Summary
how much damage the player inflicted

#### ReceivedHitCount
```csharp
public int ReceivedHitCount { get; set; }
```
##### Summary
how many hits the player received

#### DeathCount
```csharp
public int DeathCount { get; set; }
```
##### Summary
how many kills the player received

#### DamageReceived
```csharp
public int DamageReceived { get; set; }
```
##### Summary
how much damage the player received

#### SuicideCount
```csharp
public int SuicideCount { get; set; }
```
##### Summary
how many times the player killed themself

#### UsageSeconds
```csharp
public Nullable<int> UsageSeconds { get; set; }
```
##### Summary
estimation of time spent with the configuration

#### Score
```csharp
public Nullable<int> Score { get; set; }
```
##### Summary
total in-game score

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
