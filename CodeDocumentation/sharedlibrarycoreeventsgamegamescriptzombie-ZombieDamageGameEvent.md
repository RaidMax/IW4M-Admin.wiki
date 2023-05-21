# ZombieDamageGameEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Game.GameScript.Zombie
  SharedLibraryCore.Events.Game.GameScript.Zombie.ZombieDamageGameEvent[[ZombieDamageGameEvent]]
  end
  subgraph SharedLibraryCore.Events.Game
  SharedLibraryCore.Events.Game.ClientDamageEvent[[ClientDamageEvent]]
  end
SharedLibraryCore.Events.Game.ClientDamageEvent --> SharedLibraryCore.Events.Game.GameScript.Zombie.ZombieDamageGameEvent
```

## Details
### Inheritance
 - [
`ClientDamageEvent`
](./sharedlibrarycoreeventsgame-ClientDamageEvent)

### Constructors
#### ZombieDamageGameEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginV2.cs#L52)
```csharp
public ZombieDamageGameEvent()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
