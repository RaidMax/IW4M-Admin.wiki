# ClientExitMatchEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Game
  SharedLibraryCore.Events.Game.ClientExitMatchEvent[[ClientExitMatchEvent]]
  SharedLibraryCore.Events.Game.ClientGameEvent[[ClientGameEvent]]
  class SharedLibraryCore.Events.Game.ClientGameEvent abstractStyle;
  end
SharedLibraryCore.Events.Game.ClientGameEvent --> SharedLibraryCore.Events.Game.ClientExitMatchEvent
```

## Details
### Inheritance
 - [
`ClientGameEvent`
](./sharedlibrarycoreeventsgame-ClientGameEvent)

### Constructors
#### ClientExitMatchEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L380)
```csharp
public ClientExitMatchEvent()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
