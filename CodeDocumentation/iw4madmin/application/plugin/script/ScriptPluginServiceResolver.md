# ScriptPluginServiceResolver `Public class`

## Description
implementation of IScriptPluginServiceResolver

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Plugin.Script
  IW4MAdmin.Application.Plugin.Script.ScriptPluginServiceResolver[[ScriptPluginServiceResolver]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IScriptPluginServiceResolver[[IScriptPluginServiceResolver]]
  class SharedLibraryCore.Interfaces.IScriptPluginServiceResolver interfaceStyle;
  end
SharedLibraryCore.Interfaces.IScriptPluginServiceResolver --> IW4MAdmin.Application.Plugin.Script.ScriptPluginServiceResolver
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `object` | [`ResolveService`](#resolveservice-12)(`...`) |

## Details
### Summary
implementation of IScriptPluginServiceResolver

### Inheritance
 - [
`IScriptPluginServiceResolver`
](../../../../sharedlibrarycore/interfaces/IScriptPluginServiceResolver.md)

### Constructors
#### ScriptPluginServiceResolver
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginServiceResolver.cs#L14)
```csharp
public ScriptPluginServiceResolver(IServiceProvider serviceProvider)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IServiceProvider` | serviceProvider |   |

### Methods
#### ResolveService [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginServiceResolver.cs#L20)
```csharp
public virtual object ResolveService(string serviceName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | serviceName |   |

#### ResolveService [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginServiceResolver.cs#L26)
```csharp
public virtual object ResolveService(string serviceName, string[] genericParameters)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | serviceName |   |
| `string``[]` | genericParameters |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
