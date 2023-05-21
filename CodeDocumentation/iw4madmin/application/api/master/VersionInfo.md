# VersionInfo `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.API.Master
  IW4MAdmin.Application.API.Master.VersionInfo[[VersionInfo]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`BuildNumber`](../../../../sharedlibrarycore/helpers/BuildNumber.md) | [`CurrentVersionPrerelease`](#currentversionprerelease) | `get, set` |
| [`BuildNumber`](../../../../sharedlibrarycore/helpers/BuildNumber.md) | [`CurrentVersionStable`](#currentversionstable) | `get, set` |

## Details
### Constructors
#### VersionInfo
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/EFClient.cs#L66)
```csharp
public VersionInfo()
```

### Properties
#### CurrentVersionStable
```csharp
public BuildNumber CurrentVersionStable { get; set; }
```

#### CurrentVersionPrerelease
```csharp
public BuildNumber CurrentVersionPrerelease { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
