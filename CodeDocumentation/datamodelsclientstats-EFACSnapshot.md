# EFACSnapshot `Public class`

## Description
This class houses the information for anticheat snapshots (used for validating a ban)

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Client.Stats
  Data.Models.Client.Stats.EFACSnapshot[[EFACSnapshot]]
  end
  subgraph Data.Models
  Data.Models.SharedEntity[[SharedEntity]]
  end
Data.Models.SharedEntity --> Data.Models.Client.Stats.EFACSnapshot
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`CapturedViewAngles`](#capturedviewangles) | `get` |
| [`EFClient`](./datamodelsclient-EFClient) | [`Client`](#client) | `get, set` |
| `int` | [`ClientId`](#clientid) | `get, set` |
| `int` | [`CurrentSessionLength`](#currentsessionlength) | `get, set` |
| `double` | [`CurrentStrain`](#currentstrain) | `get, set` |
| [`Vector3`](./datamodels-Vector3) | [`CurrentViewAngle`](#currentviewangle) | `get, set` |
| `int` | [`CurrentViewAngleId`](#currentviewangleid) | `get, set` |
| `int` | [`Deaths`](#deaths) | `get, set` |
| `double` | [`Distance`](#distance) | `get, set` |
| `double` | [`EloRating`](#elorating) | `get, set` |
| [`Vector3`](./datamodels-Vector3) | [`HitDestination`](#hitdestination) | `get, set` |
| `int` | [`HitDestinationId`](#hitdestinationid) | `get, set` |
| `int` | [`HitLocation`](#hitlocation) | `get, set` |
| `string` | [`HitLocationReference`](#hitlocationreference) | `get, set` |
| [`Vector3`](./datamodels-Vector3) | [`HitOrigin`](#hitorigin) | `get, set` |
| `int` | [`HitOriginId`](#hitoriginid) | `get, set` |
| `int` | [`HitType`](#hittype) | `get, set` |
| `int` | [`Hits`](#hits) | `get, set` |
| `int` | [`Kills`](#kills) | `get, set` |
| [`Vector3`](./datamodels-Vector3) | [`LastStrainAngle`](#laststrainangle) | `get, set` |
| `int` | [`LastStrainAngleId`](#laststrainangleid) | `get, set` |
| `ICollection`&lt;[`EFACSnapshotVector3`](./datamodelsclient-EFACSnapshotVector3)&gt; | [`PredictedViewAngles`](#predictedviewangles) | `get, set` |
| `double` | [`RecoilOffset`](#recoiloffset) | `get, set` |
| [`EFServer`](./datamodelsserver-EFServer) | [`Server`](#server) | `get, set` |
| `Nullable`&lt;`long`&gt; | [`ServerId`](#serverid) | `get, set` |
| `string` | [`ServerName`](#servername) | `get` |
| `double` | [`SessionAngleOffset`](#sessionangleoffset) | `get, set` |
| `double` | [`SessionAverageSnapValue`](#sessionaveragesnapvalue) | `get, set` |
| `double` | [`SessionSPM`](#sessionspm) | `get, set` |
| `int` | [`SessionScore`](#sessionscore) | `get, set` |
| `int` | [`SessionSnapHits`](#sessionsnaphits) | `get, set` |
| `int` | [`SnapshotId`](#snapshotid) | `get, set` |
| `double` | [`StrainAngleBetween`](#strainanglebetween) | `get, set` |
| `int` | [`TimeSinceLastEvent`](#timesincelastevent) | `get, set` |
| `int` | [`WeaponId`](#weaponid) | `get, set` |
| `string` | [`WeaponReference`](#weaponreference) | `get, set` |
| `DateTime` | [`When`](#when) | `get, set` |

## Details
### Summary
This class houses the information for anticheat snapshots (used for validating a ban)

### Inheritance
 - [
`SharedEntity`
](./datamodels-SharedEntity)

### Constructors
#### EFACSnapshot
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Exceptions/RConException.cs#L9)
```csharp
public EFACSnapshot()
```

### Properties
#### SnapshotId
```csharp
public int SnapshotId { get; set; }
```

#### ClientId
```csharp
public int ClientId { get; set; }
```

#### Client
```csharp
public EFClient Client { get; set; }
```

#### ServerId
```csharp
public Nullable<long> ServerId { get; set; }
```

#### Server
```csharp
public EFServer Server { get; set; }
```

#### When
```csharp
public DateTime When { get; set; }
```

#### CurrentSessionLength
```csharp
public int CurrentSessionLength { get; set; }
```

#### TimeSinceLastEvent
```csharp
public int TimeSinceLastEvent { get; set; }
```

#### EloRating
```csharp
public double EloRating { get; set; }
```

#### SessionScore
```csharp
public int SessionScore { get; set; }
```

#### SessionSPM
```csharp
public double SessionSPM { get; set; }
```

#### Hits
```csharp
public int Hits { get; set; }
```

#### Kills
```csharp
public int Kills { get; set; }
```

#### Deaths
```csharp
public int Deaths { get; set; }
```

#### CurrentStrain
```csharp
public double CurrentStrain { get; set; }
```

#### StrainAngleBetween
```csharp
public double StrainAngleBetween { get; set; }
```

#### SessionAngleOffset
```csharp
public double SessionAngleOffset { get; set; }
```

#### RecoilOffset
```csharp
public double RecoilOffset { get; set; }
```

#### LastStrainAngleId
```csharp
public int LastStrainAngleId { get; set; }
```

#### LastStrainAngle
```csharp
public Vector3 LastStrainAngle { get; set; }
```

#### HitOriginId
```csharp
public int HitOriginId { get; set; }
```

#### HitOrigin
```csharp
public Vector3 HitOrigin { get; set; }
```

#### HitDestinationId
```csharp
public int HitDestinationId { get; set; }
```

#### HitDestination
```csharp
public Vector3 HitDestination { get; set; }
```

#### Distance
```csharp
public double Distance { get; set; }
```

#### SessionAverageSnapValue
```csharp
public double SessionAverageSnapValue { get; set; }
```

#### SessionSnapHits
```csharp
public int SessionSnapHits { get; set; }
```

#### CurrentViewAngleId
```csharp
public int CurrentViewAngleId { get; set; }
```

#### CurrentViewAngle
```csharp
public Vector3 CurrentViewAngle { get; set; }
```

#### WeaponId
```csharp
public int WeaponId { get; set; }
```

#### WeaponReference
```csharp
public string WeaponReference { get; set; }
```

#### HitLocation
```csharp
public int HitLocation { get; set; }
```

#### HitLocationReference
```csharp
public string HitLocationReference { get; set; }
```

#### HitType
```csharp
public int HitType { get; set; }
```

#### PredictedViewAngles
```csharp
public virtual ICollection<EFACSnapshotVector3> PredictedViewAngles { get; set; }
```

#### CapturedViewAngles
```csharp
public string CapturedViewAngles { get; }
```

#### ServerName
```csharp
public string ServerName { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
