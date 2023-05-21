# BaseClientMetaRequest `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos.Meta.Requests
  SharedLibraryCore.Dtos.Meta.Requests.BaseClientMetaRequest[[BaseClientMetaRequest]]
  end
  subgraph SharedLibraryCore.Dtos
  SharedLibraryCore.Dtos.PaginationRequest[[PaginationRequest]]
  end
SharedLibraryCore.Dtos.PaginationRequest --> SharedLibraryCore.Dtos.Meta.Requests.BaseClientMetaRequest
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
#### BaseClientMetaRequest
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/Postgresql/20180912015012_AddPreviousCurrentValueToEFChangeHistory.cs#L8)
```csharp
public BaseClientMetaRequest()
```

### Properties
#### ClientId
```csharp
public int ClientId { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
