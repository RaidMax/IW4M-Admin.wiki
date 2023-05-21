# ConnectionInterruptEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Server
  SharedLibraryCore.Events.Server.ConnectionInterruptEvent[[ConnectionInterruptEvent]]
  SharedLibraryCore.Events.Server.GameServerEvent[[GameServerEvent]]
  class SharedLibraryCore.Events.Server.GameServerEvent abstractStyle;
  end
SharedLibraryCore.Events.Server.GameServerEvent --> SharedLibraryCore.Events.Server.ConnectionInterruptEvent
```

## Details
### Inheritance
 - [
`GameServerEvent`
](./sharedlibrarycoreeventsserver-GameServerEvent)

### Constructors
#### ConnectionInterruptEvent
```csharp
public ConnectionInterruptEvent()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
