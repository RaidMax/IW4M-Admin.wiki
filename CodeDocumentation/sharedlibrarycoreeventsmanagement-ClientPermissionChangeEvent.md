# ClientPermissionChangeEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Management
  SharedLibraryCore.Events.Management.ClientPermissionChangeEvent[[ClientPermissionChangeEvent]]
  SharedLibraryCore.Events.Management.ClientStateEvent[[ClientStateEvent]]
  class SharedLibraryCore.Events.Management.ClientStateEvent abstractStyle;
  end
SharedLibraryCore.Events.Management.ClientStateEvent --> SharedLibraryCore.Events.Management.ClientPermissionChangeEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Permission` | [`NewPermission`](#newpermission) | `get, init` |
| `Permission` | [`OldPermission`](#oldpermission) | `get, init` |

## Details
### Inheritance
 - [
`ClientStateEvent`
](./sharedlibrarycoreeventsmanagement-ClientStateEvent)

### Constructors
#### ClientPermissionChangeEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/QueryHelpers/ClientResourceQueryHelper.cs#L170)
```csharp
public ClientPermissionChangeEvent()
```

### Properties
#### OldPermission
```csharp
public Permission OldPermission { get; init; }
```

#### NewPermission
```csharp
public Permission NewPermission { get; init; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
