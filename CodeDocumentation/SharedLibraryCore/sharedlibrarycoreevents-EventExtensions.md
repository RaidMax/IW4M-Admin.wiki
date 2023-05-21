# EventExtensions `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events
  SharedLibraryCore.Events.EventExtensions[[EventExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `Task` | [`InvokeAsync`](#invokeasync)(`Func`&lt;`TEventType`, `CancellationToken`, `Task`&gt; function, `TEventType` eventArgType, `CancellationToken` token) |

## Details
### Methods
#### InvokeAsync
```csharp
public static Task InvokeAsync<TEventType>(Func<TEventType, CancellationToken, Task> function, TEventType eventArgType, CancellationToken token)
where TEventType : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Func`&lt;`TEventType`, `CancellationToken`, `Task`&gt; | function |   |
| `TEventType` | eventArgType |   |
| `CancellationToken` | token |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
