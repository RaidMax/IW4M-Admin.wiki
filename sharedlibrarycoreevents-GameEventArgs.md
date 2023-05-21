# GameEventArgs `Public class`

## Description
represents the state of a game event for event processing

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events
  SharedLibraryCore.Events.GameEventArgs[[GameEventArgs]]
  end
  subgraph System.ComponentModel
System.ComponentModel.AsyncCompletedEventArgs[[AsyncCompletedEventArgs]]
  end
System.ComponentModel.AsyncCompletedEventArgs --> SharedLibraryCore.Events.GameEventArgs
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`GameEvent`](./sharedlibrarycore-GameEvent) | [`Event`](#event)<br>Game event that occured on a server | `get` |

## Details
### Summary
represents the state of a game event for event processing

### Inheritance
 - `AsyncCompletedEventArgs`

### Constructors
#### GameEventArgs
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/GameEventArgs.cs#L11)
```csharp
public GameEventArgs(Exception error, bool cancelled, GameEvent userState)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Exception` | error |   |
| `bool` | cancelled |   |
| [`GameEvent`](./sharedlibrarycore-GameEvent) | userState |   |

### Properties
#### Event
```csharp
public GameEvent Event { get; }
```
##### Summary
Game event that occured on a server

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
