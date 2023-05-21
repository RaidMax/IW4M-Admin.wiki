# ManagementEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Management
  SharedLibraryCore.Events.Management.ManagementEvent[[ManagementEvent]]
  end
  subgraph SharedLibraryCore.Events
  SharedLibraryCore.Events.CoreEvent[[CoreEvent]]
  class SharedLibraryCore.Events.CoreEvent abstractStyle;
  end
SharedLibraryCore.Events.CoreEvent --> SharedLibraryCore.Events.Management.ManagementEvent
```

## Details
### Inheritance
 - [
`CoreEvent`
](./sharedlibrarycoreevents-CoreEvent)

### Constructors
#### ManagementEvent
```csharp
public ManagementEvent()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
