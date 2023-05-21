# Configure `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Localization
  IW4MAdmin.Application.Localization.Configure[[Configure]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| [`ITranslationLookup`](../../../sharedlibrarycore/interfaces/ITranslationLookup.md) | [`Initialize`](#initialize)(`ILogger` logger, [`IMasterApi`](../api/master/IMasterApi.md) apiInstance, [`ApplicationConfiguration`](../../../sharedlibrarycore/configuration/ApplicationConfiguration.md) applicationConfiguration) |

## Details
### Methods
#### Initialize
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Localization/Configure.cs#L18)
```csharp
public static ITranslationLookup Initialize(ILogger logger, IMasterApi apiInstance, ApplicationConfiguration applicationConfiguration)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger` | logger |   |
| [`IMasterApi`](../api/master/IMasterApi.md) | apiInstance |   |
| [`ApplicationConfiguration`](../../../sharedlibrarycore/configuration/ApplicationConfiguration.md) | applicationConfiguration |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
