# AuditInformationRepository `Public class`

## Description
implementation if IAuditInformationRepository

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Repositories
  SharedLibraryCore.Repositories.AuditInformationRepository[[AuditInformationRepository]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IAuditInformationRepository[[IAuditInformationRepository]]
  class SharedLibraryCore.Interfaces.IAuditInformationRepository interfaceStyle;
  end
SharedLibraryCore.Interfaces.IAuditInformationRepository --> SharedLibraryCore.Repositories.AuditInformationRepository
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`IList`&lt;[`AuditInfo`](./sharedlibrarycoredtos-AuditInfo)&gt;&gt; | [`ListAuditInformation`](#listauditinformation)([`PaginationRequest`](./sharedlibrarycoredtos-PaginationRequest) paginationInfo)<br>retrieves a list of audit information for given pagination params |

## Details
### Summary
implementation if IAuditInformationRepository

### Inheritance
 - [
`IAuditInformationRepository`
](./sharedlibrarycoreinterfaces-IAuditInformationRepository)

### Constructors
#### AuditInformationRepository
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Repositories/AuditInformationRepository.cs#L19)
```csharp
public AuditInformationRepository(IDatabaseContextFactory contextFactory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IDatabaseContextFactory`](./dataabstractions-IDatabaseContextFactory) | contextFactory |   |

### Methods
#### ListAuditInformation
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginV2.cs#L34)
```csharp
public virtual async Task<IList<AuditInfo>> ListAuditInformation(PaginationRequest paginationInfo)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`PaginationRequest`](./sharedlibrarycoredtos-PaginationRequest) | paginationInfo | pagination info |

##### Summary
retrieves a list of audit information for given pagination params

##### Returns


*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
