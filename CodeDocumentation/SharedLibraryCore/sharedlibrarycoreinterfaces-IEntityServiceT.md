# IEntityService&lt; T&gt; `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IEntityService_1[[IEntityService< T >]]
  class SharedLibraryCore.Interfaces.IEntityService_1 interfaceStyle;

  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`T`&gt; | [`Create`](#create)(`T` entity) |
| `Task`&lt;`T`&gt; | [`Delete`](#delete)(`T` entity) |
| `Task`&lt;`IList`&lt;`T`&gt;&gt; | [`Find`](#find)(`Func`&lt;`T`, `bool`&gt; expression) |
| `Task`&lt;`T`&gt; | [`Get`](#get)(`int` entityID) |
| `Task`&lt;`T`&gt; | [`GetUnique`](#getunique)(`long` entityProperty, `object` altKey) |
| `Task`&lt;`T`&gt; | [`Update`](#update)(`T` entity) |

## Details
### Methods
#### Create
```csharp
public Task<T> Create(T entity)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | entity |   |

#### Delete
```csharp
public Task<T> Delete(T entity)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | entity |   |

#### Update
```csharp
public Task<T> Update(T entity)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | entity |   |

#### Get
```csharp
public Task<T> Get(int entityID)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | entityID |   |

#### GetUnique
```csharp
public Task<T> GetUnique(long entityProperty, object altKey)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `long` | entityProperty |   |
| `object` | altKey |   |

#### Find
```csharp
public Task<IList<T>> Find(Func<T, bool> expression)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Func`&lt;`T`, `bool`&gt; | expression |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
