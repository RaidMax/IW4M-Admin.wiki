# LookupCache&lt;T&gt; `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Abstractions
  Data.Abstractions.IUniqueId[[IUniqueId]]
  class Data.Abstractions.IUniqueId interfaceStyle;
  Data.Abstractions.ILookupCache_1[[ILookupCache< T >]]
  class Data.Abstractions.ILookupCache_1 interfaceStyle;

  end
  subgraph Data.Helpers
  Data.Helpers.LookupCache_1[[LookupCache< T >]]
  Data.Helpers.LookupCache_1T((T));
  Data.Helpers.LookupCache_1 -- where --o Data.Helpers.LookupCache_1T
Data.Abstractions.IUniqueId --> Data.Helpers.LookupCache_1T

  end
Data.Abstractions.ILookupCache_1 --> Data.Helpers.LookupCache_1
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`T`&gt; | [`AddAsync`](#addasync)(`T` item) |
| `Task`&lt;`T`&gt; | [`FirstAsync`](#firstasync)(`Func`&lt;`T`, `bool`&gt; query) |
| `IEnumerable`&lt;`T`&gt; | [`GetAll`](#getall)() |
| `Task` | [`InitializeAsync`](#initializeasync)() |

## Details
### Inheritance
 - [`ILookupCache`](../abstractions/ILookupCacheT.md)&lt;`T`&gt;

### Constructors
#### LookupCache
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Helpers/LookupCache.cs#L18)
```csharp
public LookupCache(ILogger<LookupCache<T>> logger, IDatabaseContextFactory contextFactory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`LookupCache`](data/helpers/LookupCacheT.md)&lt;`T`&gt;&gt; | logger |   |
| [`IDatabaseContextFactory`](../abstractions/IDatabaseContextFactory.md) | contextFactory |   |

### Methods
#### AddAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Services/ClientService.cs#L16707566)
```csharp
public virtual async Task<T> AddAsync(T item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | item |   |

#### FirstAsync
```csharp
public virtual async Task<T> FirstAsync(Func<T, bool> query)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Func`&lt;`T`, `bool`&gt; | query |   |

#### GetAll
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Helpers/LookupCache.cs#L85)
```csharp
public virtual IEnumerable<T> GetAll()
```

#### InitializeAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Services/ClientService.cs#L16707566)
```csharp
public virtual async Task InitializeAsync()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
