# ServerInfo `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos
  SharedLibraryCore.Dtos.ServerInfo[[ServerInfo]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `List`&lt;[`ChatInfo`](./sharedlibrarycoredtos-ChatInfo)&gt; | [`ChatHistory`](#chathistory) | `get, set` |
| `int` | [`ClientCount`](#clientcount) | `get, set` |
| [`ClientHistoryInfo`](./sharedlibrarycoredtos-ClientHistoryInfo) | [`ClientHistory`](#clienthistory) | `get, set` |
| `string` | [`ConnectProtocolUrl`](#connectprotocolurl) | `get, set` |
| `string` | [`Endpoint`](#endpoint) | `get` |
| `string` | [`ExternalIPAddress`](#externalipaddress) | `get, set` |
| `Game` | [`Game`](#game) | `get, set` |
| `string` | [`GameType`](#gametype) | `get, set` |
| `long` | [`ID`](#id) | `get, set` |
| `string` | [`IPAddress`](#ipaddress) | `get, set` |
| `bool` | [`IsPasswordProtected`](#ispasswordprotected) | `get, set` |
| `Nullable`&lt;`double`&gt; | [`LobbyZScore`](#lobbyzscore) | `get` |
| `string` | [`Map`](#map) | `get, set` |
| `int` | [`MaxClients`](#maxclients) | `get, set` |
| `string` | [`Name`](#name) | `get, set` |
| `bool` | [`Online`](#online) | `get, set` |
| `List`&lt;[`PlayerInfo`](./sharedlibrarycoredtos-PlayerInfo)&gt; | [`Players`](#players) | `get, set` |
| `int` | [`Port`](#port) | `get, set` |
| `int` | [`PrivateClientSlots`](#privateclientslots) | `get, set` |
| `List`&lt;[`Report`](./sharedlibrarycorehelpers-Report)&gt; | [`Reports`](#reports) | `get, set` |

## Details
### Constructors
#### ServerInfo
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/Sqlite/20220102214442_RemoveUniqueAliasIndexConstraint.cs#L12)
```csharp
public ServerInfo()
```

### Properties
#### Name
```csharp
public string Name { get; set; }
```

#### Port
```csharp
public int Port { get; set; }
```

#### Map
```csharp
public string Map { get; set; }
```

#### GameType
```csharp
public string GameType { get; set; }
```

#### ClientCount
```csharp
public int ClientCount { get; set; }
```

#### MaxClients
```csharp
public int MaxClients { get; set; }
```

#### PrivateClientSlots
```csharp
public int PrivateClientSlots { get; set; }
```

#### ChatHistory
```csharp
public List<ChatInfo> ChatHistory { get; set; }
```

#### Players
```csharp
public List<PlayerInfo> Players { get; set; }
```

#### Reports
```csharp
public List<Report> Reports { get; set; }
```

#### ClientHistory
```csharp
public ClientHistoryInfo ClientHistory { get; set; }
```

#### ID
```csharp
public long ID { get; set; }
```

#### Online
```csharp
public bool Online { get; set; }
```

#### ConnectProtocolUrl
```csharp
public string ConnectProtocolUrl { get; set; }
```

#### IPAddress
```csharp
public string IPAddress { get; set; }
```

#### ExternalIPAddress
```csharp
public string ExternalIPAddress { get; set; }
```

#### IsPasswordProtected
```csharp
public bool IsPasswordProtected { get; set; }
```

#### Endpoint
```csharp
public string Endpoint { get; }
```

#### LobbyZScore
```csharp
public Nullable<double> LobbyZScore { get; }
```

#### Game
```csharp
public Game Game { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
