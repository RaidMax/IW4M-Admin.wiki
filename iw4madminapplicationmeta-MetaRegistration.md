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
](./sharedlibrarycoreinterfaces-IMetaRegistration)

### Constructors
#### MetaRegistration
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Meta/MetaRegistration.cs#L34)
```csharp
public MetaRegistration(ILogger<MetaRegistration> logger, IMetaServiceV2 metaService, ITranslationLookup transLookup, IEntityService<EFClient> clientEntityService, IResourceQueryHelper<ClientPaginationRequest, ReceivedPenaltyResponse> receivedPenaltyHelper, IResourceQueryHelper<ClientPaginationRequest, AdministeredPenaltyResponse> administeredPenaltyHelper, IResourceQueryHelper<ClientPaginationRequest, UpdatedAliasResponse> updatedAliasHelper, IResourceQueryHelper<ClientPaginationRequest, ConnectionHistoryResponse> connectionHistoryHelper, IResourceQueryHelper<ClientPaginationRequest, PermissionLevelChangedResponse> permissionLevelHelper)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`MetaRegistration`](iw4madminapplicationmeta-MetaRegistration)&gt; | logger |   |
| [`IMetaServiceV2`](./sharedlibrarycoreinterfaces-IMetaServiceV2) | metaService |   |
| [`ITranslationLookup`](./sharedlibrarycoreinterfaces-ITranslationLookup) | transLookup |   |
| [`IEntityService`](./sharedlibrarycoreinterfaces-IEntityServiceT)&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)&gt; | clientEntityService |   |
| [`IResourceQueryHelper`](./sharedlibrarycoreinterfaces-IResourceQueryHelperTT)&lt;[`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest), [`ReceivedPenaltyResponse`](./sharedlibrarycoredtosmetaresponses-ReceivedPenaltyResponse)&gt; | receivedPenaltyHelper |   |
| [`IResourceQueryHelper`](./sharedlibrarycoreinterfaces-IResourceQueryHelperTT)&lt;[`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest), [`AdministeredPenaltyResponse`](./sharedlibrarycoredtosmetaresponses-AdministeredPenaltyResponse)&gt; | administeredPenaltyHelper |   |
| [`IResourceQueryHelper`](./sharedlibrarycoreinterfaces-IResourceQueryHelperTT)&lt;[`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest), [`UpdatedAliasResponse`](./sharedlibrarycoredtosmetaresponses-UpdatedAliasResponse)&gt; | updatedAliasHelper |   |
| [`IResourceQueryHelper`](./sharedlibrarycoreinterfaces-IResourceQueryHelperTT)&lt;[`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest), [`ConnectionHistoryResponse`](./sharedlibrarycoredtosmetaresponses-ConnectionHistoryResponse)&gt; | connectionHistoryHelper |   |
| [`IResourceQueryHelper`](./sharedlibrarycoreinterfaces-IResourceQueryHelperTT)&lt;[`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest), [`PermissionLevelChangedResponse`](./sharedlibrarycoredtosmetaresponses-PermissionLevelChangedResponse)&gt; | permissionLevelHelper |   |

### Methods
#### Register
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Meta/MetaRegistration.cs#L54)
```csharp
public virtual void Register()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
