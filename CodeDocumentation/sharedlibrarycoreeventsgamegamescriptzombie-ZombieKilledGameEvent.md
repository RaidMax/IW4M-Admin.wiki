# ZombieKilledGameEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Game.GameScript.Zombie
  SharedLibraryCore.Events.Game.GameScript.Zombie.ZombieKilledGameEvent[[ZombieKilledGameEvent]]
  SharedLibraryCore.Events.Game.GameScript.Zombie.ZombieDamageGameEvent[[ZombieDamageGameEvent]]
  end
SharedLibraryCore.Events.Game.GameScript.Zombie.ZombieDamageGameEvent --> SharedLibraryCore.Events.Game.GameScript.Zombie.ZombieKilledGameEvent
```

## Details
### Inheritance
 - [
`ZombieDamageGameEvent`
](./sharedlibrarycoreeventsgamegamescriptzombie-ZombieDamageGameEvent)

### Constructors
#### ZombieKilledGameEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/Game/GameScript/Zombie/ZombieKilledGameEvent.cs#L5)
```csharp
public ZombieKilledGameEvent()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
