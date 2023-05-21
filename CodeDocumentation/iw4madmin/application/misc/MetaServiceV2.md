# MetaServiceV2 `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Misc
  IW4MAdmin.Application.Misc.MetaServiceV2[[MetaServiceV2]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IMetaServiceV2[[IMetaServiceV2]]
  class SharedLibraryCore.Interfaces.IMetaServiceV2 interfaceStyle;
  end
SharedLibraryCore.Interfaces.IMetaServiceV2 --> IW4MAdmin.Application.Misc.MetaServiceV2
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`AddRuntimeMeta`](#addruntimemeta)([`MetaType`](../../../sharedlibrarycore/interfaces/MetaType.md) metaKey, `Func`&lt;`T`, `CancellationToken`, `Task`&lt;`IEnumerable`&lt;`TReturnType`&gt;&gt;&gt; metaAction) |
| `Task` | [`DecrementPersistentMeta`](#decrementpersistentmeta)(`string` metaKey, `int` decrementAmount, `int` clientId, `CancellationToken` token) |
| `Task`&lt;[`EFMeta`](../../../data/models/EFMeta.md)&gt; | [`GetPersistentMeta`](#getpersistentmeta-12)(`...`) |
| `Task`&lt;[`EFMeta`](../../../data/models/EFMeta.md)&gt; | [`GetPersistentMetaByLookup`](#getpersistentmetabylookup)(`string` metaKey, `string` lookupKey, `int` clientId, `CancellationToken` token) |
| `Task`&lt;`T`&gt; | [`GetPersistentMetaValue`](#getpersistentmetavalue-12)(`...`) |
| `Task`&lt;`IEnumerable`&lt;[`IClientMeta`](../../../sharedlibrarycore/interfaces/IClientMeta.md)&gt;&gt; | [`GetRuntimeMeta`](#getruntimemeta-12)(`...`) |
| `Task` | [`IncrementPersistentMeta`](#incrementpersistentmeta)(`string` metaKey, `int` incrementAmount, `int` clientId, `CancellationToken` token) |
| `Task` | [`RemovePersistentMeta`](#removepersistentmeta-12)(`...`) |
| `Task` | [`SetPersistentMeta`](#setpersistentmeta-12)(`...`) |
| `Task` | [`SetPersistentMetaForLookupKey`](#setpersistentmetaforlookupkey)(`string` metaKey, `string` lookupKey, `int` lookupId, `int` clientId, `CancellationToken` token) |
| `Task` | [`SetPersistentMetaValue`](#setpersistentmetavalue-12)(`...`) |

## Details
### Inheritance
 - [
`IMetaServiceV2`
](../../../sharedlibrarycore/interfaces/IMetaServiceV2.md)

### Constructors
#### MetaServiceV2
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/MetaServiceV2.cs#L24)
```csharp
public MetaServiceV2(ILogger<MetaServiceV2> logger, IDatabaseContextFactory contextFactory, IServiceProvider serviceProvider)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`MetaServiceV2`](iw4madmin/application/misc/MetaServiceV2.md)&gt; | logger |   |
| [`IDatabaseContextFactory`](../../../data/abstractions/IDatabaseContextFactory.md) | contextFactory |   |
| `IServiceProvider` | serviceProvider |   |

### Methods
#### SetPersistentMeta [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFAlias.cs#L21)
```csharp
public virtual async Task SetPersistentMeta(string metaKey, string metaValue, int clientId, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `string` | metaValue |   |
| `int` | clientId |   |
| `CancellationToken` | token |   |

#### SetPersistentMetaValue [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFAlias.cs#L22)
```csharp
public virtual async Task SetPersistentMetaValue<T>(string metaKey, T metaValue, int clientId, CancellationToken token)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `T` | metaValue |   |
| `int` | clientId |   |
| `CancellationToken` | token |   |

#### SetPersistentMetaForLookupKey
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFAlias.cs#L22)
```csharp
public virtual async Task SetPersistentMetaForLookupKey(string metaKey, string lookupKey, int lookupId, int clientId, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `string` | lookupKey |   |
| `int` | lookupId |   |
| `int` | clientId |   |
| `CancellationToken` | token |   |

#### IncrementPersistentMeta
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFAlias.cs#L24)
```csharp
public virtual async Task IncrementPersistentMeta(string metaKey, int incrementAmount, int clientId, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `int` | incrementAmount |   |
| `int` | clientId |   |
| `CancellationToken` | token |   |

#### DecrementPersistentMeta
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFAlias.cs#L24)
```csharp
public virtual async Task DecrementPersistentMeta(string metaKey, int decrementAmount, int clientId, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `int` | decrementAmount |   |
| `int` | clientId |   |
| `CancellationToken` | token |   |

#### GetPersistentMeta [1/2]
```csharp
public virtual async Task<EFMeta> GetPersistentMeta(string metaKey, int clientId, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `int` | clientId |   |
| `CancellationToken` | token |   |

#### GetPersistentMetaValue [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFAliasLink.cs#L9)
```csharp
public virtual async Task<T> GetPersistentMetaValue<T>(string metaKey, int clientId, CancellationToken token)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `int` | clientId |   |
| `CancellationToken` | token |   |

#### GetPersistentMetaByLookup
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFAliasLink.cs#L9)
```csharp
public virtual async Task<EFMeta> GetPersistentMetaByLookup(string metaKey, string lookupKey, int clientId, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `string` | lookupKey |   |
| `int` | clientId |   |
| `CancellationToken` | token |   |

#### RemovePersistentMeta [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFAliasLink.cs#L10)
```csharp
public virtual async Task RemovePersistentMeta(string metaKey, int clientId, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `int` | clientId |   |
| `CancellationToken` | token |   |

#### SetPersistentMeta [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFAliasLink.cs#L10)
```csharp
public virtual async Task SetPersistentMeta(string metaKey, string metaValue, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `string` | metaValue |   |
| `CancellationToken` | token |   |

#### SetPersistentMetaValue [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFAliasLink.cs#L11)
```csharp
public virtual async Task SetPersistentMetaValue<T>(string metaKey, T metaValue, CancellationToken token)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `T` | metaValue |   |
| `CancellationToken` | token |   |

#### GetPersistentMeta [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFAliasLink.cs#L11)
```csharp
public virtual async Task<EFMeta> GetPersistentMeta(string metaKey, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `CancellationToken` | token |   |

#### GetPersistentMetaValue [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFAliasLink.cs#L13)
```csharp
public virtual async Task<T> GetPersistentMetaValue<T>(string metaKey, CancellationToken token)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `CancellationToken` | token |   |

#### RemovePersistentMeta [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFChangeHistory.cs#L19)
```csharp
public virtual async Task RemovePersistentMeta(string metaKey, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | metaKey |   |
| `CancellationToken` | token |   |

#### AddRuntimeMeta
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/MetaServiceV2.cs#L404)
```csharp
public virtual void AddRuntimeMeta<T, TReturnType>(MetaType metaKey, Func<T, CancellationToken, Task<IEnumerable<TReturnType>>> metaAction)
where T : PaginationRequest
where TReturnType : IClientMeta
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`MetaType`](../../../sharedlibrarycore/interfaces/MetaType.md) | metaKey |   |
| `Func`&lt;`T`, `CancellationToken`, `Task`&lt;`IEnumerable`&lt;`TReturnType`&gt;&gt;&gt; | metaAction |   |

#### GetRuntimeMeta [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFChangeHistory.cs#L20)
```csharp
public virtual async Task<IEnumerable<IClientMeta>> GetRuntimeMeta(ClientPaginationRequest request, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ClientPaginationRequest`](../../../sharedlibrarycore/queryhelper/ClientPaginationRequest.md) | request |   |
| `CancellationToken` | token |   |

#### GetRuntimeMeta [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFChangeHistory.cs#L20)
```csharp
public virtual async Task<IEnumerable<T>> GetRuntimeMeta<T>(ClientPaginationRequest request, MetaType metaType, CancellationToken token)
where T : IClientMeta
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ClientPaginationRequest`](../../../sharedlibrarycore/queryhelper/ClientPaginationRequest.md) | request |   |
| [`MetaType`](../../../sharedlibrarycore/interfaces/MetaType.md) | metaType |   |
| `CancellationToken` | token |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
