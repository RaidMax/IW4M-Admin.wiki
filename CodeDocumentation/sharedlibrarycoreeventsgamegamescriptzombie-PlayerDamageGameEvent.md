# PlayerDamageGameEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Game.GameScript.Zombie
  SharedLibraryCore.Events.Game.GameScript.Zombie.PlayerDamageGameEvent[[PlayerDamageGameEvent]]
  end
  subgraph SharedLibraryCore.Events.Game
  SharedLibraryCore.Events.Game.ClientDamageEvent[[ClientDamageEvent]]
  end
SharedLibraryCore.Events.Game.ClientDamageEvent --> SharedLibraryCore.Events.Game.GameScript.Zombie.PlayerDamageGameEvent
```

## Details
### Inheritance
 - [
`ClientDamageEvent`
](./sharedlibrarycoreeventsgame-ClientDamageEvent)

### Constructors
#### PlayerDamageGameEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginHelper.cs#L47)
```csharp
public PlayerDamageGameEvent()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
