# PlayerKilledGameEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Game.GameScript.Zombie
  SharedLibraryCore.Events.Game.GameScript.Zombie.PlayerKilledGameEvent[[PlayerKilledGameEvent]]
  SharedLibraryCore.Events.Game.GameScript.Zombie.PlayerDamageGameEvent[[PlayerDamageGameEvent]]
  end
SharedLibraryCore.Events.Game.GameScript.Zombie.PlayerDamageGameEvent --> SharedLibraryCore.Events.Game.GameScript.Zombie.PlayerKilledGameEvent
```

## Details
### Inheritance
 - [
`PlayerDamageGameEvent`
](./sharedlibrarycoreeventsgamegamescriptzombie-PlayerDamageGameEvent)

### Constructors
#### PlayerKilledGameEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/Game/GameScript/Zombie/PlayerKilledGameEvent.cs#L5)
```csharp
public PlayerKilledGameEvent()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
