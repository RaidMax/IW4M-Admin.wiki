# MiddlewareActionHandler `Internal class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Misc
  IW4MAdmin.Application.Misc.MiddlewareActionHandler[[MiddlewareActionHandler]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IMiddlewareActionHandler[[IMiddlewareActionHandler]]
  class SharedLibraryCore.Interfaces.IMiddlewareActionHandler interfaceStyle;
  end
SharedLibraryCore.Interfaces.IMiddlewareActionHandler --> IW4MAdmin.Application.Misc.MiddlewareActionHandler
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`T`&gt; | [`Execute`](#execute)(`T` value, `string` name) |
| `void` | [`Register`](#register)(`T` actionType, [`IMiddlewareAction`](../../../sharedlibrarycore/interfaces/IMiddlewareActionT.md)&lt;`T`&gt; action, `string` name) |

## Details
### Inheritance
 - [
`IMiddlewareActionHandler`
](../../../sharedlibrarycore/interfaces/IMiddlewareActionHandler.md)

### Constructors
#### MiddlewareActionHandler
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/MiddlewareActionHandler.cs#L15)
```csharp
public MiddlewareActionHandler(ILogger<MiddlewareActionHandler> logger)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`MiddlewareActionHandler`](iw4madmin/application/misc/MiddlewareActionHandler.md)&gt; | logger |   |

### Methods
#### Execute
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFChangeHistory.cs#L22)
```csharp
public virtual async Task<T> Execute<T>(T value, string name)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | value |   |
| `string` | name |   |

#### Register
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/MiddlewareActionHandler.cs#L60)
```csharp
public virtual void Register<T>(T actionType, IMiddlewareAction<T> action, string name)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | actionType |   |
| [`IMiddlewareAction`](../../../sharedlibrarycore/interfaces/IMiddlewareActionT.md)&lt;`T`&gt; | action |   |
| `string` | name |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
