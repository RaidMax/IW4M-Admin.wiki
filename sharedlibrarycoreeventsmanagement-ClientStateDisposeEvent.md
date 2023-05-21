# ClientStateDisposeEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Management
  SharedLibraryCore.Events.Management.ClientStateDisposeEvent[[ClientStateDisposeEvent]]
  SharedLibraryCore.Events.Management.ClientStateEvent[[ClientStateEvent]]
  class SharedLibraryCore.Events.Management.ClientStateEvent abstractStyle;
  end
SharedLibraryCore.Events.Management.ClientStateEvent --> SharedLibraryCore.Events.Management.ClientStateDisposeEvent
```

## Details
### Inheritance
 - [
`ClientStateEvent`
](./sharedlibrarycoreeventsmanagement-ClientStateEvent)

### Constructors
#### ClientStateDisposeEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/Stats/EFClientStatistics.cs#L32)
```csharp
public ClientStateDisposeEvent()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
