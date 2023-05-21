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
| [`ITranslationLookup`](./sharedlibrarycoreinterfaces-ITranslationLookup) | [`Initialize`](#initialize)(`ILogger` logger, [`IMasterApi`](./iw4madminapplicationapimaster-IMasterApi) apiInstance, [`ApplicationConfiguration`](./sharedlibrarycoreconfiguration-ApplicationConfiguration) applicationConfiguration) |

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
| [`IMasterApi`](./iw4madminapplicationapimaster-IMasterApi) | apiInstance |   |
| [`ApplicationConfiguration`](./sharedlibrarycoreconfiguration-ApplicationConfiguration) | applicationConfiguration |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
