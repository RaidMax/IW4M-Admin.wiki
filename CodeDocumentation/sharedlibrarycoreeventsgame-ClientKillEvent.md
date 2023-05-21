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
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/Stats/EFClientStatistics.cs#L120)
```csharp
public ClientKillEvent()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
