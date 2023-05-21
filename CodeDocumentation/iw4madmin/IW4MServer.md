# IW4MServer `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin
  IW4MAdmin.IW4MServer[[IW4MServer]]
  end
  subgraph SharedLibraryCore
  SharedLibraryCore.Server[[Server]]
  class SharedLibraryCore.Server abstractStyle;
  end
SharedLibraryCore.Server --> IW4MAdmin.IW4MServer
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `long` | [`LegacyDatabaseId`](#legacydatabaseid) | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`Ban`](#ban)(`string` reason, [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) targetClient, [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) originClient, `bool` isEvade) |
| `Task` | [`EnsureServerAdded`](#ensureserveradded)() |
| `Task`&lt;`string``[]`&gt; | [`ExecuteCommandAsync`](#executecommandasync)(`string` command, `CancellationToken` token) |
| `Task` | [`ExecuteEvent`](#executeevent)([`GameEvent`](../sharedlibrarycore/GameEvent.md) E) |
| `Uri``[]` | [`GenerateUriForLog`](#generateuriforlog)(`string` logPath, `string` gameLogServerUrl) |
| `Task`&lt;`long`&gt; | [`GetIdForServer`](#getidforserver)([`Server`](../sharedlibrarycore/Server.md) server) |
| `Task` | [`Initialize`](#initialize)() |
| `void` | [`InitializeTokens`](#initializetokens)() |
| `Task` | [`Kick`](#kick)(`string` reason, [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) targetClient, [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) originClient, [`EFPenalty`](../data/models/EFPenalty.md) previousPenalty) |
| `Task`&lt;[`EFClient`](../sharedlibrarycore/database/models/EFClient.md)&gt; | [`OnClientConnected`](#onclientconnected)([`EFClient`](../sharedlibrarycore/database/models/EFClient.md) clientFromLog) |
| `Task` | [`OnClientDisconnected`](#onclientdisconnected)([`EFClient`](../sharedlibrarycore/database/models/EFClient.md) client) |
| `Task`&lt;`bool`&gt; | [`ProcessUpdatesAsync`](#processupdatesasync)(`CancellationToken` token) |
| `Task` | [`SetDvarAsync`](#setdvarasync)(`string` name, `object` value, `CancellationToken` token) |
| `Task` | [`TempBan`](#tempban)(`string` reason, `TimeSpan` length, [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) targetClient, [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) originClient) |
| `Task` | [`Unban`](#unban)(`string` reason, [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) targetClient, [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) originClient) |
| `Task` | [`Warn`](#warn)(`string` reason, [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) targetClient, [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) targetOrigin) |

#### Protected  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`bool`&gt; | [`ProcessEvent`](#processevent)([`GameEvent`](../sharedlibrarycore/GameEvent.md) E)<br>Perform the server specific tasks when an event occurs |

#### Public Static methods
| Returns | Name |
| --- | --- |
| `string` | [`GenerateLogPath`](#generatelogpath)([`LogPathGeneratorInfo`](application/misc/LogPathGeneratorInfo.md) logInfo) |

#### Internal Static methods
| Returns | Name |
| --- | --- |
| `bool` | [`<GenerateLogPath>g__IsValidGamePath|35_0`](#generatelogpathgisvalidgamepath350)(`string` path) |

## Details
### Inheritance
 - [
`Server`
](../sharedlibrarycore/Server.md)

### Constructors
#### IW4MServer
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IW4MServer.cs#L48)
```csharp
public IW4MServer(ServerConfiguration serverConfiguration, CommandConfiguration commandConfiguration, ITranslationLookup lookup, IMetaServiceV2 metaService, IServiceProvider serviceProvider, IClientNoticeMessageFormatter messageFormatter, ILookupCache<EFServer> serverCache)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ServerConfiguration`](../sharedlibrarycore/configuration/ServerConfiguration.md) | serverConfiguration |   |
| [`CommandConfiguration`](../sharedlibrarycore/configuration/CommandConfiguration.md) | commandConfiguration |   |
| [`ITranslationLookup`](../sharedlibrarycore/interfaces/ITranslationLookup.md) | lookup |   |
| [`IMetaServiceV2`](../sharedlibrarycore/interfaces/IMetaServiceV2.md) | metaService |   |
| `IServiceProvider` | serviceProvider |   |
| [`IClientNoticeMessageFormatter`](../sharedlibrarycore/interfaces/IClientNoticeMessageFormatter.md) | messageFormatter |   |
| [`ILookupCache`](../data/abstractions/ILookupCacheT.md)&lt;[`EFServer`](../data/models/server/EFServer.md)&gt; | serverCache |   |

### Methods
#### OnClientConnected
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dvar.cs#L5)
```csharp
public override async Task<EFClient> OnClientConnected(EFClient clientFromLog)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) | clientFromLog |   |

#### OnClientDisconnected
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dvar.cs#L6)
```csharp
public override async Task OnClientDisconnected(EFClient client)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) | client |   |

#### ExecuteEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dvar.cs#L6)
```csharp
public override async Task ExecuteEvent(GameEvent E)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](../sharedlibrarycore/GameEvent.md) | E |   |

#### ProcessEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dvar.cs#L7)
```csharp
protected override async Task<bool> ProcessEvent(GameEvent E)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](../sharedlibrarycore/GameEvent.md) | E |  |

##### Summary
Perform the server specific tasks when an event occurs

##### Returns


#### EnsureServerAdded
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dvar.cs#L8)
```csharp
public async Task EnsureServerAdded()
```

#### GetIdForServer
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dvar.cs#L9)
```csharp
public override async Task<long> GetIdForServer(Server server)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](../sharedlibrarycore/Server.md) | server |   |

#### ProcessUpdatesAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/GameEvent.cs#L286)
```csharp
public override async Task<bool> ProcessUpdatesAsync(CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `CancellationToken` | token |   |

#### Initialize
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/GameEvent.cs#L291)
```csharp
public async Task Initialize()
```

#### GenerateUriForLog
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IW4MServer.cs#L1495)
```csharp
public Uri GenerateUriForLog(string logPath, string gameLogServerUrl)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | logPath |   |
| `string` | gameLogServerUrl |   |

#### GenerateLogPath
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IW4MServer.cs#L16707566)
```csharp
public static string GenerateLogPath(LogPathGeneratorInfo logInfo)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`LogPathGeneratorInfo`](application/misc/LogPathGeneratorInfo.md) | logInfo |   |

#### Warn
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/GameEvent.cs#L293)
```csharp
public override async Task Warn(string reason, EFClient targetClient, EFClient targetOrigin)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | reason |   |
| [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) | targetClient |   |
| [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) | targetOrigin |   |

#### Kick
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/GameEvent.cs#L294)
```csharp
public override async Task Kick(string reason, EFClient targetClient, EFClient originClient, EFPenalty previousPenalty)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | reason |   |
| [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) | targetClient |   |
| [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) | originClient |   |
| [`EFPenalty`](../data/models/EFPenalty.md) | previousPenalty |   |

#### ExecuteCommandAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IW4MServer.cs#L1638)
```csharp
public override Task<string> ExecuteCommandAsync(string command, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | command |   |
| `CancellationToken` | token |   |

#### SetDvarAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IW4MServer.cs#L1641)
```csharp
public override Task SetDvarAsync(string name, object value, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name |   |
| `object` | value |   |
| `CancellationToken` | token |   |

#### TempBan
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/GameEvent.cs#L295)
```csharp
public override async Task TempBan(string reason, TimeSpan length, EFClient targetClient, EFClient originClient)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | reason |   |
| `TimeSpan` | length |   |
| [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) | targetClient |   |
| [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) | originClient |   |

#### Ban
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/GameEvent.cs#L296)
```csharp
public override async Task Ban(string reason, EFClient targetClient, EFClient originClient, bool isEvade)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | reason |   |
| [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) | targetClient |   |
| [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) | originClient |   |
| `bool` | isEvade |   |

#### Unban
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/GameEvent.cs#L296)
```csharp
public override async Task Unban(string reason, EFClient targetClient, EFClient originClient)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | reason |   |
| [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) | targetClient |   |
| [`EFClient`](../sharedlibrarycore/database/models/EFClient.md) | originClient |   |

#### InitializeTokens
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IW4MServer.cs#L1751)
```csharp
public override void InitializeTokens()
```

#### <GenerateLogPath>g__IsValidGamePath|35_0
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IW4MServer.cs#L1515)
```csharp
internal static bool <GenerateLogPath>g__IsValidGamePath|35_0(string path)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | path |   |

### Properties
#### LegacyDatabaseId
```csharp
public override long LegacyDatabaseId { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
