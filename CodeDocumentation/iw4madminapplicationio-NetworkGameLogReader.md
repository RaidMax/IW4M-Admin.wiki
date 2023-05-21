# NetworkGameLogReader `Internal class`

## Description
provides capability of reading log files over udp

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.IO
  IW4MAdmin.Application.IO.NetworkGameLogReader[[NetworkGameLogReader]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IGameLogReader[[IGameLogReader]]
  class SharedLibraryCore.Interfaces.IGameLogReader interfaceStyle;
  end
SharedLibraryCore.Interfaces.IGameLogReader --> IW4MAdmin.Application.IO.NetworkGameLogReader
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
| `Task`&lt;`IEnumerable`&lt;[`GameEvent`](./sharedlibrarycore-GameEvent)&gt;&gt; | [`ReadEventsFromLog`](#readeventsfromlog)(`long` fileSizeDiff, `long` startPosition, [`Server`](./sharedlibrarycore-Server) server) |

## Details
### Summary
provides capability of reading log files over udp

### Inheritance
 - [
`IGameLogReader`
](./sharedlibrarycoreinterfaces-IGameLogReader)

### Constructors
#### NetworkGameLogReader
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/NetworkGameLogReader.cs#L29)
```csharp
public NetworkGameLogReader(IReadOnlyList<Uri> uris, IEventParser parser, ILogger<NetworkGameLogReader> logger)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IReadOnlyList`&lt;`Uri`&gt; | uris |   |
| [`IEventParser`](./sharedlibrarycoreinterfaces-IEventParser) | parser |   |
| `ILogger`&lt;[`NetworkGameLogReader`](iw4madminapplicationio-NetworkGameLogReader)&gt; | logger |   |

### Methods
#### ReadEventsFromLog
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/NetworkGameLogReader.cs#L42)
```csharp
public virtual Task<IEnumerable<GameEvent>> ReadEventsFromLog(long fileSizeDiff, long startPosition, Server server)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `long` | fileSizeDiff |   |
| `long` | startPosition |   |
| [`Server`](./sharedlibrarycore-Server) | server |   |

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
