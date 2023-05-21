# PenaltyInfo `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos
  SharedLibraryCore.Dtos.PenaltyInfo[[PenaltyInfo]]
  SharedLibraryCore.Dtos.SharedInfo[[SharedInfo]]
  end
SharedLibraryCore.Dtos.SharedInfo --> SharedLibraryCore.Dtos.PenaltyInfo
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`AdditionalPenaltyInformation`](#additionalpenaltyinformation) | `get` |
| `string` | [`AutomatedOffense`](#automatedoffense) | `get, set` |
| `bool` | [`Expired`](#expired) | `get` |
| `Nullable`&lt;`DateTime`&gt; | [`Expires`](#expires) | `get, set` |
| `bool` | [`IsEvade`](#isevade) | `get, set` |
| `string` | [`OffenderIPAddress`](#offenderipaddress) | `get, set` |
| `int` | [`OffenderId`](#offenderid) | `get, set` |
| `Permission` | [`OffenderLevel`](#offenderlevel) | `get, set` |
| `string` | [`OffenderName`](#offendername) | `get, set` |
| `ulong` | [`OffenderNetworkId`](#offendernetworkid) | `get, set` |
| `string` | [`Offense`](#offense) | `get, set` |
| `PenaltyType` | [`PenaltyType`](#penaltytype) | `get, set` |
| `string` | [`PenaltyTypeText`](#penaltytypetext) | `get` |
| `string` | [`PunisherIPAddress`](#punisheripaddress) | `get, set` |
| `int` | [`PunisherId`](#punisherid) | `get, set` |
| `Permission` | [`PunisherLevel`](#punisherlevel) | `get, set` |
| `string` | [`PunisherLevelText`](#punisherleveltext) | `get` |
| `string` | [`PunisherName`](#punishername) | `get, set` |
| `ulong` | [`PunisherNetworkId`](#punishernetworkid) | `get, set` |
| `bool` | [`Sensitive`](#sensitive) | `get` |
| `DateTime` | [`TimePunished`](#timepunished) | `get, set` |
| `string` | [`TimePunishedString`](#timepunishedstring) | `get` |
| `string` | [`TimeRemaining`](#timeremaining) | `get` |

## Details
### Inheritance
 - [
`SharedInfo`
](./sharedlibrarycoredtos-SharedInfo)

### Constructors
#### PenaltyInfo
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/MetaService.cs#L16707566)
```csharp
public PenaltyInfo()
```

### Properties
#### OffenderName
```csharp
public string OffenderName { get; set; }
```

#### OffenderLevel
```csharp
public Permission OffenderLevel { get; set; }
```

#### OffenderId
```csharp
public int OffenderId { get; set; }
```

#### OffenderNetworkId
```csharp
public ulong OffenderNetworkId { get; set; }
```

#### OffenderIPAddress
```csharp
public string OffenderIPAddress { get; set; }
```

#### PunisherName
```csharp
public string PunisherName { get; set; }
```

#### PunisherId
```csharp
public int PunisherId { get; set; }
```

#### PunisherNetworkId
```csharp
public ulong PunisherNetworkId { get; set; }
```

#### PunisherIPAddress
```csharp
public string PunisherIPAddress { get; set; }
```

#### PunisherLevel
```csharp
public Permission PunisherLevel { get; set; }
```

#### PunisherLevelText
```csharp
public string PunisherLevelText { get; }
```

#### Offense
```csharp
public string Offense { get; set; }
```

#### AutomatedOffense
```csharp
public string AutomatedOffense { get; set; }
```

#### PenaltyType
```csharp
public PenaltyType PenaltyType { get; set; }
```

#### PenaltyTypeText
```csharp
public string PenaltyTypeText { get; }
```

#### TimePunished
```csharp
public DateTime TimePunished { get; set; }
```

#### TimePunishedString
```csharp
public string TimePunishedString { get; }
```

#### TimeRemaining
```csharp
public string TimeRemaining { get; }
```

#### Expired
```csharp
public bool Expired { get; }
```

#### Expires
```csharp
public Nullable<DateTime> Expires { get; set; }
```

#### Sensitive
```csharp
public override bool Sensitive { get; }
```

#### IsEvade
```csharp
public bool IsEvade { get; set; }
```

#### AdditionalPenaltyInformation
```csharp
public string AdditionalPenaltyInformation { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
