# IGameLogReader `Public interface`

## Description
represents the abstraction of game log reading

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IGameLogReader[[IGameLogReader]]
  class SharedLibraryCore.Interfaces.IGameLogReader interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `long` | [`Length`](#length)<br>how long the log file is | `get` |
| `int` | [`UpdateInterval`](#updateinterval)<br>how often to poll the log file | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`IEnumerable`&lt;[`GameEvent`](./sharedlibrarycore-GameEvent)&gt;&gt; | [`ReadEventsFromLog`](#readeventsfromlog)(`long` fileSizeDiff, `long` startPosition, [`Server`](./sharedlibrarycore-Server) server)<br>get new events that have occured since the last poll |

## Details
### Summary
represents the abstraction of game log reading

### Methods
#### ReadEventsFromLog
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Meta/MetaRegistration.cs#L34)
```csharp
public Task<IEnumerable<GameEvent>> ReadEventsFromLog(long fileSizeDiff, long startPosition, Server server)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `long` | fileSizeDiff |  |
| `long` | startPosition |  |
| [`Server`](./sharedlibrarycore-Server) | server |  |

##### Summary
get new events that have occured since the last poll

##### Returns


### Properties
#### Length
```csharp
public long Length { get; }
```
##### Summary
how long the log file is

#### UpdateInterval
```csharp
public int UpdateInterval { get; }
```
##### Summary
how often to poll the log file

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
