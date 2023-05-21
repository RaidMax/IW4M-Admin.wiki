# IGeoLocationService `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IGeoLocationService[[IGeoLocationService]]
  class SharedLibraryCore.Interfaces.IGeoLocationService interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;[`IGeoLocationResult`](./sharedlibrarycoreinterfaces-IGeoLocationResult)&gt; | [`Locate`](#locate)(`string` address) |

## Details
### Methods
#### Locate
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/GameLogEventDetection.cs#L20)
```csharp
public Task<IGeoLocationResult> Locate(string address)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | address |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
