# LoginEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Management
  SharedLibraryCore.Events.Management.LoginEvent[[LoginEvent]]
  SharedLibraryCore.Events.Management.ManagementEvent[[ManagementEvent]]
  end
SharedLibraryCore.Events.Management.ManagementEvent --> SharedLibraryCore.Events.Management.LoginEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`EntityId`](#entityid) | `get, init` |
| `string` | [`Identifier`](#identifier) | `get, init` |
| `LoginSourceType` | [`LoginSource`](#loginsource) | `get, init` |

## Details
### Inheritance
 - [
`ManagementEvent`
](./sharedlibrarycoreeventsmanagement-ManagementEvent)

### Nested types
#### Enums
 - `LoginSourceType`

### Constructors
#### LoginEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/PluginImporter.cs#L94)
```csharp
public LoginEvent()
```

### Properties
#### EntityId
```csharp
public string EntityId { get; init; }
```

#### Identifier
```csharp
public string Identifier { get; init; }
```

#### LoginSource
```csharp
public LoginSourceType LoginSource { get; init; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
