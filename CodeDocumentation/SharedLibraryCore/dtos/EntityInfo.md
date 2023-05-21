# EntityInfo `Public class`

## Description
This class holds the basic info for api entities

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos
  SharedLibraryCore.Dtos.EntityInfo[[EntityInfo]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `long` | [`Id`](#id) | `get, set` |
| `string` | [`Name`](#name) | `get, set` |

## Details
### Summary
This class holds the basic info for api entities

### Constructors
#### EntityInfo
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/Sqlite/20180502195450_Update.Designer.cs#L19)
```csharp
public EntityInfo()
```

### Properties
#### Id
```csharp
public long Id { get; set; }
```

#### Name
```csharp
public string Name { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
