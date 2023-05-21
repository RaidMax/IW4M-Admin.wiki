# MatchStartEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Game
  SharedLibraryCore.Events.Game.MatchStartEvent[[MatchStartEvent]]
  SharedLibraryCore.Events.Game.GameEventV2[[GameEventV2]]
  class SharedLibraryCore.Events.Game.GameEventV2 abstractStyle;
  end
SharedLibraryCore.Events.Game.GameEventV2 --> SharedLibraryCore.Events.Game.MatchStartEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `IReadOnlyDictionary`&lt;`string`, `string`&gt; | [`SessionData`](#sessiondata) | `get, init` |

## Details
### Inheritance
 - [
`GameEventV2`
](./sharedlibrarycoreeventsgame-GameEventV2)

### Constructors
#### MatchStartEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/Game/MatchStartEvent.cs#L7)
```csharp
public MatchStartEvent()
```

### Properties
#### SessionData
```csharp
public IReadOnlyDictionary<string, string> SessionData { get; init; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
