# ClientPaginationRequest `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.QueryHelper
  SharedLibraryCore.QueryHelper.ClientPaginationRequest[[ClientPaginationRequest]]
  end
  subgraph SharedLibraryCore.Dtos
  SharedLibraryCore.Dtos.PaginationRequest[[PaginationRequest]]
  end
SharedLibraryCore.Dtos.PaginationRequest --> SharedLibraryCore.QueryHelper.ClientPaginationRequest
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`ClientId`](#clientid) | `get, set` |

## Details
### Inheritance
 - [
`PaginationRequest`
](./sharedlibrarycoredtos-PaginationRequest)

### Constructors
#### ClientPaginationRequest
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginWebRequest.cs#L6)
```csharp
public ClientPaginationRequest()
```

### Properties
#### ClientId
```csharp
public int ClientId { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
