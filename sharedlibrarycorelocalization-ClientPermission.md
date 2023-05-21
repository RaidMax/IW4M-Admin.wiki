# ClientPermission `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Localization
  SharedLibraryCore.Localization.ClientPermission[[ClientPermission]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Permission` | [`Level`](#level) | `get, set` |
| `string` | [`Name`](#name) | `get, set` |

## Details
### Constructors
#### ClientPermission
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/DatedRecord.cs#L7)
```csharp
public ClientPermission()
```

### Properties
#### Level
```csharp
public Permission Level { get; set; }
```

#### Name
```csharp
public string Name { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
