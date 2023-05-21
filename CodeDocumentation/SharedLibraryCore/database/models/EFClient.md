# EFClient `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Database.Models
  SharedLibraryCore.Database.Models.EFClient[[EFClient]]
  end
  subgraph Data.Models.Client
  Data.Models.Client.EFClient[[EFClient]]
  end
Data.Models.Client.EFClient --> SharedLibraryCore.Database.Models.EFClient
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`CleanedName`](#cleanedname) | `get` |
| `int` | [`ClientNumber`](#clientnumber) | `get, set` |
| [`ClientPermission`](../../localization/ClientPermission.md) | [`ClientPermission`](#clientpermission) | `get` |
| `int` | [`ConnectionLength`](#connectionlength) | `get` |
| `DateTime` | [`ConnectionTime`](#connectiontime) | `get, set` |
| [`Server`](../../Server.md) | [`CurrentServer`](#currentserver) | `get, set` |
| `string` | [`GuidString`](#guidstring) | `get` |
| `Nullable`&lt;`int`&gt; | [`IPAddress`](#ipaddress) | `get, set` |
| `string` | [`IPAddressString`](#ipaddressstring) | `get` |
| `bool` | [`IsBot`](#isbot) | `get` |
| `bool` | [`IsIngame`](#isingame) | `get` |
| `bool` | [`IsZombieClient`](#iszombieclient) | `get` |
| `IDictionary`&lt;`int`, `long`&gt; | [`LinkedAccounts`](#linkedaccounts) | `get, set` |
| `string` | [`Name`](#name) | `get, set` |
| `int` | [`Ping`](#ping) | `get, set` |
| `int` | [`Score`](#score) | `get, set` |
| `ClientState` | [`State`](#state) | `get, set` |
| `string` | [`Tag`](#tag) | `get, set` |
| `TeamType` | [`Team`](#team) | `get, set` |
| `string` | [`TeamName`](#teamname) | `get, set` |
| `int` | [`TemporalClientNumber`](#temporalclientnumber) | `get` |
| `int` | [`Warnings`](#warnings) | `get, set` |
| `string` | [`XuidString`](#xuidstring) | `get` |

### Methods
#### Protected  methods
| Returns | Name |
| --- | --- |
| `void` | [`Finalize`](#finalize)() |

#### Public  methods
| Returns | Name |
| --- | --- |
| [`GameEvent`](../../GameEvent.md) | [`Ban`](#ban)(`string` banReason, [`EFClient`](sharedlibrarycore/database/models/EFClient.md) sender, `bool` isEvade)<br>permanently ban a client |
| `Task`&lt;`bool`&gt; | [`CanConnect`](#canconnect)(`Nullable`&lt;`int`&gt; ipAddress, `bool` enableImplicitLinking) |
| `bool` | [`Equals`](#equals)(`object` obj) |
| [`GameEvent`](../../GameEvent.md) | [`Flag`](#flag)(`string` flagReason, [`EFClient`](sharedlibrarycore/database/models/EFClient.md) sender, `Nullable`&lt;`TimeSpan`&gt; flagLength) |
| `int` | [`GetHashCode`](#gethashcode)() |
| `bool` | [`IsAbleToConnectSimple`](#isabletoconnectsimple)()<br>Handles any client related logic on connection |
| [`GameEvent`](../../GameEvent.md) | [`Kick`](#kick-12)(`...`)<br>kick a client for the given reason |
| `Task` | [`Lock`](#lock)() |
| `Task` | [`OnDisconnect`](#ondisconnect)() |
| `Task` | [`OnJoin`](#onjoin)(`Nullable`&lt;`int`&gt; ipAddress, `bool` enableImplicitLinking) |
| [`GameEvent`](../../GameEvent.md) | [`Report`](#report)(`string` reportReason, [`EFClient`](sharedlibrarycore/database/models/EFClient.md) sender)<br>report a client for a given reason |
| [`GameEvent`](../../GameEvent.md) | [`SetLevel`](#setlevel)(`Permission` newPermission, [`EFClient`](sharedlibrarycore/database/models/EFClient.md) sender) |
| [`GameEvent`](../../GameEvent.md) | [`Tell`](#tell-12)(`...`)<br>send a message directly to the connected client |
| `Task` | [`TellAsync`](#tellasync)(`IEnumerable`&lt;`string`&gt; messages, `CancellationToken` token) |
| [`GameEvent`](../../GameEvent.md) | [`TempBan`](#tempban)(`string` tempbanReason, `TimeSpan` banLength, [`EFClient`](sharedlibrarycore/database/models/EFClient.md) sender)<br>temporarily ban a client for the given time span |
| `string` | [`ToString`](#tostring)() |
| [`GameEvent`](../../GameEvent.md) | [`Unban`](#unban)(`string` unbanReason, [`EFClient`](sharedlibrarycore/database/models/EFClient.md) sender)<br>unban a client |
| [`GameEvent`](../../GameEvent.md) | [`Unflag`](#unflag)(`string` unflagReason, [`EFClient`](sharedlibrarycore/database/models/EFClient.md) sender)<br>unflag a client for a given reason |
| `void` | [`Unlock`](#unlock)() |
| `void` | [`UpdateTeam`](#updateteam)(`string` newTeam) |
| [`GameEvent`](../../GameEvent.md) | [`Warn`](#warn)(`string` warnReason, [`EFClient`](sharedlibrarycore/database/models/EFClient.md) sender)<br>warn a client with given reason |
| [`GameEvent`](../../GameEvent.md) | [`WarnClear`](#warnclear)([`EFClient`](sharedlibrarycore/database/models/EFClient.md) sender)<br>clear all warnings for a client |

## Details
### Inheritance
 - [
`EFClient`
](../../../data/models/client/EFClient.md)

### Nested types
#### Enums
 - `ClientState`
 - `TeamType`

### Constructors
#### EFClient
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginWebRequest.cs#L6)
```csharp
public EFClient()
```

### Methods
#### Finalize
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/GeoLocationResult.cs#L10)
```csharp
protected override void Finalize()
```

#### ToString
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/GeoLocationResult.cs#L10)
```csharp
public override string ToString()
```

#### Tell [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/GeoLocationResult.cs#L11)
```csharp
public GameEvent Tell(string message)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | message | message content to send to client |

##### Summary
send a message directly to the connected client

#### Tell [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/GeoLocationResult.cs#L11)
```csharp
public void Tell(IEnumerable<string> messages)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IEnumerable`&lt;`string`&gt; | messages |   |

#### TellAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/GeoLocationResult.cs#L12)
```csharp
public async Task TellAsync(IEnumerable<string> messages, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IEnumerable`&lt;`string`&gt; | messages |   |
| `CancellationToken` | token |   |

#### Warn
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/GeoLocationResult.cs#L12)
```csharp
public GameEvent Warn(string warnReason, EFClient sender)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | warnReason | reason for warn |
| [`EFClient`](sharedlibrarycore/database/models/EFClient.md) | sender | client performing the warn |

##### Summary
warn a client with given reason

#### WarnClear
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L246)
```csharp
public GameEvent WarnClear(EFClient sender)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFClient`](sharedlibrarycore/database/models/EFClient.md) | sender | client performing the warn clear |

##### Summary
clear all warnings for a client

##### Returns


#### Report
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/GeoLocationService.cs#L13)
```csharp
public GameEvent Report(string reportReason, EFClient sender)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | reportReason | reason for the report |
| [`EFClient`](sharedlibrarycore/database/models/EFClient.md) | sender | client performing the report |

##### Summary
report a client for a given reason

##### Returns


#### Flag
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/GeoLocationService.cs#L19)
```csharp
public GameEvent Flag(string flagReason, EFClient sender, Nullable<TimeSpan> flagLength)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | flagReason |   |
| [`EFClient`](sharedlibrarycore/database/models/EFClient.md) | sender |   |
| `Nullable`&lt;`TimeSpan`&gt; | flagLength |   |

#### Unflag
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/InteractionRegistration.cs#L22)
```csharp
public GameEvent Unflag(string unflagReason, EFClient sender)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | unflagReason | reason to unflag a player for |
| [`EFClient`](sharedlibrarycore/database/models/EFClient.md) | sender | client performing the unflag |

##### Summary
unflag a client for a given reason

##### Returns
game event for the un flug

#### Kick [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/InteractionRegistration.cs#L16707566)
```csharp
public GameEvent Kick(string kickReason, EFClient sender)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | kickReason | reason to kick for |
| [`EFClient`](sharedlibrarycore/database/models/EFClient.md) | sender | client performing the kick |

##### Summary
kick a client for the given reason

#### Kick [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/InteractionRegistration.cs#L62)
```csharp
public GameEvent Kick(string kickReason, EFClient sender, EFPenalty originalPenalty)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | kickReason | reason to kick for |
| [`EFClient`](sharedlibrarycore/database/models/EFClient.md) | sender | client performing the kick |
| [`EFPenalty`](../../../data/models/EFPenalty.md) | originalPenalty | original client penalty |

##### Summary
kick a client for the given reason

#### TempBan
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/InteractionRegistration.cs#L76)
```csharp
public GameEvent TempBan(string tempbanReason, TimeSpan banLength, EFClient sender)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | tempbanReason | reason for the temp ban |
| `TimeSpan` | banLength | how long the temp ban lasts |
| [`EFClient`](sharedlibrarycore/database/models/EFClient.md) | sender | client performing the tempban |

##### Summary
temporarily ban a client for the given time span

#### Ban
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L452)
```csharp
public GameEvent Ban(string banReason, EFClient sender, bool isEvade)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | banReason | reason for the ban |
| [`EFClient`](sharedlibrarycore/database/models/EFClient.md) | sender | client performing the ban |
| `bool` | isEvade | obsolete |

##### Summary
permanently ban a client

#### Unban
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L487)
```csharp
public GameEvent Unban(string unbanReason, EFClient sender)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | unbanReason | reason for the unban |
| [`EFClient`](sharedlibrarycore/database/models/EFClient.md) | sender | client performing the unban |

##### Summary
unban a client

##### Returns


#### SetLevel
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L515)
```csharp
public GameEvent SetLevel(Permission newPermission, EFClient sender)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Permission` | newPermission |   |
| [`EFClient`](sharedlibrarycore/database/models/EFClient.md) | sender |   |

#### IsAbleToConnectSimple
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/LogPathGeneratorInfo.cs#L14)
```csharp
public bool IsAbleToConnectSimple()
```
##### Summary
Handles any client related logic on connection

#### OnDisconnect
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/LogPathGeneratorInfo.cs#L14)
```csharp
public async Task OnDisconnect()
```

#### OnJoin
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/LogPathGeneratorInfo.cs#L20)
```csharp
public async Task OnJoin(Nullable<int> ipAddress, bool enableImplicitLinking)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Nullable`&lt;`int`&gt; | ipAddress |   |
| `bool` | enableImplicitLinking |   |

#### CanConnect
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/LogPathGeneratorInfo.cs#L20)
```csharp
public async Task<bool> CanConnect(Nullable<int> ipAddress, bool enableImplicitLinking)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Nullable`&lt;`int`&gt; | ipAddress |   |
| `bool` | enableImplicitLinking |   |

#### UpdateTeam
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/LogPathGeneratorInfo.cs#L26)
```csharp
public void UpdateTeam(string newTeam)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | newTeam |   |

#### Lock
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/LogPathGeneratorInfo.cs#L26)
```csharp
public async Task Lock()
```

#### Unlock
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/LogPathGeneratorInfo.cs#L32)
```csharp
public void Unlock()
```

#### Equals
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/LogPathGeneratorInfo.cs#L32)
```csharp
public override bool Equals(object obj)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | obj |   |

#### GetHashCode
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/LogPathGeneratorInfo.cs#L38)
```csharp
public override int GetHashCode()
```

### Properties
#### Name
```csharp
public virtual string Name { get; set; }
```

#### CleanedName
```csharp
public string CleanedName { get; }
```

#### IPAddress
```csharp
public virtual Nullable<int> IPAddress { get; set; }
```

#### IPAddressString
```csharp
public string IPAddressString { get; }
```

#### IsIngame
```csharp
public bool IsIngame { get; }
```

#### LinkedAccounts
```csharp
public virtual IDictionary<int, long> LinkedAccounts { get; set; }
```

#### ClientNumber
```csharp
public int ClientNumber { get; set; }
```

#### Ping
```csharp
public int Ping { get; set; }
```

#### Warnings
```csharp
public int Warnings { get; set; }
```

#### ConnectionTime
```csharp
public DateTime ConnectionTime { get; set; }
```

#### ConnectionLength
```csharp
public int ConnectionLength { get; }
```

#### CurrentServer
```csharp
public Server CurrentServer { get; set; }
```

#### Score
```csharp
public int Score { get; set; }
```

#### IsBot
```csharp
public bool IsBot { get; }
```

#### IsZombieClient
```csharp
public bool IsZombieClient { get; }
```

#### XuidString
```csharp
public string XuidString { get; }
```

#### GuidString
```csharp
public string GuidString { get; }
```

#### State
```csharp
public ClientState State { get; set; }
```

#### Team
```csharp
public TeamType Team { get; set; }
```

#### TeamName
```csharp
public string TeamName { get; set; }
```

#### ClientPermission
```csharp
public ClientPermission ClientPermission { get; }
```

#### Tag
```csharp
public string Tag { get; set; }
```

#### TemporalClientNumber
```csharp
public int TemporalClientNumber { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
