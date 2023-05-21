# BaseEventParser `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.EventParsers
  IW4MAdmin.Application.EventParsers.BaseEventParser[[BaseEventParser]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IEventParser[[IEventParser]]
  class SharedLibraryCore.Interfaces.IEventParser interfaceStyle;
  end
SharedLibraryCore.Interfaces.IEventParser --> IW4MAdmin.Application.EventParsers.BaseEventParser
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`IEventParserConfiguration`](../../../sharedlibrarycore/interfaces/IEventParserConfiguration.md) | [`Configuration`](#configuration) | `get, set` |
| `Game` | [`GameName`](#gamename) | `get, set` |
| `string` | [`Name`](#name) | `get, set` |
| `string` | [`URLProtocolFormat`](#urlprotocolformat) | `get, set` |
| `string` | [`Version`](#version) | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`GameEvent`](../../../sharedlibrarycore/GameEvent.md) | [`GenerateGameEvent`](#generategameevent)(`string` logLine) |
| `void` | [`RegisterCustomEvent`](#registercustomevent)(`string` eventSubtype, `string` eventTriggerValue, `Func`&lt;`string`, [`IEventParserConfiguration`](../../../sharedlibrarycore/interfaces/IEventParserConfiguration.md), [`GameEvent`](../../../sharedlibrarycore/GameEvent.md), [`GameEvent`](../../../sharedlibrarycore/GameEvent.md)&gt; eventModifier) |

## Details
### Inheritance
 - [
`IEventParser`
](../../../sharedlibrarycore/interfaces/IEventParser.md)

### Constructors
#### BaseEventParser
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/BaseEventParser.cs#L129)
```csharp
public BaseEventParser(IParserRegexFactory parserRegexFactory, ILogger logger, ApplicationConfiguration appConfig)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IParserRegexFactory`](../../../sharedlibrarycore/interfaces/IParserRegexFactory.md) | parserRegexFactory |   |
| `ILogger` | logger |   |
| [`ApplicationConfiguration`](../../../sharedlibrarycore/configuration/ApplicationConfiguration.md) | appConfig |   |

### Methods
#### GenerateGameEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/BaseEventParser.cs#L138)
```csharp
public virtual GameEvent GenerateGameEvent(string logLine)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | logLine |   |

#### RegisterCustomEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/BaseEventParser.cs#L684)
```csharp
public virtual void RegisterCustomEvent(string eventSubtype, string eventTriggerValue, Func<string, IEventParserConfiguration, GameEvent, GameEvent> eventModifier)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | eventSubtype |   |
| `string` | eventTriggerValue |   |
| `Func`&lt;`string`, [`IEventParserConfiguration`](../../../sharedlibrarycore/interfaces/IEventParserConfiguration.md), [`GameEvent`](../../../sharedlibrarycore/GameEvent.md), [`GameEvent`](../../../sharedlibrarycore/GameEvent.md)&gt; | eventModifier |   |

### Properties
#### Configuration
```csharp
public virtual IEventParserConfiguration Configuration { get; set; }
```

#### Version
```csharp
public virtual string Version { get; set; }
```

#### GameName
```csharp
public virtual Game GameName { get; set; }
```

#### URLProtocolFormat
```csharp
public virtual string URLProtocolFormat { get; set; }
```

#### Name
```csharp
public virtual string Name { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
