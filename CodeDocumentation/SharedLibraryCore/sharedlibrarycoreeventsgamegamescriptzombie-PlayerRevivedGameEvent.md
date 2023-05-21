# PlayerRevivedGameEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Game.GameScript.Zombie
  SharedLibraryCore.Events.Game.GameScript.Zombie.PlayerRevivedGameEvent[[PlayerRevivedGameEvent]]
  end
  subgraph SharedLibraryCore.Events.Game
  SharedLibraryCore.Events.Game.ClientGameEvent[[ClientGameEvent]]
  class SharedLibraryCore.Events.Game.ClientGameEvent abstractStyle;
  end
SharedLibraryCore.Events.Game.ClientGameEvent --> SharedLibraryCore.Events.Game.GameScript.Zombie.PlayerRevivedGameEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `EFClient` | [`Revived`](#revived) | `get` |
| `EFClient` | [`Reviver`](#reviver) | `get` |

## Details
### Inheritance
 - [
`ClientGameEvent`
](./sharedlibrarycoreeventsgame-ClientGameEvent)

### Constructors
#### PlayerRevivedGameEvent
```csharp
public PlayerRevivedGameEvent()
```

### Properties
#### Reviver
```csharp
public EFClient Reviver { get; }
```

#### Revived
```csharp
public EFClient Revived { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
