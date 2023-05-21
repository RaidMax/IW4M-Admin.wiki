# ServerValueSetCompleteEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Server
  SharedLibraryCore.Events.Server.ServerValueSetCompleteEvent[[ServerValueSetCompleteEvent]]
  SharedLibraryCore.Events.Server.GameServerEvent[[GameServerEvent]]
  class SharedLibraryCore.Events.Server.GameServerEvent abstractStyle;
  end
SharedLibraryCore.Events.Server.GameServerEvent --> SharedLibraryCore.Events.Server.ServerValueSetCompleteEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`Success`](#success) | `get, init` |
| `string` | [`Value`](#value) | `get, set` |
| `string` | [`ValueName`](#valuename) | `get, init` |

## Details
### Inheritance
 - [
`GameServerEvent`
](./sharedlibrarycoreeventsserver-GameServerEvent)

### Constructors
#### ServerValueSetCompleteEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/Stats/EFClientRankingHistory.cs#L25)
```csharp
public ServerValueSetCompleteEvent()
```

### Properties
#### Success
```csharp
public bool Success { get; init; }
```

#### ValueName
```csharp
public string ValueName { get; init; }
```

#### Value
```csharp
public string Value { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
