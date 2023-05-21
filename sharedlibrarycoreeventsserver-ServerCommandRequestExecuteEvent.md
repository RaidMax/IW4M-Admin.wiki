# ServerCommandRequestExecuteEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Server
  SharedLibraryCore.Events.Server.ServerCommandRequestExecuteEvent[[ServerCommandRequestExecuteEvent]]
  SharedLibraryCore.Events.Server.GameServerEvent[[GameServerEvent]]
  class SharedLibraryCore.Events.Server.GameServerEvent abstractStyle;
  end
SharedLibraryCore.Events.Server.GameServerEvent --> SharedLibraryCore.Events.Server.ServerCommandRequestExecuteEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Command`](#command) | `get, init` |
| `Nullable`&lt;`int`&gt; | [`DelayMs`](#delayms) | `get, init` |
| `Nullable`&lt;`int`&gt; | [`TimeoutMs`](#timeoutms) | `get, init` |

## Details
### Inheritance
 - [
`GameServerEvent`
](./sharedlibrarycoreeventsserver-GameServerEvent)

### Constructors
#### ServerCommandRequestExecuteEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/Server/ServerCommandRequestExecuteEvent.cs#L7)
```csharp
public ServerCommandRequestExecuteEvent(string command, IGameServer server)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | command |   |
| [`IGameServer`](./sharedlibrarycoreinterfaces-IGameServer) | server |   |

### Properties
#### Command
```csharp
public string Command { get; init; }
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
