# IScriptPluginServiceResolver `Public interface`

## Description
interface used to dynamically resolve services by string name

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IScriptPluginServiceResolver[[IScriptPluginServiceResolver]]
  class SharedLibraryCore.Interfaces.IScriptPluginServiceResolver interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `object` | [`ResolveService`](#resolveservice-12)(`...`)<br>resolves a service with the given name |

## Details
### Summary
interface used to dynamically resolve services by string name

### Methods
#### ResolveService [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/API/Master/ApiServer.cs#L29)
```csharp
public object ResolveService(string serviceName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | serviceName | class name of service |

##### Summary
resolves a service with the given name

##### Returns


#### ResolveService [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/API/Master/ApiServer.cs#L29)
```csharp
public object ResolveService(string serviceName, string[] genericParameters)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | serviceName | class name of service |
| `string``[]` | genericParameters | generic class names |

##### Summary
resolves a service with the given name and generic params

##### Returns


*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
