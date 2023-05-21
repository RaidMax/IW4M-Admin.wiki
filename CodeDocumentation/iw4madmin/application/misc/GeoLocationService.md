# GeoLocationService `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Misc
  IW4MAdmin.Application.Misc.GeoLocationService[[GeoLocationService]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IGeoLocationService[[IGeoLocationService]]
  class SharedLibraryCore.Interfaces.IGeoLocationService interfaceStyle;
  end
SharedLibraryCore.Interfaces.IGeoLocationService --> IW4MAdmin.Application.Misc.GeoLocationService
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;[`IGeoLocationResult`](../../../sharedlibrarycore/interfaces/IGeoLocationResult.md)&gt; | [`Locate`](#locate)(`string` address) |

## Details
### Inheritance
 - [
`IGeoLocationService`
](../../../sharedlibrarycore/interfaces/IGeoLocationService.md)

### Constructors
#### GeoLocationService
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/GeoLocationService.cs#L13)
```csharp
public GeoLocationService(string sourceAddress)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | sourceAddress |   |

### Methods
#### Locate
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/GeoLocationService.cs#L19)
```csharp
public virtual Task<IGeoLocationResult> Locate(string address)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | address |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
