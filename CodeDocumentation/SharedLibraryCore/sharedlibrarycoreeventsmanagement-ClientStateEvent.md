# ClientStateEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Management
  SharedLibraryCore.Events.Management.ClientStateEvent[[ClientStateEvent]]
  class SharedLibraryCore.Events.Management.ClientStateEvent abstractStyle;
  SharedLibraryCore.Events.Management.ManagementEvent[[ManagementEvent]]
  end
SharedLibraryCore.Events.Management.ManagementEvent --> SharedLibraryCore.Events.Management.ClientStateEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | [`Client`](#client) | `get, init` |

## Details
### Inheritance
 - [
`ManagementEvent`
](./sharedlibrarycoreeventsmanagement-ManagementEvent)

### Constructors
#### ClientStateEvent
```csharp
protected ClientStateEvent()
```

### Properties
#### Client
```csharp
public EFClient Client { get; init; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
