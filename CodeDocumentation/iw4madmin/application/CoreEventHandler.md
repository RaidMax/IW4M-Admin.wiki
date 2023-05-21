# CoreEventHandler `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application
  IW4MAdmin.Application.CoreEventHandler[[CoreEventHandler]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.ICoreEventHandler[[ICoreEventHandler]]
  class SharedLibraryCore.Interfaces.ICoreEventHandler interfaceStyle;
  end
SharedLibraryCore.Interfaces.ICoreEventHandler --> IW4MAdmin.Application.CoreEventHandler
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`QueueEvent`](#queueevent)([`IManager`](../../sharedlibrarycore/interfaces/IManager.md) manager, [`CoreEvent`](../../sharedlibrarycore/events/CoreEvent.md) coreEvent) |
| `void` | [`StartProcessing`](#startprocessing)(`CancellationToken` token) |

## Details
### Inheritance
 - [
`ICoreEventHandler`
](../../sharedlibrarycore/interfaces/ICoreEventHandler.md)

### Constructors
#### CoreEventHandler
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/CoreEventHandler.cs#L21)
```csharp
public CoreEventHandler(ILogger<CoreEventHandler> logger)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`CoreEventHandler`](iw4madmin/application/CoreEventHandler.md)&gt; | logger |   |

### Methods
#### QueueEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/CoreEventHandler.cs#L41)
```csharp
public virtual void QueueEvent(IManager manager, CoreEvent coreEvent)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IManager`](../../sharedlibrarycore/interfaces/IManager.md) | manager |   |
| [`CoreEvent`](../../sharedlibrarycore/events/CoreEvent.md) | coreEvent |   |

#### StartProcessing
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/CoreEventHandler.cs#L47)
```csharp
public virtual void StartProcessing(CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `CancellationToken` | token |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
