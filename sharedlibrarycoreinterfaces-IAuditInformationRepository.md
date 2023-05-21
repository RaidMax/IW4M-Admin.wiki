# IAuditInformationRepository `Public interface`

## Description
describes the capabilities of the audit info repository

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IAuditInformationRepository[[IAuditInformationRepository]]
  class SharedLibraryCore.Interfaces.IAuditInformationRepository interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`IList`&lt;[`AuditInfo`](./sharedlibrarycoredtos-AuditInfo)&gt;&gt; | [`ListAuditInformation`](#listauditinformation)([`PaginationRequest`](./sharedlibrarycoredtos-PaginationRequest) paginationInfo)<br>retrieves a list of audit information for given pagination params |

## Details
### Summary
describes the capabilities of the audit info repository

### Methods
#### ListAuditInformation
```csharp
public Task<IList<AuditInfo>> ListAuditInformation(PaginationRequest paginationInfo)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`PaginationRequest`](./sharedlibrarycoredtos-PaginationRequest) | paginationInfo | pagination info |

##### Summary
retrieves a list of audit information for given pagination params

##### Returns


*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
