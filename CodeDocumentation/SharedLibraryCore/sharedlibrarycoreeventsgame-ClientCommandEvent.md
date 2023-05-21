# ClientCommandEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Game
  SharedLibraryCore.Events.Game.ClientCommandEvent[[ClientCommandEvent]]
  SharedLibraryCore.Events.Game.ClientMessageEvent[[ClientMessageEvent]]
  end
SharedLibraryCore.Events.Game.ClientMessageEvent --> SharedLibraryCore.Events.Game.ClientCommandEvent
```

## Details
### Inheritance
 - [
`ClientMessageEvent`
](./sharedlibrarycoreeventsgame-ClientMessageEvent)

### Constructors
#### ClientCommandEvent
```csharp
public ClientCommandEvent()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
