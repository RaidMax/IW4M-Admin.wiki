# ConfigurationHandlerFactory `Public class`

## Description
implementation of IConfigurationHandlerFactory
            provides base functionality to create configuration handlers

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Factories
  IW4MAdmin.Application.Factories.ConfigurationHandlerFactory[[ConfigurationHandlerFactory]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IConfigurationHandlerFactory[[IConfigurationHandlerFactory]]
  class SharedLibraryCore.Interfaces.IConfigurationHandlerFactory interfaceStyle;
  end
SharedLibraryCore.Interfaces.IConfigurationHandlerFactory --> IW4MAdmin.Application.Factories.ConfigurationHandlerFactory
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`IConfigurationHandler`](../../../sharedlibrarycore/interfaces/IConfigurationHandlerT.md)&lt;`T`&gt; | [`GetConfigurationHandler`](#getconfigurationhandler)(`string` name) |
| `Task`&lt;[`IConfigurationHandler`](../../../sharedlibrarycore/interfaces/IConfigurationHandlerT.md)&lt;`T`&gt;&gt; | [`GetConfigurationHandlerAsync`](#getconfigurationhandlerasync)(`string` name) |

## Details
### Summary
implementation of IConfigurationHandlerFactory
            provides base functionality to create configuration handlers

### Inheritance
 - [
`IConfigurationHandlerFactory`
](../../../sharedlibrarycore/interfaces/IConfigurationHandlerFactory.md)

### Constructors
#### ConfigurationHandlerFactory
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Zombie/ZombieAggregateClientStat.cs#L31)
```csharp
public ConfigurationHandlerFactory()
```

### Methods
#### GetConfigurationHandler
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Factories/ConfigurationHandlerFactory.cs#L20)
```csharp
public virtual IConfigurationHandler<T> GetConfigurationHandler<T>(string name)
where T : IBaseConfiguration
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name |   |

#### GetConfigurationHandlerAsync
```csharp
public virtual async Task<IConfigurationHandler<T>> GetConfigurationHandlerAsync<T>(string name)
where T : IBaseConfiguration
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
