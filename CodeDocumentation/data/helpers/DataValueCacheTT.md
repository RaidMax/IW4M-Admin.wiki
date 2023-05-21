# DataValueCache&lt;TEntityType, TReturnType&gt; `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Helpers
  Data.Helpers.DataValueCache_2[[DataValueCache< TEntityType,TReturnType >]]

  end
  subgraph Data.Abstractions
  Data.Abstractions.IDataValueCache_2[[IDataValueCache< TEntityType,TReturnType >]]
  class Data.Abstractions.IDataValueCache_2 interfaceStyle;

  end
Data.Abstractions.IDataValueCache_2 --> Data.Helpers.DataValueCache_2
```

## Members
### Methods
#### Protected  methods
| Returns | Name |
| --- | --- |
| `void` | [`Finalize`](#finalize)() |

#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`TReturnType`&gt; | [`GetCacheItem`](#getcacheitem-12)(`...`) |
| `void` | [`SetCacheItem`](#setcacheitem-12)(`...`) |

## Details
### Inheritance
 - [`IDataValueCache`](../abstractions/IDataValueCacheTT.md)&lt;`TEntityType`, `TReturnType`&gt;

### Constructors
#### DataValueCache
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Helpers/DataValueCache.cs#L20)
```csharp
public DataValueCache(ILogger<DataValueCache<TEntityType, TReturnType>> logger, IDatabaseContextFactory contextFactory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`DataValueCache`](data/helpers/DataValueCacheTT.md)&lt;`TEntityType`, `TReturnType`&gt;&gt; | logger |   |
| [`IDatabaseContextFactory`](../abstractions/IDatabaseContextFactory.md) | contextFactory |   |

### Methods
#### Finalize
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Helpers/DataValueCache.cs#L48)
```csharp
protected override void Finalize()
```

#### SetCacheItem [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Helpers/DataValueCache.cs#L16707566)
```csharp
public virtual void SetCacheItem(Func<DbSet<TEntityType>, CancellationToken, Task<TReturnType>> getter, string key, Nullable<TimeSpan> expirationTime, bool autoRefresh)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Func`&lt;`DbSet`&lt;`TEntityType`&gt;, `CancellationToken`, `Task`&lt;`TReturnType`&gt;&gt; | getter |   |
| `string` | key |   |
| `Nullable`&lt;`TimeSpan`&gt; | expirationTime |   |
| `bool` | autoRefresh |   |

#### SetCacheItem [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Helpers/DataValueCache.cs#L16707566)
```csharp
public virtual void SetCacheItem(Func<DbSet<TEntityType>, IEnumerable<object>, CancellationToken, Task<TReturnType>> getter, string key, IEnumerable<object> ids, Nullable<TimeSpan> expirationTime, bool autoRefresh)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Func`&lt;`DbSet`&lt;`TEntityType`&gt;, `IEnumerable`&lt;`object`&gt;, `CancellationToken`, `Task`&lt;`TReturnType`&gt;&gt; | getter |   |
| `string` | key |   |
| `IEnumerable`&lt;`object`&gt; | ids |   |
| `Nullable`&lt;`TimeSpan`&gt; | expirationTime |   |
| `bool` | autoRefresh |   |

#### GetCacheItem [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Helpers/DataValueCache.cs#L105)
```csharp
public virtual Task<TReturnType> GetCacheItem(string keyName, CancellationToken cancellationToken)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | keyName |   |
| `CancellationToken` | cancellationToken |   |

#### GetCacheItem [2/2]
```csharp
public virtual async Task<TReturnType> GetCacheItem(string keyName, IEnumerable<object> ids, CancellationToken cancellationToken)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | keyName |   |
| `IEnumerable`&lt;`object`&gt; | ids |   |
| `CancellationToken` | cancellationToken |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
