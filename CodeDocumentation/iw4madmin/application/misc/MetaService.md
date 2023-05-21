# MetaService `Public class`

## Description
implementation of IMetaService
            used to add and retrieve runtime and persistent meta

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Misc
  IW4MAdmin.Application.Misc.MetaService[[MetaService]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IMetaService[[IMetaService]]
  class SharedLibraryCore.Interfaces.IMetaService interfaceStyle;
  end
SharedLibraryCore.Interfaces.IMetaService --> IW4MAdmin.Application.Misc.MetaService
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`AddPersistentMeta`](#addpersistentmeta-12)(`...`) |
| `void` | [`AddRuntimeMeta`](#addruntimemeta)([`MetaType`](../../../sharedlibrarycore/interfaces/MetaType.md) metaKey, `Func`&lt;`T`, `Task`&lt;`IEnumerable`&lt;`V`&gt;&gt;&gt; metaAction) |
| `Task` | [`DecrementPersistentMeta`](#decrementpersistentmeta)(`string` metaKey, `int` decrementAmount, `int` clientId) |
| `Task`&lt;[`EFMeta`](../../../data/models/EFMeta.md)&gt; | [`GetPersistentMeta`](#getpersistentmeta-12)(`...`) |
| `Task`&lt;`IEnumerable`&lt;[`IClientMeta`](../../../sharedlibrarycore/interfaces/IClientMeta.md)&gt;&gt; | [`GetRuntimeMeta`](#getruntimemeta-12)(`...`) |
| `Task` | [`IncrementPersistentMeta`](#incrementpersistentmeta)(`string` metaKey, `int` incrementAmount, `int` clientId) |
| `Task` | [`RemovePersistentMeta`](#removepersistentmeta-12)(`...`) |
| `Task` | [`SetPersistentMeta`](#setpersistentmeta)(`string` metaKey, `string` metaValue, `int` clientId) |

#### Internal Static methods
| Returns | Name |
| --- | --- |
| `int` | [`<ProcessInformationMeta>g__indexOfSmallestColumn|16_2`](#processinformationmetagindexofsmallestcolumn162)() |

## Details
### Summary
implementation of IMetaService
            used to add and retrieve runtime and persistent meta

### Inheritance
 - [
`IMetaService`
](../../../sharedlibrarycore/interfaces/IMetaService.md)

### Constructors
#### MetaService
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/MetaService.cs#L28)
```csharp
public MetaService(ILogger<MetaService> logger, IDatabaseContextFactory contextFactory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`MetaService`](iw4madmin/application/misc/MetaService.md)&gt; | logger |   |
| [`IDatabaseContextFactory`](../../../data/abstractions/IDatabaseContextFactory.md) | contextFactory |   |

### Methods
#### AddPersistentMeta [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Localization/Permission.cs#L7)
```csharp
public virtual async Task AddPersistentMeta(string metaKey, string metaValue, EFClient client, EFMeta linkedMeta)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `string` | metaValue |   |
| [`EFClient`](../../../sharedlibrarycore/database/models/EFClient.md) | client |   |
| [`EFMeta`](../../../data/models/EFMeta.md) | linkedMeta |   |

#### SetPersistentMeta
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Localization/Permission.cs#L8)
```csharp
public virtual async Task SetPersistentMeta(string metaKey, string metaValue, int clientId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `string` | metaValue |   |
| `int` | clientId |   |

#### IncrementPersistentMeta
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Localization/Permission.cs#L8)
```csharp
public virtual async Task IncrementPersistentMeta(string metaKey, int incrementAmount, int clientId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `int` | incrementAmount |   |
| `int` | clientId |   |

#### DecrementPersistentMeta
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/DatedRecord.cs#L7)
```csharp
public virtual async Task DecrementPersistentMeta(string metaKey, int decrementAmount, int clientId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `int` | decrementAmount |   |
| `int` | clientId |   |

#### AddPersistentMeta [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/ParserRegex.cs#L48)
```csharp
public virtual async Task AddPersistentMeta(string metaKey, string metaValue)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `string` | metaValue |   |

#### RemovePersistentMeta [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/ParserRegex.cs#L54)
```csharp
public virtual async Task RemovePersistentMeta(string metaKey, EFClient client)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| [`EFClient`](../../../sharedlibrarycore/database/models/EFClient.md) | client |   |

#### RemovePersistentMeta [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/ParserRegex.cs#L61)
```csharp
public virtual async Task RemovePersistentMeta(string metaKey, string metaValue)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `string` | metaValue |   |

#### GetPersistentMeta [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/ParserRegex.cs#L63)
```csharp
public virtual async Task<EFMeta> GetPersistentMeta(string metaKey, EFClient client)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| [`EFClient`](../../../sharedlibrarycore/database/models/EFClient.md) | client |   |

#### GetPersistentMeta [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/ParserRegex.cs#L72)
```csharp
public virtual async Task<IEnumerable<EFMeta>> GetPersistentMeta(string metaKey)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |

#### AddRuntimeMeta
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/MetaService.cs#L220)
```csharp
public virtual void AddRuntimeMeta<T, V>(MetaType metaKey, Func<T, Task<IEnumerable<V>>> metaAction)
where T : PaginationRequest
where V : IClientMeta
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`MetaType`](../../../sharedlibrarycore/interfaces/MetaType.md) | metaKey |   |
| `Func`&lt;`T`, `Task`&lt;`IEnumerable`&lt;`V`&gt;&gt;&gt; | metaAction |   |

#### GetRuntimeMeta [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFAlias.cs#L17)
```csharp
public virtual async Task<IEnumerable<IClientMeta>> GetRuntimeMeta(ClientPaginationRequest request)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ClientPaginationRequest`](../../../sharedlibrarycore/queryhelper/ClientPaginationRequest.md) | request |   |

#### GetRuntimeMeta [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFAlias.cs#L17)
```csharp
public virtual async Task<IEnumerable<T>> GetRuntimeMeta<T>(ClientPaginationRequest request, MetaType metaType)
where T : IClientMeta
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ClientPaginationRequest`](../../../sharedlibrarycore/queryhelper/ClientPaginationRequest.md) | request |   |
| [`MetaType`](../../../sharedlibrarycore/interfaces/MetaType.md) | metaType |   |

#### <ProcessInformationMeta>g__indexOfSmallestColumn|16_2
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/MetaService.cs#L283)
```csharp
internal static int <ProcessInformationMeta>g__indexOfSmallestColumn|16_2<T>()
where T : IClientMeta
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
