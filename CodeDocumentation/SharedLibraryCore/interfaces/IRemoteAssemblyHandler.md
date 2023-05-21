# IRemoteAssemblyHandler `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IRemoteAssemblyHandler[[IRemoteAssemblyHandler]]
  class SharedLibraryCore.Interfaces.IRemoteAssemblyHandler interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `IEnumerable`&lt;`Assembly`&gt; | [`DecryptAssemblies`](#decryptassemblies)(`string``[]` encryptedAssemblies) |
| `IEnumerable`&lt;`string`&gt; | [`DecryptScripts`](#decryptscripts)(`string``[]` encryptedScripts) |

## Details
### Methods
#### DecryptAssemblies
```csharp
public IEnumerable<Assembly> DecryptAssemblies(string[] encryptedAssemblies)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string``[]` | encryptedAssemblies |   |

#### DecryptScripts
```csharp
public IEnumerable<string> DecryptScripts(string[] encryptedScripts)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string``[]` | encryptedScripts |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
