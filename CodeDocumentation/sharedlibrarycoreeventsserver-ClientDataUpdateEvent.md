# ClientDataUpdateEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Server
  SharedLibraryCore.Events.Server.ClientDataUpdateEvent[[ClientDataUpdateEvent]]
  SharedLibraryCore.Events.Server.GameServerEvent[[GameServerEvent]]
  class SharedLibraryCore.Events.Server.GameServerEvent abstractStyle;
  end
SharedLibraryCore.Events.Server.GameServerEvent --> SharedLibraryCore.Events.Server.ClientDataUpdateEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `IReadOnlyCollection`&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)&gt; | [`Clients`](#clients) | `get, init` |

## Details
### Inheritance
 - [
`GameServerEvent`
](./sharedlibrarycoreeventsserver-GameServerEvent)

### Constructors
#### ClientDataUpdateEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/CoreEventHandler.cs#L16707566)
```csharp
public ClientDataUpdateEvent()
```

### Properties
#### Clients
```csharp
public IReadOnlyCollection<EFClient> Clients { get; init; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
