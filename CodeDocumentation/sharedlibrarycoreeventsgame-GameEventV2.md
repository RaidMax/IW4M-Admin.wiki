# GameEventV2 `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Game
  SharedLibraryCore.Events.Game.GameEventV2[[GameEventV2]]
  class SharedLibraryCore.Events.Game.GameEventV2 abstractStyle;
  end
  subgraph SharedLibraryCore
  SharedLibraryCore.GameEvent[[GameEvent]]
  end
SharedLibraryCore.GameEvent --> SharedLibraryCore.Events.Game.GameEventV2
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`IGameServer`](./sharedlibrarycoreinterfaces-IGameServer) | [`Server`](#server) | `get` |

## Details
### Inheritance
 - [
`GameEvent`
](./sharedlibrarycore-GameEvent)

### Constructors
#### GameEventV2
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/Stats/EFClientStatistics.cs#L125)
```csharp
protected GameEventV2()
```

### Properties
#### Server
```csharp
public IGameServer Server { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
