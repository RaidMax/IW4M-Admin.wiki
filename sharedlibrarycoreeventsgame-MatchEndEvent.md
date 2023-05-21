# MatchEndEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Game
  SharedLibraryCore.Events.Game.MatchEndEvent[[MatchEndEvent]]
  SharedLibraryCore.Events.Game.GameEventV2[[GameEventV2]]
  class SharedLibraryCore.Events.Game.GameEventV2 abstractStyle;
  end
SharedLibraryCore.Events.Game.GameEventV2 --> SharedLibraryCore.Events.Game.MatchEndEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`SessionData`](#sessiondata) | `get, init` |

## Details
### Inheritance
 - [
`GameEventV2`
](./sharedlibrarycoreeventsgame-GameEventV2)

### Constructors
#### MatchEndEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/Stats/EFHitLocationCount.cs#L14)
```csharp
public MatchEndEvent()
```

### Properties
#### SessionData
```csharp
public string SessionData { get; init; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
