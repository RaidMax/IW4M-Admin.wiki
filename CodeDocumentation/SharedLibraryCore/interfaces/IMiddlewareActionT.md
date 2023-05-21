# IMiddlewareAction&lt; T&gt; `Public interface`

## Description
represents an invokable middleware action

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IMiddlewareAction_1[[IMiddlewareAction< T >]]
  class SharedLibraryCore.Interfaces.IMiddlewareAction_1 interfaceStyle;

  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`T`&gt; | [`Invoke`](#invoke)(`T` original) |

## Details
### Summary
represents an invokable middleware action

### Generic types
| Type | Description | Constraints |
| --- | --- | --- |
| `T` |  |  |

### Methods
#### Invoke
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/HelpCommand.cs#L20)
```csharp
public Task<T> Invoke(T original)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | original |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
