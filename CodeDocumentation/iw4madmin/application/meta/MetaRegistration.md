# MetaRegistration `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Meta
  IW4MAdmin.Application.Meta.MetaRegistration[[MetaRegistration]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IMetaRegistration[[IMetaRegistration]]
  class SharedLibraryCore.Interfaces.IMetaRegistration interfaceStyle;
  end
SharedLibraryCore.Interfaces.IMetaRegistration --> IW4MAdmin.Application.Meta.MetaRegistration
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`Register`](#register)() |

## Details
### Inheritance
 - [
`IMetaRegistration`
](../../../sharedlibrarycore/interfaces/IMetaRegistration.md)

### Constructors
#### MetaRegistration
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Meta/MetaRegistration.cs#L34)
```csharp
public MetaRegistration(ILogger<MetaRegistration> logger, IMetaServiceV2 metaService, ITranslationLookup transLookup, IEntityService<EFClient> clientEntityService, IResourceQueryHelper<ClientPaginationRequest, ReceivedPenaltyResponse> receivedPenaltyHelper, IResourceQueryHelper<ClientPaginationRequest, AdministeredPenaltyResponse> administeredPenaltyHelper, IResourceQueryHelper<ClientPaginationRequest, UpdatedAliasResponse> updatedAliasHelper, IResourceQueryHelper<ClientPaginationRequest, ConnectionHistoryResponse> connectionHistoryHelper, IResourceQueryHelper<ClientPaginationRequest, PermissionLevelChangedResponse> permissionLevelHelper)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`MetaRegistration`](iw4madmin/application/meta/MetaRegistration.md)&gt; | logger |   |
| [`IMetaServiceV2`](../../../sharedlibrarycore/interfaces/IMetaServiceV2.md) | metaService |   |
| [`ITranslationLookup`](../../../sharedlibrarycore/interfaces/ITranslationLookup.md) | transLookup |   |
| [`IEntityService`](../../../sharedlibrarycore/interfaces/IEntityServiceT.md)&lt;[`EFClient`](../../../sharedlibrarycore/database/models/EFClient.md)&gt; | clientEntityService |   |
| [`IResourceQueryHelper`](../../../sharedlibrarycore/interfaces/IResourceQueryHelperTT.md)&lt;[`ClientPaginationRequest`](../../../sharedlibrarycore/queryhelper/ClientPaginationRequest.md), [`ReceivedPenaltyResponse`](../../../sharedlibrarycore/dtos/meta/responses/ReceivedPenaltyResponse.md)&gt; | receivedPenaltyHelper |   |
| [`IResourceQueryHelper`](../../../sharedlibrarycore/interfaces/IResourceQueryHelperTT.md)&lt;[`ClientPaginationRequest`](../../../sharedlibrarycore/queryhelper/ClientPaginationRequest.md), [`AdministeredPenaltyResponse`](../../../sharedlibrarycore/dtos/meta/responses/AdministeredPenaltyResponse.md)&gt; | administeredPenaltyHelper |   |
| [`IResourceQueryHelper`](../../../sharedlibrarycore/interfaces/IResourceQueryHelperTT.md)&lt;[`ClientPaginationRequest`](../../../sharedlibrarycore/queryhelper/ClientPaginationRequest.md), [`UpdatedAliasResponse`](../../../sharedlibrarycore/dtos/meta/responses/UpdatedAliasResponse.md)&gt; | updatedAliasHelper |   |
| [`IResourceQueryHelper`](../../../sharedlibrarycore/interfaces/IResourceQueryHelperTT.md)&lt;[`ClientPaginationRequest`](../../../sharedlibrarycore/queryhelper/ClientPaginationRequest.md), [`ConnectionHistoryResponse`](../../../sharedlibrarycore/dtos/meta/responses/ConnectionHistoryResponse.md)&gt; | connectionHistoryHelper |   |
| [`IResourceQueryHelper`](../../../sharedlibrarycore/interfaces/IResourceQueryHelperTT.md)&lt;[`ClientPaginationRequest`](../../../sharedlibrarycore/queryhelper/ClientPaginationRequest.md), [`PermissionLevelChangedResponse`](../../../sharedlibrarycore/dtos/meta/responses/PermissionLevelChangedResponse.md)&gt; | permissionLevelHelper |   |

### Methods
#### Register
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Meta/MetaRegistration.cs#L54)
```csharp
public virtual void Register()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
