# EFChangeHistory `Public class`

## Description
This class models the change to different entities

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models
  Data.Models.EFChangeHistory[[EFChangeHistory]]
  Data.Models.SharedEntity[[SharedEntity]]
  end
Data.Models.SharedEntity --> Data.Models.EFChangeHistory
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`ChangeHistoryId`](#changehistoryid) | `get, set` |
| `string` | [`Comment`](#comment) | `get, set` |
| `string` | [`CurrentValue`](#currentvalue) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`ImpersonationEntityId`](#impersonationentityid) | `get, set` |
| `int` | [`OriginEntityId`](#originentityid) | `get, set` |
| `string` | [`PreviousValue`](#previousvalue) | `get, set` |
| `int` | [`TargetEntityId`](#targetentityid) | `get, set` |
| `DateTime` | [`TimeChanged`](#timechanged) | `get, set` |
| `ChangeType` | [`TypeOfChange`](#typeofchange) | `get, set` |

## Details
### Summary
This class models the change to different entities

### Inheritance
 - [
`SharedEntity`
](./datamodels-SharedEntity)

### Nested types
#### Enums
 - `ChangeType`

### Constructors
#### EFChangeHistory
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/RemoteAssemblyHandler.cs#L50)
```csharp
public EFChangeHistory()
```

### Properties
#### ChangeHistoryId
```csharp
public int ChangeHistoryId { get; set; }
```

#### OriginEntityId
```csharp
public int OriginEntityId { get; set; }
```

#### TargetEntityId
```csharp
public int TargetEntityId { get; set; }
```

#### ImpersonationEntityId
```csharp
public Nullable<int> ImpersonationEntityId { get; set; }
```

#### TypeOfChange
```csharp
public ChangeType TypeOfChange { get; set; }
```

#### TimeChanged
```csharp
public DateTime TimeChanged { get; set; }
```

#### Comment
```csharp
public string Comment { get; set; }
```

#### PreviousValue
```csharp
public string PreviousValue { get; set; }
```

#### CurrentValue
```csharp
public string CurrentValue { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
