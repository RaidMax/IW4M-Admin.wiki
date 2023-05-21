# IRegisterEvent `Public interface`

## Description
interface defining the capabilities of a custom event registration

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IRegisterEvent[[IRegisterEvent]]
  class SharedLibraryCore.Interfaces.IRegisterEvent interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `IEnumerable`&lt;(`string` Item1, `string` Item2, `Func`&lt;`string`, [`IEventParserConfiguration`](./sharedlibrarycoreinterfaces-IEventParserConfiguration), [`GameEvent`](./sharedlibrarycore-GameEvent), [`GameEvent`](./sharedlibrarycore-GameEvent)&gt; Item3)&gt; | [`Events`](#events)<br>collection of custom event registrations (Subtype, trigger value, event generator) | `get` |

## Details
### Summary
interface defining the capabilities of a custom event registration

### Properties
#### Events
```csharp
public IEnumerable<(string Item1, string Item2, Func<string, IEventParserConfiguration, GameEvent, GameEvent> Item3)> Events { get; }
```
##### Summary
collection of custom event registrations (Subtype, trigger value, event generator)

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
