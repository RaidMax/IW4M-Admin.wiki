# IMiddlewareActionHandler `Public interface`

## Description
used to handle middleware actions registered from arbitrary assemblies

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IMiddlewareActionHandler[[IMiddlewareActionHandler]]
  class SharedLibraryCore.Interfaces.IMiddlewareActionHandler interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`T`&gt; | [`Execute`](#execute)(`T` value, `string` name) |
| `void` | [`Register`](#register)(`T` actionType, [`IMiddlewareAction`](./sharedlibrarycoreinterfaces-IMiddlewareActionT)&lt;`T`&gt; action, `string` name) |

## Details
### Summary
used to handle middleware actions registered from arbitrary assemblies

### Methods
#### Register
```csharp
public void Register<T>(T actionType, IMiddlewareAction<T> action, string name)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | actionType |   |
| [`IMiddlewareAction`](./sharedlibrarycoreinterfaces-IMiddlewareActionT)&lt;`T`&gt; | action |   |
| `string` | name |   |

#### Execute
```csharp
public Task<T> Execute<T>(T value, string name)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | value |   |
| `string` | name |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
