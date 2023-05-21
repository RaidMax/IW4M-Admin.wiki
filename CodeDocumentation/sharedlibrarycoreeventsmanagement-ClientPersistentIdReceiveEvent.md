# ClientPersistentIdReceiveEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Management
  SharedLibraryCore.Events.Management.ClientPersistentIdReceiveEvent[[ClientPersistentIdReceiveEvent]]
  SharedLibraryCore.Events.Management.ClientStateEvent[[ClientStateEvent]]
  class SharedLibraryCore.Events.Management.ClientStateEvent abstractStyle;
  end
SharedLibraryCore.Events.Management.ClientStateEvent --> SharedLibraryCore.Events.Management.ClientPersistentIdReceiveEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`PersistentId`](#persistentid) | `get, init` |

## Details
### Inheritance
 - [
`ClientStateEvent`
](./sharedlibrarycoreeventsmanagement-ClientStateEvent)

### Constructors
#### ClientPersistentIdReceiveEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/Management/ClientPersistentIdReceiveEvent.cs#L7)
```csharp
public ClientPersistentIdReceiveEvent(EFClient client, string persistentId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | client |   |
| `string` | persistentId |   |

### Properties
#### PersistentId
```csharp
public string PersistentId { get; init; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
