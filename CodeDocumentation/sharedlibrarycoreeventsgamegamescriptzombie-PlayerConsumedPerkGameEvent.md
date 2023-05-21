# PlayerConsumedPerkGameEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Game.GameScript.Zombie
  SharedLibraryCore.Events.Game.GameScript.Zombie.PlayerConsumedPerkGameEvent[[PlayerConsumedPerkGameEvent]]
  end
  subgraph SharedLibraryCore.Events.Game
  SharedLibraryCore.Events.Game.ClientGameEvent[[ClientGameEvent]]
  class SharedLibraryCore.Events.Game.ClientGameEvent abstractStyle;
  end
SharedLibraryCore.Events.Game.ClientGameEvent --> SharedLibraryCore.Events.Game.GameScript.Zombie.PlayerConsumedPerkGameEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFClient`](./datamodelsclient-EFClient) | [`Consumer`](#consumer) | `get` |
| `string` | [`PerkName`](#perkname) | `get, init` |

## Details
### Inheritance
 - [
`ClientGameEvent`
](./sharedlibrarycoreeventsgame-ClientGameEvent)

### Constructors
#### PlayerConsumedPerkGameEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/Stats/EFHitLocationCount.cs#L21)
```csharp
public PlayerConsumedPerkGameEvent()
```

### Properties
#### Consumer
```csharp
public EFClient Consumer { get; }
```

#### PerkName
```csharp
public string PerkName { get; init; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
