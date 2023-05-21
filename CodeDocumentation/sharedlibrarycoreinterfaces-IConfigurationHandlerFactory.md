# IConfigurationHandlerFactory `Public interface`

## Description
defines the capabilities of the configuration handler factory
            used to generate new instance of configuration handlers

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IConfigurationHandlerFactory[[IConfigurationHandlerFactory]]
  class SharedLibraryCore.Interfaces.IConfigurationHandlerFactory interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`IConfigurationHandler`](./sharedlibrarycoreinterfaces-IConfigurationHandlerT)&lt;`T`&gt; | [`GetConfigurationHandler`](#getconfigurationhandler)(`string` name) |
| `Task`&lt;[`IConfigurationHandler`](./sharedlibrarycoreinterfaces-IConfigurationHandlerT)&lt;`T`&gt;&gt; | [`GetConfigurationHandlerAsync`](#getconfigurationhandlerasync)(`string` name) |

## Details
### Summary
defines the capabilities of the configuration handler factory
            used to generate new instance of configuration handlers

### Methods
#### GetConfigurationHandler
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/ParserMatchResult.cs#L19)
```csharp
public IConfigurationHandler<T> GetConfigurationHandler<T>(string name)
where T : IBaseConfiguration
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name |   |

#### GetConfigurationHandlerAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFChangeHistory.cs#L26)
```csharp
public Task<IConfigurationHandler<T>> GetConfigurationHandlerAsync<T>(string name)
where T : IBaseConfiguration
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
