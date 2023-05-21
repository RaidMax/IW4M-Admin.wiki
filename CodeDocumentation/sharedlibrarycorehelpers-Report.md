# Report `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Helpers
  SharedLibraryCore.Helpers.Report[[Report]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | [`Origin`](#origin) | `get, set` |
| `string` | [`Reason`](#reason) | `get, set` |
| `DateTime` | [`ReportedOn`](#reportedon) | `get, set` |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | [`Target`](#target) | `get, set` |

## Details
### Constructors
#### Report
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/Stats/EFACSnapshot.cs#L36)
```csharp
public Report()
```

### Properties
#### Target
```csharp
public EFClient Target { get; set; }
```

#### Origin
```csharp
public EFClient Origin { get; set; }
```

#### Reason
```csharp
public string Reason { get; set; }
```

#### ReportedOn
```csharp
public DateTime ReportedOn { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
