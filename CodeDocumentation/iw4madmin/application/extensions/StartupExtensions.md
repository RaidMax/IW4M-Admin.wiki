# StartupExtensions `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Extensions
  IW4MAdmin.Application.Extensions.StartupExtensions[[StartupExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `IServiceCollection` | [`AddBaseLogger`](#addbaselogger)(`IServiceCollection` services, [`ApplicationConfiguration`](../../../sharedlibrarycore/configuration/ApplicationConfiguration.md) appConfig) |
| `IServiceCollection` | [`AddDatabaseContextOptions`](#adddatabasecontextoptions)(`IServiceCollection` services, [`ApplicationConfiguration`](../../../sharedlibrarycore/configuration/ApplicationConfiguration.md) appConfig) |

## Details
### Methods
#### AddBaseLogger
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Extensions/StartupExtensions.cs#L24)
```csharp
public static IServiceCollection AddBaseLogger(IServiceCollection services, ApplicationConfiguration appConfig)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IServiceCollection` | services |   |
| [`ApplicationConfiguration`](../../../sharedlibrarycore/configuration/ApplicationConfiguration.md) | appConfig |   |

#### AddDatabaseContextOptions
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Extensions/StartupExtensions.cs#L16707566)
```csharp
public static IServiceCollection AddDatabaseContextOptions(IServiceCollection services, ApplicationConfiguration appConfig)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IServiceCollection` | services |   |
| [`ApplicationConfiguration`](../../../sharedlibrarycore/configuration/ApplicationConfiguration.md) | appConfig |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
