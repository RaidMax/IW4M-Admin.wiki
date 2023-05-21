# ServerValueReceiveEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Server
  SharedLibraryCore.Events.Server.ServerValueReceiveEvent[[ServerValueReceiveEvent]]
  SharedLibraryCore.Events.Server.GameServerEvent[[GameServerEvent]]
  class SharedLibraryCore.Events.Server.GameServerEvent abstractStyle;
  end
SharedLibraryCore.Events.Server.GameServerEvent --> SharedLibraryCore.Events.Server.ServerValueReceiveEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`Dvar`](./sharedlibrarycore-DvarT)&lt;`string`&gt; | [`Response`](#response) | `get, init` |
| `bool` | [`Success`](#success) | `get, init` |

## Details
### Inheritance
 - [
`GameServerEvent`
](./sharedlibrarycoreeventsserver-GameServerEvent)

### Constructors
#### ServerValueReceiveEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/Stats/EFClientHitStatistic.cs#L89)
```csharp
public ServerValueReceiveEvent()
```

### Properties
#### Response
```csharp
public Dvar<string> Response { get; init; }
```

#### Success
```csharp
public bool Success { get; init; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
