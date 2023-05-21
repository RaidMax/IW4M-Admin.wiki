# ServerValueSetRequestEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Server
  SharedLibraryCore.Events.Server.ServerValueSetRequestEvent[[ServerValueSetRequestEvent]]
  SharedLibraryCore.Events.Server.GameServerEvent[[GameServerEvent]]
  class SharedLibraryCore.Events.Server.GameServerEvent abstractStyle;
  end
SharedLibraryCore.Events.Server.GameServerEvent --> SharedLibraryCore.Events.Server.ServerValueSetRequestEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Nullable`&lt;`int`&gt; | [`DelayMs`](#delayms) | `get, init` |
| `Nullable`&lt;`int`&gt; | [`TimeoutMs`](#timeoutms) | `get, init` |
| `string` | [`Value`](#value) | `get, init` |
| `string` | [`ValueName`](#valuename) | `get, init` |

## Details
### Inheritance
 - [
`GameServerEvent`
](./sharedlibrarycoreeventsserver-GameServerEvent)

### Constructors
#### ServerValueSetRequestEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/Server/ServerValueSetRequestEvent.cs#L7)
```csharp
public ServerValueSetRequestEvent(string valueName, string value, IGameServer server)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | valueName |   |
| `string` | value |   |
| [`IGameServer`](./sharedlibrarycoreinterfaces-IGameServer) | server |   |

### Properties
#### ValueName
```csharp
public string ValueName { get; init; }
```

#### Value
```csharp
public string Value { get; init; }
```

#### DelayMs
```csharp
public Nullable<int> DelayMs { get; init; }
```

#### TimeoutMs
```csharp
public Nullable<int> TimeoutMs { get; init; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
