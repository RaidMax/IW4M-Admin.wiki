# ClientExecuteCommandEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Management
  SharedLibraryCore.Events.Management.ClientExecuteCommandEvent[[ClientExecuteCommandEvent]]
  SharedLibraryCore.Events.Management.ClientStateEvent[[ClientStateEvent]]
  class SharedLibraryCore.Events.Management.ClientStateEvent abstractStyle;
  end
SharedLibraryCore.Events.Management.ClientStateEvent --> SharedLibraryCore.Events.Management.ClientExecuteCommandEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`IManagerCommand`](./sharedlibrarycoreinterfaces-IManagerCommand) | [`Command`](#command) | `get, init` |
| `string` | [`CommandText`](#commandtext) | `get, init` |

## Details
### Inheritance
 - [
`ClientStateEvent`
](./sharedlibrarycoreeventsmanagement-ClientStateEvent)

### Constructors
#### ClientExecuteCommandEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/Stats/EFClientRatingHistory.cs#L14)
```csharp
public ClientExecuteCommandEvent()
```

### Properties
#### Command
```csharp
public IManagerCommand Command { get; init; }
```

#### CommandText
```csharp
public string CommandText { get; init; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
