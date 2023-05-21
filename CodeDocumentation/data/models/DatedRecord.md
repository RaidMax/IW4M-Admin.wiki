# DatedRecord `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models
  Data.Models.DatedRecord[[DatedRecord]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `DateTimeOffset` | [`CreatedDateTime`](#createddatetime) | `get, set` |
| `Nullable`&lt;`DateTimeOffset`&gt; | [`UpdatedDateTime`](#updateddatetime) | `get, set` |

## Details
### Constructors
#### DatedRecord
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/DatedRecord.cs#L7)
```csharp
public DatedRecord()
```

### Properties
#### CreatedDateTime
```csharp
public DateTimeOffset CreatedDateTime { get; set; }
```

#### UpdatedDateTime
```csharp
public Nullable<DateTimeOffset> UpdatedDateTime { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
