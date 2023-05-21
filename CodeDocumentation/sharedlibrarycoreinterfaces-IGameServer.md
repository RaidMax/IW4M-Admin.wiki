# IGameServer `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IGameServer[[IGameServer]]
  class SharedLibraryCore.Interfaces.IGameServer interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `IReadOnlyList`&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)&gt; | [`ConnectedClients`](#connectedclients)<br>List of connected clients | `get` |
| `Game` | [`GameCode`](#gamecode)<br>Game code corresponding to the development studio project | `get` |
| `string` | [`GamePassword`](#gamepassword)<br>Game password (required to join) | `get` |
| `string` | [`Gametype`](#gametype)<br>Current gametype | `get` |
| `string` | [`Id`](#id)<br>Unique identifier for the server (typically ip:port) | `get` |
| `bool` | [`IsLegacyGameIntegrationEnabled`](#islegacygameintegrationenabled)<br>Indicates if the anticheat/custom callbacks/live radar integration is enabled | `get` |
| `long` | [`LegacyDatabaseId`](#legacydatabaseid)<br>Database id for EFServer table and references | `get` |
| `string` | [`ListenAddress`](#listenaddress)<br>Network address the server is listening on | `get` |
| `int` | [`ListenPort`](#listenport)<br>Network port the server is listening on | `get` |
| [`Map`](./sharedlibrarycore-Map) | [`Map`](#map)<br>Current map the game server is running | `get` |
| `Nullable`&lt;`DateTime`&gt; | [`MatchEndTime`](#matchendtime)<br>Time the most recent match ended | `get` |
| `Nullable`&lt;`DateTime`&gt; | [`MatchStartTime`](#matchstarttime)<br>Time the current match started | `get` |
| `int` | [`PrivateClientSlots`](#privateclientslots)<br>Number of private client slots | `get` |
| `string` | [`ServerName`](#servername)<br>Name of the server (hostname) | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`string``[]`&gt; | [`ExecuteCommandAsync`](#executecommandasync)(`string` command, `CancellationToken` token)<br>Execute a server command |
| `Task` | [`Kick`](#kick)(`string` reason, [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) target, [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) origin, [`EFPenalty`](./datamodels-EFPenalty) previousPenalty)<br>kicks target on behalf of origin for given reason |
| `Task` | [`SetDvarAsync`](#setdvarasync)(`string` name, `object` value, `CancellationToken` token)<br>Set value for server dvar |

## Details
### Methods
#### Kick
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFPenaltyIdentifier.cs#L10)
```csharp
public Task Kick(string reason, EFClient target, EFClient origin, EFPenalty previousPenalty)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | reason | reason client is being kicked |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | target | client to kick |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | origin | source of kick action |
| [`EFPenalty`](./datamodels-EFPenalty) | previousPenalty | previous penalty the kick is occuring for (if applicable) |

##### Summary
kicks target on behalf of origin for given reason

##### Returns


#### ExecuteCommandAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFPenaltyIdentifier.cs#L12)
```csharp
public Task<string> ExecuteCommandAsync(string command, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | command | Server command to execute |
| `CancellationToken` | token | CancellationToken |

##### Summary
Execute a server command

##### Returns
Collection of console command output lines

#### SetDvarAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFPenaltyIdentifier.cs#L12)
```csharp
public Task SetDvarAsync(string name, object value, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name | Name of the server value to set |
| `object` | value | Value of the server value |
| `CancellationToken` | token | CancellationToken |

##### Summary
Set value for server dvar

##### Returns


### Properties
#### MatchEndTime
```csharp
public Nullable<DateTime> MatchEndTime { get; }
```
##### Summary
Time the most recent match ended

#### MatchStartTime
```csharp
public Nullable<DateTime> MatchStartTime { get; }
```
##### Summary
Time the current match started

#### ConnectedClients
```csharp
public IReadOnlyList<EFClient> ConnectedClients { get; }
```
##### Summary
List of connected clients

#### GameCode
```csharp
public Game GameCode { get; }
```
##### Summary
Game code corresponding to the development studio project

#### IsLegacyGameIntegrationEnabled
```csharp
public bool IsLegacyGameIntegrationEnabled { get; }
```
##### Summary
Indicates if the anticheat/custom callbacks/live radar integration is enabled

#### Id
```csharp
public string Id { get; }
```
##### Summary
Unique identifier for the server (typically ip:port)

#### ListenAddress
```csharp
public string ListenAddress { get; }
```
##### Summary
Network address the server is listening on

#### ListenPort
```csharp
public int ListenPort { get; }
```
##### Summary
Network port the server is listening on

#### ServerName
```csharp
public string ServerName { get; }
```
##### Summary
Name of the server (hostname)

#### Gametype
```csharp
public string Gametype { get; }
```
##### Summary
Current gametype

#### GamePassword
```csharp
public string GamePassword { get; }
```
##### Summary
Game password (required to join)

#### PrivateClientSlots
```csharp
public int PrivateClientSlots { get; }
```
##### Summary
Number of private client slots

#### Map
```csharp
public Map Map { get; }
```
##### Summary
Current map the game server is running

#### LegacyDatabaseId
```csharp
public long LegacyDatabaseId { get; }
```
##### Summary
Database id for EFServer table and references

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
