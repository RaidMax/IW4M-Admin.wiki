# IEventParser `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IEventParser[[IEventParser]]
  class SharedLibraryCore.Interfaces.IEventParser interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`IEventParserConfiguration`](./sharedlibrarycoreinterfaces-IEventParserConfiguration) | [`Configuration`](#configuration)<br>Get game specific folder prefix for log files | `get, set` |
| `Game` | [`GameName`](#gamename)<br>specifies the game name (usually the internal studio iteration ie: IW4, T5 etc...) | `get, set` |
| `string` | [`Name`](#name)<br>specifies the text name of the game the parser is for | `get, set` |
| `string` | [`URLProtocolFormat`](#urlprotocolformat)<br>specifies the connect URI used to join game servers via web browser | `get, set` |
| `string` | [`Version`](#version)<br>stores the game/client specific version (usually the value of the "version" DVAR) | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`GameEvent`](./sharedlibrarycore-GameEvent) | [`GenerateGameEvent`](#generategameevent)(`string` logLine)<br>Generates a game event based on log line input |
| `void` | [`RegisterCustomEvent`](#registercustomevent)(`string` eventSubtype, `string` eventTriggerValue, `Func`&lt;`string`, [`IEventParserConfiguration`](./sharedlibrarycoreinterfaces-IEventParserConfiguration), [`GameEvent`](./sharedlibrarycore-GameEvent), [`GameEvent`](./sharedlibrarycore-GameEvent)&gt; eventModifier) |

## Details
### Methods
#### GenerateGameEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFMeta.cs#L37)
```csharp
public GameEvent GenerateGameEvent(string logLine)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | logLine | single log line string |

##### Summary
Generates a game event based on log line input

##### Returns


#### RegisterCustomEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/ServerDataCollector.cs#L33)
```csharp
public void RegisterCustomEvent(string eventSubtype, string eventTriggerValue, Func<string, IEventParserConfiguration, GameEvent, GameEvent> eventModifier)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | eventSubtype |   |
| `string` | eventTriggerValue |   |
| `Func`&lt;`string`, [`IEventParserConfiguration`](./sharedlibrarycoreinterfaces-IEventParserConfiguration), [`GameEvent`](./sharedlibrarycore-GameEvent), [`GameEvent`](./sharedlibrarycore-GameEvent)&gt; | eventModifier |   |

### Properties
#### Configuration
```csharp
public IEventParserConfiguration Configuration { get; set; }
```
##### Summary
Get game specific folder prefix for log files

#### Version
```csharp
public string Version { get; set; }
```
##### Summary
stores the game/client specific version (usually the value of the "version" DVAR)

#### GameName
```csharp
public Game GameName { get; set; }
```
##### Summary
specifies the game name (usually the internal studio iteration ie: IW4, T5 etc...)

#### URLProtocolFormat
```csharp
public string URLProtocolFormat { get; set; }
```
##### Summary
specifies the connect URI used to join game servers via web browser

#### Name
```csharp
public string Name { get; set; }
```
##### Summary
specifies the text name of the game the parser is for

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
