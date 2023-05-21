# IRemoteCommandService `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IRemoteCommandService[[IRemoteCommandService]]
  class SharedLibraryCore.Interfaces.IRemoteCommandService interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`IEnumerable`&lt;[`CommandResponseInfo`](./sharedlibrarycoredtos-CommandResponseInfo)&gt;&gt; | [`Execute`](#execute)(`int` originId, `Nullable`&lt;`int`&gt; targetId, `string` command, `IEnumerable`&lt;`string`&gt; arguments, [`Server`](./sharedlibrarycore-Server) server) |
| `Task`&lt;(`bool` Item1, `IEnumerable`&lt;[`CommandResponseInfo`](./sharedlibrarycoredtos-CommandResponseInfo)&gt; Item2)&gt; | [`ExecuteWithResult`](#executewithresult)(`int` originId, `Nullable`&lt;`int`&gt; targetId, `string` command, `IEnumerable`&lt;`string`&gt; arguments, [`Server`](./sharedlibrarycore-Server) server) |

## Details
### Methods
#### Execute
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/API/Master/ApiServer.cs#L23)
```csharp
public Task<IEnumerable<CommandResponseInfo>> Execute(int originId, Nullable<int> targetId, string command, IEnumerable<string> arguments, Server server)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | originId |   |
| `Nullable`&lt;`int`&gt; | targetId |   |
| `string` | command |   |
| `IEnumerable`&lt;`string`&gt; | arguments |   |
| [`Server`](./sharedlibrarycore-Server) | server |   |

#### ExecuteWithResult
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/API/Master/ApiServer.cs#L25)
```csharp
public Task<(bool Item1, IEnumerable<CommandResponseInfo> Item2)> ExecuteWithResult(int originId, Nullable<int> targetId, string command, IEnumerable<string> arguments, Server server)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | originId |   |
| `Nullable`&lt;`int`&gt; | targetId |   |
| `string` | command |   |
| `IEnumerable`&lt;`string`&gt; | arguments |   |
| [`Server`](./sharedlibrarycore-Server) | server |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
