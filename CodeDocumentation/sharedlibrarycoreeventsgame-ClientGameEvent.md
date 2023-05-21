# ClientGameEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Game
  SharedLibraryCore.Events.Game.ClientGameEvent[[ClientGameEvent]]
  class SharedLibraryCore.Events.Game.ClientGameEvent abstractStyle;
  SharedLibraryCore.Events.Game.GameEventV2[[GameEventV2]]
  class SharedLibraryCore.Events.Game.GameEventV2 abstractStyle;
  end
SharedLibraryCore.Events.Game.GameEventV2 --> SharedLibraryCore.Events.Game.ClientGameEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | [`Client`](#client) | `get` |
| `string` | [`ClientName`](#clientname) | `get, init` |
| `string` | [`ClientNetworkId`](#clientnetworkid) | `get, init` |
| `int` | [`ClientSlotNumber`](#clientslotnumber) | `get, init` |

## Details
### Inheritance
 - [
`GameEventV2`
](./sharedlibrarycoreeventsgame-GameEventV2)

### Constructors
#### ClientGameEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L339)
```csharp
protected ClientGameEvent()
```

### Properties
#### ClientName
```csharp
public string ClientName { get; init; }
```

#### ClientNetworkId
```csharp
public string ClientNetworkId { get; init; }
```

#### ClientSlotNumber
```csharp
public int ClientSlotNumber { get; init; }
```

#### Client
```csharp
public EFClient Client { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
