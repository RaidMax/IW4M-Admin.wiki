# ConnectionHistoryResponse `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos.Meta.Responses
  SharedLibraryCore.Dtos.Meta.Responses.ConnectionHistoryResponse[[ConnectionHistoryResponse]]
  SharedLibraryCore.Dtos.Meta.Responses.BaseMetaResponse[[BaseMetaResponse]]
  end
SharedLibraryCore.Dtos.Meta.Responses.BaseMetaResponse --> SharedLibraryCore.Dtos.Meta.Responses.ConnectionHistoryResponse
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `ConnectionType` | [`ConnectionType`](#connectiontype) | `get, set` |
| `string` | [`ServerName`](#servername) | `get, set` |

## Details
### Inheritance
 - [
`BaseMetaResponse`
](./sharedlibrarycoredtosmetaresponses-BaseMetaResponse)

### Constructors
#### ConnectionHistoryResponse
```csharp
public ConnectionHistoryResponse()
```

### Properties
#### ServerName
```csharp
public string ServerName { get; set; }
```

#### ConnectionType
```csharp
public ConnectionType ConnectionType { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
