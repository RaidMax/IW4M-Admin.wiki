# ClientKillEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Game
  SharedLibraryCore.Events.Game.ClientKillEvent[[ClientKillEvent]]
  SharedLibraryCore.Events.Game.ClientDamageEvent[[ClientDamageEvent]]
  end
SharedLibraryCore.Events.Game.ClientDamageEvent --> SharedLibraryCore.Events.Game.ClientKillEvent
```

## Details
### Inheritance
 - [
`ClientDamageEvent`
](./sharedlibrarycoreeventsgame-ClientDamageEvent)

### Constructors
#### ClientKillEvent
```csharp
public ClientKillEvent()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
