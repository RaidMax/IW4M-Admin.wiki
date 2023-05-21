# RemoteAssemblyHandler `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Misc
  IW4MAdmin.Application.Misc.RemoteAssemblyHandler[[RemoteAssemblyHandler]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IRemoteAssemblyHandler[[IRemoteAssemblyHandler]]
  class SharedLibraryCore.Interfaces.IRemoteAssemblyHandler interfaceStyle;
  end
SharedLibraryCore.Interfaces.IRemoteAssemblyHandler --> IW4MAdmin.Application.Misc.RemoteAssemblyHandler
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `IEnumerable`&lt;`Assembly`&gt; | [`DecryptAssemblies`](#decryptassemblies)(`string``[]` encryptedAssemblies) |
| `IEnumerable`&lt;`string`&gt; | [`DecryptScripts`](#decryptscripts)(`string``[]` encryptedScripts) |

## Details
### Inheritance
 - [
`IRemoteAssemblyHandler`
](./sharedlibrarycoreinterfaces-IRemoteAssemblyHandler)

### Constructors
#### RemoteAssemblyHandler
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/RemoteAssemblyHandler.cs#L24)
```csharp
public RemoteAssemblyHandler(ILogger<RemoteAssemblyHandler> logger, ApplicationConfiguration appconfig)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`RemoteAssemblyHandler`](iw4madminapplicationmisc-RemoteAssemblyHandler)&gt; | logger |   |
| [`ApplicationConfiguration`](./sharedlibrarycoreconfiguration-ApplicationConfiguration) | appconfig |   |

### Methods
#### DecryptAssemblies
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/RemoteAssemblyHandler.cs#L31)
```csharp
public virtual IEnumerable<Assembly> DecryptAssemblies(string[] encryptedAssemblies)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string``[]` | encryptedAssemblies |   |

#### DecryptScripts
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/RemoteAssemblyHandler.cs#L37)
```csharp
public virtual IEnumerable<string> DecryptScripts(string[] encryptedScripts)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string``[]` | encryptedScripts |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
