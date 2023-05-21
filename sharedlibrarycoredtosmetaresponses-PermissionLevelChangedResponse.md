# PermissionLevelChangedResponse `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos.Meta.Responses
  SharedLibraryCore.Dtos.Meta.Responses.PermissionLevelChangedResponse[[PermissionLevelChangedResponse]]
  SharedLibraryCore.Dtos.Meta.Responses.BaseMetaResponse[[BaseMetaResponse]]
  end
SharedLibraryCore.Dtos.Meta.Responses.BaseMetaResponse --> SharedLibraryCore.Dtos.Meta.Responses.PermissionLevelChangedResponse
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`ChangedById`](#changedbyid) | `get, set` |
| `string` | [`ChangedByName`](#changedbyname) | `get, set` |
| `Permission` | [`CurrentPermissionLevel`](#currentpermissionlevel) | `get` |
| `string` | [`CurrentPermissionLevelValue`](#currentpermissionlevelvalue) | `get, set` |
| `Permission` | [`PreviousPermissionLevel`](#previouspermissionlevel) | `get` |
| `string` | [`PreviousPermissionLevelValue`](#previouspermissionlevelvalue) | `get, set` |

## Details
### Inheritance
 - [
`BaseMetaResponse`
](./sharedlibrarycoredtosmetaresponses-BaseMetaResponse)

### Constructors
#### PermissionLevelChangedResponse
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/Postgresql/20180605191706_AddEFACSnapshots.cs#L127)
```csharp
public PermissionLevelChangedResponse()
```

### Properties
#### PreviousPermissionLevel
```csharp
public Permission PreviousPermissionLevel { get; }
```

#### PreviousPermissionLevelValue
```csharp
public string PreviousPermissionLevelValue { get; set; }
```

#### CurrentPermissionLevel
```csharp
public Permission CurrentPermissionLevel { get; }
```

#### CurrentPermissionLevelValue
```csharp
public string CurrentPermissionLevelValue { get; set; }
```

#### ChangedById
```csharp
public int ChangedById { get; set; }
```

#### ChangedByName
```csharp
public string ChangedByName { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
