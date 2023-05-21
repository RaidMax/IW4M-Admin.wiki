# ClientJoinTeamEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Game
  SharedLibraryCore.Events.Game.ClientJoinTeamEvent[[ClientJoinTeamEvent]]
  SharedLibraryCore.Events.Game.ClientGameEvent[[ClientGameEvent]]
  class SharedLibraryCore.Events.Game.ClientGameEvent abstractStyle;
  end
SharedLibraryCore.Events.Game.ClientGameEvent --> SharedLibraryCore.Events.Game.ClientJoinTeamEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Nullable`&lt;`TeamType`&gt; | [`Team`](#team) | `get` |
| `string` | [`TeamName`](#teamname) | `get, init` |

## Details
### Inheritance
 - [
`ClientGameEvent`
](./sharedlibrarycoreeventsgame-ClientGameEvent)

### Constructors
#### ClientJoinTeamEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L375)
```csharp
public ClientJoinTeamEvent()
```

### Properties
#### TeamName
```csharp
public string TeamName { get; init; }
```

#### Team
```csharp
public Nullable<TeamType> Team { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
