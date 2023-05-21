# IRConParser `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IRConParser[[IRConParser]]
  class SharedLibraryCore.Interfaces.IRConParser interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`CanGenerateLogPath`](#cangeneratelogpath)<br>indicates if the game supports generating a log path from DVAR retrieval<br>                of fs_game, fs_basepath, g_log | `get` |
| [`IRConParserConfiguration`](./sharedlibrarycoreinterfaces-IRConParserConfiguration) | [`Configuration`](#configuration)<br>stores the RCon configuration | `get, set` |
| `Game` | [`GameName`](#gamename)<br>specifies the game name (usually the internal studio iteration ie: IW4, T5 etc...) | `get` |
| `bool` | [`IsOneLog`](#isonelog)<br>indicates that the game does not log to the mods folder (when mod is loaded),<br>                but rather always to the fs_basegame directory | `get` |
| `string` | [`Name`](#name)<br>specifies the name of the parser | `get` |
| `string` | [`RConEngine`](#rconengine)<br>specifies the type of rcon engine<br>                eg: COD, Source | `get` |
| `string` | [`Version`](#version)<br>stores the game/client specific version (usually the value of the "version" DVAR) | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`string``[]`&gt; | [`ExecuteCommandAsync`](#executecommandasync)([`IRConConnection`](./sharedlibrarycoreinterfaces-IRConConnection) connection, `string` command, `CancellationToken` token)<br>executes a console command on the server |
| `T` | [`GetDefaultDvarValue`](#getdefaultdvarvalue)(`string` dvarName) |
| `Task`&lt;[`Dvar`](./sharedlibrarycore-DvarT)&lt;`T`&gt;&gt; | [`GetDvarAsync`](#getdvarasync)([`IRConConnection`](./sharedlibrarycoreinterfaces-IRConConnection) connection, `string` dvarName, `T` fallbackValue, `CancellationToken` token) |
| `string` | [`GetOverrideDvarName`](#getoverridedvarname)(`string` dvarName)<br>retrieves the value of given dvar key if it exists in the override dict<br>                otherwise returns original |
| `Task`&lt;[`IStatusResponse`](./sharedlibrarycoreinterfaces-IStatusResponse)&gt; | [`GetStatusAsync`](#getstatusasync)([`IRConConnection`](./sharedlibrarycoreinterfaces-IRConConnection) connection, `CancellationToken` token)<br>get the list of connected clients from status response |
| `Nullable`&lt;`TimeSpan`&gt; | [`OverrideTimeoutForCommand`](#overridetimeoutforcommand)(`string` command)<br>determines the amount of time to wait for the command to respond |
| `Task`&lt;`bool`&gt; | [`SetDvarAsync`](#setdvarasync)([`IRConConnection`](./sharedlibrarycoreinterfaces-IRConConnection) connection, `string` dvarName, `object` dvarValue, `CancellationToken` token)<br>set value of DVAR by name |

## Details
### Methods
#### GetDvarAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/ClientTags/TagMeta.cs#L8)
```csharp
public Task<Dvar<T>> GetDvarAsync<T>(IRConConnection connection, string dvarName, T fallbackValue, CancellationToken token)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IRConConnection`](./sharedlibrarycoreinterfaces-IRConConnection) | connection |   |
| `string` | dvarName |   |
| `T` | fallbackValue |   |
| `CancellationToken` | token |   |

#### SetDvarAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/ClientTags/TagMeta.cs#L9)
```csharp
public Task<bool> SetDvarAsync(IRConConnection connection, string dvarName, object dvarValue, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IRConConnection`](./sharedlibrarycoreinterfaces-IRConConnection) | connection | RCon connection to use |
| `string` | dvarName | name of DVAR to set |
| `object` | dvarValue | value to set DVAR to |
| `CancellationToken` | token |  |

##### Summary
set value of DVAR by name

##### Returns


#### ExecuteCommandAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/ClientTags/TagMeta.cs#L11)
```csharp
public Task<string> ExecuteCommandAsync(IRConConnection connection, string command, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IRConConnection`](./sharedlibrarycoreinterfaces-IRConConnection) | connection | RCon connection to use |
| `string` | command | console command to execute |
| `CancellationToken` | token |  |

##### Summary
executes a console command on the server

##### Returns


#### GetStatusAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/ClientTags/TagMeta.cs#L11)
```csharp
public Task<IStatusResponse> GetStatusAsync(IRConConnection connection, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IRConConnection`](./sharedlibrarycoreinterfaces-IRConConnection) | connection | RCon connection to use |
| `CancellationToken` | token |  |

##### Summary
get the list of connected clients from status response

##### Returns
[IStatusResponse](./sharedlibrarycoreinterfaces-IStatusResponse)

#### GetOverrideDvarName
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/ClientTags/TagMeta.cs#L12)
```csharp
public string GetOverrideDvarName(string dvarName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | dvarName | name of dvar key |

##### Summary
retrieves the value of given dvar key if it exists in the override dict
                otherwise returns original

##### Returns


#### GetDefaultDvarValue
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/ClientTags/TagMeta.cs#L12)
```csharp
public T GetDefaultDvarValue<T>(string dvarName)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | dvarName |   |

#### OverrideTimeoutForCommand
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Server/EFServerStatistics.cs#L14)
```csharp
public Nullable<TimeSpan> OverrideTimeoutForCommand(string command)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | command | name of command being executed |

##### Summary
determines the amount of time to wait for the command to respond

##### Returns


### Properties
#### Configuration
```csharp
public IRConParserConfiguration Configuration { get; set; }
```
##### Summary
stores the RCon configuration

#### Version
```csharp
public string Version { get; }
```
##### Summary
stores the game/client specific version (usually the value of the "version" DVAR)

#### GameName
```csharp
public Game GameName { get; }
```
##### Summary
specifies the game name (usually the internal studio iteration ie: IW4, T5 etc...)

#### CanGenerateLogPath
```csharp
public bool CanGenerateLogPath { get; }
```
##### Summary
indicates if the game supports generating a log path from DVAR retrieval
                of fs_game, fs_basepath, g_log

#### Name
```csharp
public string Name { get; }
```
##### Summary
specifies the name of the parser

#### RConEngine
```csharp
public string RConEngine { get; }
```
##### Summary
specifies the type of rcon engine
                eg: COD, Source

#### IsOneLog
```csharp
public bool IsOneLog { get; }
```
##### Summary
indicates that the game does not log to the mods folder (when mod is loaded),
                but rather always to the fs_basegame directory

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
