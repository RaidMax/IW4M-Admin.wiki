# PlayerInfo `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos
  SharedLibraryCore.Dtos.PlayerInfo[[PlayerInfo]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFPenalty`](./datamodels-EFPenalty) | [`ActivePenalty`](#activepenalty) | `get, set` |
| `string` | [`ActivePenaltyType`](#activepenaltytype) | `get, set` |
| `List`&lt;(`string` Item1, `DateTime` Item2)&gt; | [`Aliases`](#aliases) | `get, set` |
| `bool` | [`Authenticated`](#authenticated) | `get, set` |
| `int` | [`ClientId`](#clientid) | `get, set` |
| `string` | [`ConnectProtocolUrl`](#connectprotocolurl) | `get, set` |
| `string` | [`CurrentServerName`](#currentservername) | `get, set` |
| `Game` | [`Game`](#game) | `get, set` |
| [`IGeoLocationResult`](./sharedlibrarycoreinterfaces-IGeoLocationResult) | [`GeoLocationInfo`](#geolocationinfo) | `get, set` |
| `bool` | [`HasActivePenalty`](#hasactivepenalty) | `get, set` |
| `string` | [`IPAddress`](#ipaddress) | `get, set` |
| `List`&lt;(`string` Item1, `DateTime` Item2)&gt; | [`IPs`](#ips) | `get, set` |
| `List`&lt;[`IInteractionData`](./sharedlibrarycoreinterfaces-IInteractionData)&gt; | [`Interactions`](#interactions) | `get, set` |
| `DateTime` | [`LastConnection`](#lastconnection) | `get, set` |
| `string` | [`LastConnectionText`](#lastconnectiontext) | `get` |
| `string` | [`Level`](#level) | `get, set` |
| `int` | [`LevelInt`](#levelint) | `get, set` |
| `IDictionary`&lt;`int`, `long`&gt; | [`LinkedAccounts`](#linkedaccounts) | `get, set` |
| `List`&lt;[`InformationResponse`](./sharedlibrarycoredtosmetaresponses-InformationResponse)&gt; | [`Meta`](#meta) | `get, set` |
| `Nullable`&lt;[`MetaType`](./sharedlibrarycoreinterfaces-MetaType)&gt; | [`MetaFilterType`](#metafiltertype) | `get, set` |
| `string` | [`Name`](#name) | `get, set` |
| `long` | [`NetworkId`](#networkid) | `get, set` |
| [`ClientNoteMetaResponse`](./sharedlibrarycoredtosmetaresponses-ClientNoteMetaResponse) | [`NoteMeta`](#notemeta) | `get, set` |
| `bool` | [`Online`](#online) | `get, set` |
| `string` | [`Tag`](#tag) | `get, set` |
| `string` | [`TimeOnline`](#timeonline) | `get, set` |
| `Nullable`&lt;`double`&gt; | [`ZScore`](#zscore) | `get, set` |

## Details
### Constructors
#### PlayerInfo
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/Sqlite/20201118023106_AddSentIngameFlagToClientMessage.Designer.cs#L16)
```csharp
public PlayerInfo()
```

### Properties
#### Name
```csharp
public string Name { get; set; }
```

#### Game
```csharp
public Game Game { get; set; }
```

#### ClientId
```csharp
public int ClientId { get; set; }
```

#### Level
```csharp
public string Level { get; set; }
```

#### Tag
```csharp
public string Tag { get; set; }
```

#### LevelInt
```csharp
public int LevelInt { get; set; }
```

#### IPAddress
```csharp
public string IPAddress { get; set; }
```

#### NetworkId
```csharp
public long NetworkId { get; set; }
```

#### Aliases
```csharp
public List<(string Item1, DateTime Item2)> Aliases { get; set; }
```

#### IPs
```csharp
public List<(string Item1, DateTime Item2)> IPs { get; set; }
```

#### HasActivePenalty
```csharp
public bool HasActivePenalty { get; set; }
```

#### ActivePenaltyType
```csharp
public string ActivePenaltyType { get; set; }
```

#### Authenticated
```csharp
public bool Authenticated { get; set; }
```

#### Meta
```csharp
public List<InformationResponse> Meta { get; set; }
```

#### ActivePenalty
```csharp
public EFPenalty ActivePenalty { get; set; }
```

#### Online
```csharp
public bool Online { get; set; }
```

#### TimeOnline
```csharp
public string TimeOnline { get; set; }
```

#### LastConnection
```csharp
public DateTime LastConnection { get; set; }
```

#### LastConnectionText
```csharp
public string LastConnectionText { get; }
```

#### LinkedAccounts
```csharp
public IDictionary<int, long> LinkedAccounts { get; set; }
```

#### MetaFilterType
```csharp
public Nullable<MetaType> MetaFilterType { get; set; }
```

#### ZScore
```csharp
public Nullable<double> ZScore { get; set; }
```

#### ConnectProtocolUrl
```csharp
public string ConnectProtocolUrl { get; set; }
```

#### CurrentServerName
```csharp
public string CurrentServerName { get; set; }
```

#### GeoLocationInfo
```csharp
public IGeoLocationResult GeoLocationInfo { get; set; }
```

#### NoteMeta
```csharp
public ClientNoteMetaResponse NoteMeta { get; set; }
```

#### Interactions
```csharp
public List<IInteractionData> Interactions { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
