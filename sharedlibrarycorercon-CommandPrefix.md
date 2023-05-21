# CommandPrefix `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.RCon
  SharedLibraryCore.RCon.CommandPrefix[[CommandPrefix]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Ban`](#ban) | `get, set` |
| `string` | [`Kick`](#kick) | `get, set` |
| `string` | [`RConCommand`](#rconcommand) | `get, set` |
| `string` | [`RConGetDvar`](#rcongetdvar) | `get, set` |
| `string` | [`RConGetInfo`](#rcongetinfo) | `get, set` |
| `string` | [`RConGetStatus`](#rcongetstatus) | `get, set` |
| `string` | [`RConResponse`](#rconresponse) | `get, set` |
| `string` | [`RConSetDvar`](#rconsetdvar) | `get, set` |
| `string` | [`RconGetInfoResponseHeader`](#rcongetinforesponseheader) | `get, set` |
| `string` | [`Say`](#say) | `get, set` |
| `string` | [`Set`](#set) | `get, set` |
| `string` | [`Tell`](#tell) | `get, set` |
| `string` | [`TempBan`](#tempban) | `get, set` |
| `string` | [`Unban`](#unban) | `get, set` |

## Details
### Constructors
#### CommandPrefix
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginWebRequest.cs#L5)
```csharp
public CommandPrefix()
```

### Properties
#### Tell
```csharp
public string Tell { get; set; }
```

#### Say
```csharp
public string Say { get; set; }
```

#### Set
```csharp
public string Set { get; set; }
```

#### Kick
```csharp
public string Kick { get; set; }
```

#### Ban
```csharp
public string Ban { get; set; }
```

#### Unban
```csharp
public string Unban { get; set; }
```

#### TempBan
```csharp
public string TempBan { get; set; }
```

#### RConCommand
```csharp
public string RConCommand { get; set; }
```

#### RConGetDvar
```csharp
public string RConGetDvar { get; set; }
```

#### RConSetDvar
```csharp
public string RConSetDvar { get; set; }
```

#### RConGetStatus
```csharp
public string RConGetStatus { get; set; }
```

#### RConGetInfo
```csharp
public string RConGetInfo { get; set; }
```

#### RConResponse
```csharp
public string RConResponse { get; set; }
```

#### RconGetInfoResponseHeader
```csharp
public string RconGetInfoResponseHeader { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
