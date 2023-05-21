# IDataValueCache&lt; TEntityType,  TReturnType&gt; `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Abstractions
  Data.Abstractions.IDataValueCache_2[[IDataValueCache< TEntityType,TReturnType >]]
  class Data.Abstractions.IDataValueCache_2 interfaceStyle;

  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`TReturnType`&gt; | [`GetCacheItem`](#getcacheitem-12)(`...`) |
| `void` | [`SetCacheItem`](#setcacheitem-12)(`...`) |

## Details
### Methods
#### SetCacheItem [1/2]
```csharp
public void SetCacheItem(Func<DbSet<TEntityType>, CancellationToken, Task<TReturnType>> itemGetter, string keyName, Nullable<TimeSpan> expirationTime, bool autoRefresh)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Func`&lt;`DbSet`&lt;`TEntityType`&gt;, `CancellationToken`, `Task`&lt;`TReturnType`&gt;&gt; | itemGetter |   |
| `string` | keyName |   |
| `Nullable`&lt;`TimeSpan`&gt; | expirationTime |   |
| `bool` | autoRefresh |   |

#### SetCacheItem [2/2]
```csharp
public void SetCacheItem(Func<DbSet<TEntityType>, IEnumerable<object>, CancellationToken, Task<TReturnType>> itemGetter, string keyName, IEnumerable<object> ids, Nullable<TimeSpan> expirationTime, bool autoRefresh)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Func`&lt;`DbSet`&lt;`TEntityType`&gt;, `IEnumerable`&lt;`object`&gt;, `CancellationToken`, `Task`&lt;`TReturnType`&gt;&gt; | itemGetter |   |
| `string` | keyName |   |
| `IEnumerable`&lt;`object`&gt; | ids |   |
| `Nullable`&lt;`TimeSpan`&gt; | expirationTime |   |
| `bool` | autoRefresh |   |

#### GetCacheItem [1/2]
```csharp
public Task<TReturnType> GetCacheItem(string keyName, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | keyName |   |
| `CancellationToken` | token |   |

#### GetCacheItem [2/2]
```csharp
public Task<TReturnType> GetCacheItem(string keyName, IEnumerable<object> ids, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | keyName |   |
| `IEnumerable`&lt;`object`&gt; | ids |   |
| `CancellationToken` | token |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
