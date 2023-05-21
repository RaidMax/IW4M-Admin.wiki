# RemoteCommandService `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Misc
  IW4MAdmin.Application.Misc.RemoteCommandService[[RemoteCommandService]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IRemoteCommandService[[IRemoteCommandService]]
  class SharedLibraryCore.Interfaces.IRemoteCommandService interfaceStyle;
  end
SharedLibraryCore.Interfaces.IRemoteCommandService --> IW4MAdmin.Application.Misc.RemoteCommandService
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`IEnumerable`&lt;[`CommandResponseInfo`](./sharedlibrarycoredtos-CommandResponseInfo)&gt;&gt; | [`Execute`](#execute)(`int` originId, `Nullable`&lt;`int`&gt; targetId, `string` command, `IEnumerable`&lt;`string`&gt; arguments, [`Server`](./sharedlibrarycore-Server) server) |
| `Task`&lt;(`bool` Item1, `IEnumerable`&lt;[`CommandResponseInfo`](./sharedlibrarycoredtos-CommandResponseInfo)&gt; Item2)&gt; | [`ExecuteWithResult`](#executewithresult)(`int` originId, `Nullable`&lt;`int`&gt; targetId, `string` command, `IEnumerable`&lt;`string`&gt; arguments, [`Server`](./sharedlibrarycore-Server) server) |

## Details
### Inheritance
 - [
`IRemoteCommandService`
](./sharedlibrarycoreinterfaces-IRemoteCommandService)

### Constructors
#### RemoteCommandService
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/RemoteCommandService.cs#L21)
```csharp
public RemoteCommandService(ILogger<RemoteCommandService> logger, ApplicationConfiguration appConfig, ClientService clientService)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`RemoteCommandService`](iw4madminapplicationmisc-RemoteCommandService)&gt; | logger |   |
| [`ApplicationConfiguration`](./sharedlibrarycoreconfiguration-ApplicationConfiguration) | appConfig |   |
| [`ClientService`](./sharedlibrarycoreservices-ClientService) | clientService |   |

### Methods
#### Execute
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFMeta.cs#L17)
```csharp
public virtual async Task<IEnumerable<CommandResponseInfo>> Execute(int originId, Nullable<int> targetId, string command, IEnumerable<string> arguments, Server server)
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
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFMeta.cs#L19)
```csharp
public virtual async Task<(bool Item1, IEnumerable<CommandResponseInfo> Item2)> ExecuteWithResult(int originId, Nullable<int> targetId, string command, IEnumerable<string> arguments, Server server)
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
