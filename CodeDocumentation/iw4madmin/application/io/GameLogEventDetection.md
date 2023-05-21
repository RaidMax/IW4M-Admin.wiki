# GameLogEventDetection `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.IO
  IW4MAdmin.Application.IO.GameLogEventDetection[[GameLogEventDetection]]
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`PollForChanges`](#pollforchanges)() |
| `Task` | [`UpdateLogEvents`](#updatelogevents)() |

## Details
### Constructors
#### GameLogEventDetection
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/GameLogEventDetection.cs#L20)
```csharp
public GameLogEventDetection(ILogger<GameLogEventDetection> logger, IW4MServer server, Uri[] gameLogUris, IGameLogReaderFactory gameLogReaderFactory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`GameLogEventDetection`](iw4madmin/application/io/GameLogEventDetection.md)&gt; | logger |   |
| [`IW4MServer`](../../IW4MServer.md) | server |   |
| `Uri``[]` | gameLogUris |   |
| [`IGameLogReaderFactory`](../../../sharedlibrarycore/interfaces/IGameLogReaderFactory.md) | gameLogReaderFactory |   |

### Methods
#### PollForChanges
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Vector3.cs#L71)
```csharp
public async Task PollForChanges()
```

#### UpdateLogEvents
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Vector3.cs#L83)
```csharp
public async Task UpdateLogEvents()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
