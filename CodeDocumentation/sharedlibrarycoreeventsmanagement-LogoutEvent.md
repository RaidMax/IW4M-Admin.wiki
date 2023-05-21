# LogoutEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Management
  SharedLibraryCore.Events.Management.LogoutEvent[[LogoutEvent]]
  SharedLibraryCore.Events.Management.LoginEvent[[LoginEvent]]
  end
SharedLibraryCore.Events.Management.LoginEvent --> SharedLibraryCore.Events.Management.LogoutEvent
```

## Details
### Inheritance
 - [
`LoginEvent`
](./sharedlibrarycoreeventsmanagement-LoginEvent)

### Constructors
#### LogoutEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/PluginImporter.cs#L94)
```csharp
public LogoutEvent()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
