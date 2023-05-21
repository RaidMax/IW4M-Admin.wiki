# SharedInfo `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos
  SharedLibraryCore.Dtos.SharedInfo[[SharedInfo]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`Id`](#id) | `get, set` |
| `bool` | [`Sensitive`](#sensitive) | `get, set` |
| `bool` | [`Show`](#show) | `get, set` |

## Details
### Constructors
#### SharedInfo
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dtos/SharedInfo.cs#L6)
```csharp
public SharedInfo()
```

### Properties
#### Sensitive
```csharp
public virtual bool Sensitive { get; set; }
```

#### Show
```csharp
public bool Show { get; set; }
```

#### Id
```csharp
public int Id { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
