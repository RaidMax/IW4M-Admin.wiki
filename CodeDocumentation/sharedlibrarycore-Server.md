# Server `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore
  SharedLibraryCore.Server[[Server]]
  class SharedLibraryCore.Server abstractStyle;
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IGameServer[[IGameServer]]
  class SharedLibraryCore.Interfaces.IGameServer interfaceStyle;
  end
SharedLibraryCore.Interfaces.IGameServer --> SharedLibraryCore.Server
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `List`&lt;[`ChatInfo`](./sharedlibrarycoredtos-ChatInfo)&gt; | [`ChatHistory`](#chathistory) | `get, protected set` |
| [`ClientHistoryInfo`](./sharedlibrarycoredtos-ClientHistoryInfo) | [`ClientHistory`](#clienthistory) | `get` |
| `int` | [`ClientNum`](#clientnum) | `get` |
| `List`&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)&gt; | [`Clients`](#clients) | `get, protected set` |
| `IReadOnlyList`&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)&gt; | [`ConnectedClients`](#connectedclients) | `get` |
| [`Map`](./sharedlibrarycore-Map) | [`CurrentMap`](#currentmap) | `get, set` |
| `bool` | [`CustomCallback`](#customcallback) | `get, protected set` |
| `long` | [`EndPoint`](#endpoint) | `get` |
| [`IEventParser`](./sharedlibrarycoreinterfaces-IEventParser) | [`EventParser`](#eventparser) | `get, set` |
| `SemaphoreSlim` | [`EventProcessing`](#eventprocessing) | `get` |
| `Game` | [`GameCode`](#gamecode) | `get` |
| `Game` | [`GameName`](#gamename) | `get, set` |
| `string` | [`GamePassword`](#gamepassword) | `get, protected set` |
| `string` | [`Gametype`](#gametype) | `get, set` |
| `string` | [`GametypeName`](#gametypename) | `get` |
| `string` | [`Hostname`](#hostname) | `get, protected set` |
| `string` | [`IP`](#ip)<br>this is actually the listen address now | `get, protected set` |
| `string` | [`Id`](#id) | `get` |
| `bool` | [`IsInitialized`](#isinitialized) | `get, set` |
| `bool` | [`IsLegacyGameIntegrationEnabled`](#islegacygameintegrationenabled) | `get` |
| `long` | [`LegacyDatabaseId`](#legacydatabaseid) | `get` |
| `string` | [`ListenAddress`](#listenaddress) | `get` |
| `int` | [`ListenPort`](#listenport) | `get` |
| `string` | [`LogPath`](#logpath) | `get, protected set` |
| [`ILogger`](./sharedlibrarycoreinterfaces-ILogger) | [`Logger`](#logger) | `get` |
| [`IManager`](./sharedlibrarycoreinterfaces-IManager) | [`Manager`](#manager) | `get, protected set` |
| [`Map`](./sharedlibrarycore-Map) | [`Map`](#map) | `get` |
| `List`&lt;[`Map`](./sharedlibrarycore-Map)&gt; | [`Maps`](#maps) | `get, protected set` |
| `Nullable`&lt;`DateTime`&gt; | [`MatchEndTime`](#matchendtime) | `get, protected set` |
| `Nullable`&lt;`DateTime`&gt; | [`MatchStartTime`](#matchstarttime) | `get, protected set` |
| `int` | [`MaxClients`](#maxclients) | `get, protected set` |
| `string` | [`Password`](#password) | `get` |
| `string` | [`PerformanceBucket`](#performancebucket) | `get, init` |
| `int` | [`Port`](#port) | `get, protected set` |
| `int` | [`PrivateClientSlots`](#privateclientslots) | `get, protected set` |
| [`IRConParser`](./sharedlibrarycoreinterfaces-IRConParser) | [`RconParser`](#rconparser) | `get, set` |
| [`IRConConnection`](./sharedlibrarycoreinterfaces-IRConConnection) | [`RemoteConnection`](#remoteconnection) | `get, protected set` |
| `List`&lt;[`Report`](./sharedlibrarycorehelpers-Report)&gt; | [`Reports`](#reports) | `get, set` |
| `IPEndPoint` | [`ResolvedIpEndPoint`](#resolvedipendpoint) | `get, protected set` |
| `bool` | [`RestartRequested`](#restartrequested) | `get, set` |
| [`ServerConfiguration`](./sharedlibrarycoreconfiguration-ServerConfiguration) | [`ServerConfig`](#serverconfig) | `get` |
| `string` | [`ServerName`](#servername) | `get` |
| `bool` | [`Throttled`](#throttled) | `get, protected set` |
| `string` | [`Version`](#version) | `get, protected set` |
| `string` | [`Website`](#website) | `get, protected set` |
| `string` | [`WorkingDirectory`](#workingdirectory) | `get, protected set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`Ban`](#ban)(`string` reason, [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) target, [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) origin, `bool` isEvade)<br>Perm ban a player from the server |
| [`GameEvent`](./sharedlibrarycore-GameEvent) | [`Broadcast`](#broadcast-12)(`...`)<br>Send a message to all players |
| `Task` | [`BroadcastAsync`](#broadcastasync)(`IEnumerable`&lt;`string`&gt; messages, [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) sender, `CancellationToken` token) |
| `Task`&lt;`string``[]`&gt; | [`ExecuteCommandAsync`](#executecommandasync)(`string` command, `CancellationToken` token) |
| `Task` | [`ExecuteEvent`](#executeevent)([`GameEvent`](./sharedlibrarycore-GameEvent) E) |
| `List`&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)&gt; | [`GetClientByName`](#getclientbyname)(`string` pName)<br>Get a player by name<br>                todo: make this an extension |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | [`GetClientByNumber`](#getclientbynumber)(`int` clientNumber) |
| `List`&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)&gt; | [`GetClientsAsList`](#getclientsaslist)()<br>Returns list of all current players |
| `Task`&lt;`long`&gt; | [`GetIdForServer`](#getidforserver)([`Server`](sharedlibrarycore-Server) server) |
| `void` | [`InitializeTokens`](#initializetokens)()<br>Initalize the macro variables |
| `Task` | [`Kick`](#kick-12)(`...`) |
| `Task` | [`LoadMap`](#loadmap)(`string` mapName)<br>Change the current server map |
| `Task`&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)&gt; | [`OnClientConnected`](#onclientconnected)([`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) P)<br>Add a player to the server's player list |
| `Task` | [`OnClientDisconnected`](#onclientdisconnected)([`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) client)<br>Remove player by client number |
| `Task`&lt;`bool`&gt; | [`ProcessUpdatesAsync`](#processupdatesasync)(`CancellationToken` token) |
| `Task` | [`SetDvarAsync`](#setdvarasync)(`string` name, `object` value, `CancellationToken` token) |
| `Task` | [`TempBan`](#tempban)(`string` reason, `TimeSpan` length, [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) target, [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) origin)<br>Temporarily ban a player ( default 1 hour ) from the server |
| `void` | [`ToAdmins`](#toadmins)(`string` message)<br>Send a message to all admins on the server |
| `string` | [`ToString`](#tostring)() |
| `Task` | [`Unban`](#unban)(`string` reason, [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) targetClient, [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) originClient)<br>Unban a player by npID / GUID |
| `Task` | [`Warn`](#warn)(`string` reason, [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) target, [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) origin) |

#### Protected  methods
| Returns | Name |
| --- | --- |
| `void` | [`InitializeAutoMessages`](#initializeautomessages)()<br>Initialize the messages to be broadcasted |
| `Task`&lt;`bool`&gt; | [`ProcessEvent`](#processevent)([`GameEvent`](./sharedlibrarycore-GameEvent) E)<br>Process any server event |
| `Task`&lt;`bool`&gt; | [`ScriptLoaded`](#scriptloaded)() |
| `Task` | [`Tell`](#tell)(`string` message, [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) targetClient)<br>Send a message to a particular players |

## Details
### Inheritance
 - [
`IGameServer`
](./sharedlibrarycoreinterfaces-IGameServer)

### Nested types
#### Enums
 - `Game`

### Constructors
#### Server
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L57)
```csharp
public Server(ILogger<Server> logger, ILogger deprecatedLogger, ServerConfiguration config, IManager mgr, IRConConnectionFactory rconConnectionFactory, IGameLogReaderFactory gameLogReaderFactory, IServiceProvider serviceProvider)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`Server`](sharedlibrarycore-Server)&gt; | logger |   |
| [`ILogger`](./sharedlibrarycoreinterfaces-ILogger) | deprecatedLogger |   |
| [`ServerConfiguration`](./sharedlibrarycoreconfiguration-ServerConfiguration) | config |   |
| [`IManager`](./sharedlibrarycoreinterfaces-IManager) | mgr |   |
| [`IRConConnectionFactory`](./sharedlibrarycoreinterfaces-IRConConnectionFactory) | rconConnectionFactory |   |
| [`IGameLogReaderFactory`](./sharedlibrarycoreinterfaces-IGameLogReaderFactory) | gameLogReaderFactory |   |
| `IServiceProvider` | serviceProvider |   |

### Methods
#### Kick [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/PageList.cs#L21)
```csharp
public abstract Task Kick(string reason, EFClient target, EFClient origin, EFPenalty originalPenalty)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | reason |   |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | target |   |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | origin |   |
| [`EFPenalty`](./datamodels-EFPenalty) | originalPenalty |   |

#### ExecuteCommandAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L76)
```csharp
public abstract Task<string> ExecuteCommandAsync(string command, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | command |   |
| `CancellationToken` | token |   |

#### SetDvarAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L75)
```csharp
public abstract Task SetDvarAsync(string name, object value, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name |   |
| `object` | value |   |
| `CancellationToken` | token |   |

#### GetClientsAsList
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L75)
```csharp
public List<EFClient> GetClientsAsList()
```
##### Summary
Returns list of all current players

##### Returns


#### OnClientConnected
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L76)
```csharp
public abstract Task<EFClient> OnClientConnected(EFClient P)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | P | EFClient pulled from memory reading |

##### Summary
Add a player to the server's player list

##### Returns
True if player added successfully, false otherwise

#### OnClientDisconnected
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L76)
```csharp
public abstract Task OnClientDisconnected(EFClient client)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | client |   |

##### Summary
Remove player by client number

##### Returns
true if removal succeeded, false otherwise

#### GetClientByName
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L77)
```csharp
public List<EFClient> GetClientByName(string pName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | pName | EFClient name to search for |

##### Summary
Get a player by name
                todo: make this an extension

##### Returns
Matching player if found

#### ProcessUpdatesAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L77)
```csharp
public virtual Task<bool> ProcessUpdatesAsync(CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `CancellationToken` | token |   |

#### ProcessEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L78)
```csharp
protected abstract Task<bool> ProcessEvent(GameEvent E)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](./sharedlibrarycore-GameEvent) | E | Event |

##### Summary
Process any server event

##### Returns
True on sucess

#### ExecuteEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L78)
```csharp
public abstract Task ExecuteEvent(GameEvent E)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](./sharedlibrarycore-GameEvent) | E |   |

#### Broadcast [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L79)
```csharp
public GameEvent Broadcast(string message, EFClient sender)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | message | Message to be sent to all players |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | sender | Client that initiated the broadcast |

##### Summary
Send a message to all players

#### Broadcast [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L79)
```csharp
public void Broadcast(IEnumerable<string> messages, EFClient sender)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IEnumerable`&lt;`string`&gt; | messages |   |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | sender |   |

#### BroadcastAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L80)
```csharp
public async Task BroadcastAsync(IEnumerable<string> messages, EFClient sender, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IEnumerable`&lt;`string`&gt; | messages |   |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | sender |   |
| `CancellationToken` | token |   |

#### Tell
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L80)
```csharp
protected async Task Tell(string message, EFClient targetClient)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | message | Message to send |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | targetClient | EFClient to send message to |

##### Summary
Send a message to a particular players

#### ToAdmins
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L81)
```csharp
public void ToAdmins(string message)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | message | Message to send out |

##### Summary
Send a message to all admins on the server

#### Kick [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L81)
```csharp
public Task Kick(string reason, EFClient target, EFClient origin)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | reason | Reason for kicking |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | target | EFClient to kick |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | origin | Client initating the kick |

##### Summary
Kick a player from the server

#### TempBan
```csharp
public abstract Task TempBan(string reason, TimeSpan length, EFClient target, EFClient origin)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | reason | Reason for banning the player |
| `TimeSpan` | length | Duration of the ban |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | target | The client to ban |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | origin | The client performing the ban |

##### Summary
Temporarily ban a player ( default 1 hour ) from the server

#### Ban
```csharp
public abstract Task Ban(string reason, EFClient target, EFClient origin, bool isEvade)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | reason | The reason for the ban |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | target | The person to ban |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | origin | The person who banned the target |
| `bool` | isEvade | obsolete |

##### Summary
Perm ban a player from the server

#### Warn
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L16707566)
```csharp
public abstract Task Warn(string reason, EFClient target, EFClient origin)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | reason |   |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | target |   |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | origin |   |

#### Unban
```csharp
public abstract Task Unban(string reason, EFClient targetClient, EFClient originClient)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | reason | reason for unban |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | targetClient | client being unbanned |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | originClient | client performing the unban |

##### Summary
Unban a player by npID / GUID

##### Returns


#### LoadMap
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L187)
```csharp
public async Task LoadMap(string mapName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | mapName | Non-localized map name |

##### Summary
Change the current server map

#### InitializeTokens
```csharp
public abstract void InitializeTokens()
```
##### Summary
Initalize the macro variables

#### InitializeAutoMessages
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L16707566)
```csharp
protected void InitializeAutoMessages()
```
##### Summary
Initialize the messages to be broadcasted

#### ToString
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L251)
```csharp
public override string ToString()
```

#### ScriptLoaded
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L358)
```csharp
protected async Task<bool> ScriptLoaded()
```

#### GetIdForServer
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L367)
```csharp
public abstract Task<long> GetIdForServer(Server server)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](sharedlibrarycore-Server) | server |   |

#### GetClientByNumber
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L372)
```csharp
public EFClient GetClientByNumber(int clientNumber)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | clientNumber |   |

### Properties
#### EndPoint
```csharp
public long EndPoint { get; }
```

#### LegacyDatabaseId
```csharp
public abstract long LegacyDatabaseId { get; }
```

#### Id
```csharp
public virtual string Id { get; }
```

#### Manager
```csharp
public IManager Manager { get; protected set; }
```

#### Logger
```csharp
public ILogger Logger { get; }
```

#### ServerConfig
```csharp
public ServerConfiguration ServerConfig { get; }
```

#### Maps
```csharp
public List<Map> Maps { get; protected set; }
```

#### Reports
```csharp
public List<Report> Reports { get; set; }
```

#### ChatHistory
```csharp
public List<ChatInfo> ChatHistory { get; protected set; }
```

#### ClientHistory
```csharp
public ClientHistoryInfo ClientHistory { get; }
```

#### GameName
```csharp
public Game GameName { get; set; }
```

#### GameCode
```csharp
public virtual Game GameCode { get; }
```

#### MatchEndTime
```csharp
public Nullable<DateTime> MatchEndTime { get; protected set; }
```

#### MatchStartTime
```csharp
public Nullable<DateTime> MatchStartTime { get; protected set; }
```

#### Hostname
```csharp
public string Hostname { get; protected set; }
```

#### ServerName
```csharp
public virtual string ServerName { get; }
```

#### Website
```csharp
public string Website { get; protected set; }
```

#### Gametype
```csharp
public string Gametype { get; set; }
```

#### GametypeName
```csharp
public string GametypeName { get; }
```

#### GamePassword
```csharp
public string GamePassword { get; protected set; }
```

#### PrivateClientSlots
```csharp
public int PrivateClientSlots { get; protected set; }
```

#### CurrentMap
```csharp
public Map CurrentMap { get; set; }
```

#### Map
```csharp
public virtual Map Map { get; }
```

#### ClientNum
```csharp
public int ClientNum { get; }
```

#### MaxClients
```csharp
public int MaxClients { get; protected set; }
```

#### Clients
```csharp
public List<EFClient> Clients { get; protected set; }
```

#### ConnectedClients
```csharp
public virtual IReadOnlyList<EFClient> ConnectedClients { get; }
```

#### Password
```csharp
public string Password { get; }
```

#### Throttled
```csharp
public bool Throttled { get; protected set; }
```

#### CustomCallback
```csharp
public bool CustomCallback { get; protected set; }
```

#### IsLegacyGameIntegrationEnabled
```csharp
public virtual bool IsLegacyGameIntegrationEnabled { get; }
```

#### WorkingDirectory
```csharp
public string WorkingDirectory { get; protected set; }
```

#### RemoteConnection
```csharp
public IRConConnection RemoteConnection { get; protected set; }
```

#### RconParser
```csharp
public IRConParser RconParser { get; set; }
```

#### EventParser
```csharp
public IEventParser EventParser { get; set; }
```

#### LogPath
```csharp
public string LogPath { get; protected set; }
```

#### RestartRequested
```csharp
public bool RestartRequested { get; set; }
```

#### EventProcessing
```csharp
public SemaphoreSlim EventProcessing { get; }
```

#### IP
```csharp
public string IP { get; protected set; }
```
##### Summary
this is actually the listen address now

#### ListenAddress
```csharp
public virtual string ListenAddress { get; }
```

#### ResolvedIpEndPoint
```csharp
public IPEndPoint ResolvedIpEndPoint { get; protected set; }
```

#### Version
```csharp
public string Version { get; protected set; }
```

#### IsInitialized
```csharp
public bool IsInitialized { get; set; }
```

#### Port
```csharp
public int Port { get; protected set; }
```

#### ListenPort
```csharp
public virtual int ListenPort { get; }
```

#### PerformanceBucket
```csharp
public string PerformanceBucket { get; init; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
