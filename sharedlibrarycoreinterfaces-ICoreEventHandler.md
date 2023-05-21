# ICoreEventHandler `Public interface`

## Description
Handles games events (from log, manual events, etc)

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.ICoreEventHandler[[ICoreEventHandler]]
  class SharedLibraryCore.Interfaces.ICoreEventHandler interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`QueueEvent`](#queueevent)([`IManager`](./sharedlibrarycoreinterfaces-IManager) manager, [`CoreEvent`](./sharedlibrarycoreevents-CoreEvent) coreEvent)<br>Add a core event event to the queue to be processed |
| `void` | [`StartProcessing`](#startprocessing)(`CancellationToken` token) |

## Details
### Summary
Handles games events (from log, manual events, etc)

### Methods
#### QueueEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/RemoteCommandService.cs#L21)
```csharp
public void QueueEvent(IManager manager, CoreEvent coreEvent)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IManager`](./sharedlibrarycoreinterfaces-IManager) | manager | [IManager](./sharedlibrarycoreinterfaces-IManager) |
| [`CoreEvent`](./sharedlibrarycoreevents-CoreEvent) | coreEvent | [CoreEvent](./sharedlibrarycoreevents-CoreEvent) |

##### Summary
Add a core event event to the queue to be processed

#### StartProcessing
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFMeta.cs#L17)
```csharp
public void StartProcessing(CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `CancellationToken` | token |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
