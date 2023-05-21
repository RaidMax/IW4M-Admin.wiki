# GameLogReader `Internal class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.IO
  IW4MAdmin.Application.IO.GameLogReader[[GameLogReader]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IGameLogReader[[IGameLogReader]]
  class SharedLibraryCore.Interfaces.IGameLogReader interfaceStyle;
  end
SharedLibraryCore.Interfaces.IGameLogReader --> IW4MAdmin.Application.IO.GameLogReader
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `long` | [`Length`](#length) | `get` |
| `int` | [`UpdateInterval`](#updateinterval) | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`IEnumerable`&lt;[`GameEvent`](../../../sharedlibrarycore/GameEvent.md)&gt;&gt; | [`ReadEventsFromLog`](#readeventsfromlog)(`long` fileSizeDiff, `long` startPosition, [`Server`](../../../sharedlibrarycore/Server.md) server) |

## Details
### Inheritance
 - [
`IGameLogReader`
](../../../sharedlibrarycore/interfaces/IGameLogReader.md)

### Constructors
#### GameLogReader
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/GameLogReader.cs#L24)
```csharp
public GameLogReader(string logFile, IEventParser parser, ILogger<GameLogReader> logger)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | logFile |   |
| [`IEventParser`](../../../sharedlibrarycore/interfaces/IEventParser.md) | parser |   |
| `ILogger`&lt;[`GameLogReader`](iw4madmin/application/io/GameLogReader.md)&gt; | logger |   |

### Methods
#### ReadEventsFromLog
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Vector3.cs#L113)
```csharp
public virtual async Task<IEnumerable<GameEvent>> ReadEventsFromLog(long fileSizeDiff, long startPosition, Server server)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `long` | fileSizeDiff |   |
| `long` | startPosition |   |
| [`Server`](../../../sharedlibrarycore/Server.md) | server |   |

### Properties
#### Length
```csharp
public virtual long Length { get; }
```

#### UpdateInterval
```csharp
public virtual int UpdateInterval { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
