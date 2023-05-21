# ILookupCache&lt; T&gt; `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Abstractions
  Data.Abstractions.ILookupCache_1[[ILookupCache< T >]]
  class Data.Abstractions.ILookupCache_1 interfaceStyle;

  end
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
### Methods
#### InitializeAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Services/PenaltyService.cs#L230)
```csharp
public Task InitializeAsync()
```

#### AddAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Services/PenaltyService.cs#L247)
```csharp
public Task<T> AddAsync(T item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | item |   |

#### FirstAsync
```csharp
public Task<T> FirstAsync(Func<T, bool> query)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Func`&lt;`T`, `bool`&gt; | query |   |

#### GetAll
```csharp
public IEnumerable<T> GetAll()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
