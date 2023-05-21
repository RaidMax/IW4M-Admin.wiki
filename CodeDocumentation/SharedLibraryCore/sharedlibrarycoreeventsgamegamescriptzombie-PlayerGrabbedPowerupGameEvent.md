# PlayerGrabbedPowerupGameEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Game.GameScript.Zombie
  SharedLibraryCore.Events.Game.GameScript.Zombie.PlayerGrabbedPowerupGameEvent[[PlayerGrabbedPowerupGameEvent]]
  end
  subgraph SharedLibraryCore.Events.Game
  SharedLibraryCore.Events.Game.ClientGameEvent[[ClientGameEvent]]
  class SharedLibraryCore.Events.Game.ClientGameEvent abstractStyle;
  end
SharedLibraryCore.Events.Game.ClientGameEvent --> SharedLibraryCore.Events.Game.GameScript.Zombie.PlayerGrabbedPowerupGameEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `EFClient` | [`Grabber`](#grabber) | `get` |
| `string` | [`PowerupName`](#powerupname) | `get, init` |

## Details
### Inheritance
 - [
`ClientGameEvent`
](./sharedlibrarycoreeventsgame-ClientGameEvent)

### Constructors
#### PlayerGrabbedPowerupGameEvent
```csharp
public PlayerGrabbedPowerupGameEvent()
```

### Properties
#### Grabber
```csharp
public EFClient Grabber { get; }
```

#### PowerupName
```csharp
public string PowerupName { get; init; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
