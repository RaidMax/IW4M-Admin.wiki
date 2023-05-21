# EFPenalty `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models
  Data.Models.EFPenalty[[EFPenalty]]
  Data.Models.SharedEntity[[SharedEntity]]
  end
Data.Models.SharedEntity --> Data.Models.EFPenalty
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`AutomatedOffense`](#automatedoffense) | `get, set` |
| `Nullable`&lt;`DateTime`&gt; | [`Expires`](#expires) | `get, set` |
| `bool` | [`IsEvadedOffense`](#isevadedoffense) | `get, set` |
| [`EFAliasLink`](./datamodels-EFAliasLink) | [`Link`](#link) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`LinkId`](#linkid) | `get, set` |
| [`EFClient`](./datamodelsclient-EFClient) | [`Offender`](#offender) | `get, set` |
| `int` | [`OffenderId`](#offenderid) | `get, set` |
| `string` | [`Offense`](#offense) | `get, set` |
| `int` | [`PenaltyId`](#penaltyid) | `get, set` |
| [`EFClient`](./datamodelsclient-EFClient) | [`Punisher`](#punisher) | `get, set` |
| `int` | [`PunisherId`](#punisherid) | `get, set` |
| `PenaltyType` | [`Type`](#type) | `get, set` |
| `DateTime` | [`When`](#when) | `get, set` |

## Details
### Inheritance
 - [
`SharedEntity`
](./datamodels-SharedEntity)

### Nested types
#### Enums
 - `PenaltyType`

### Constructors
#### EFPenalty
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Meta/MetaRegistration.cs#L34)
```csharp
public EFPenalty()
```

### Properties
#### PenaltyId
```csharp
public int PenaltyId { get; set; }
```

#### LinkId
```csharp
public Nullable<int> LinkId { get; set; }
```

#### Link
```csharp
public virtual EFAliasLink Link { get; set; }
```

#### OffenderId
```csharp
public int OffenderId { get; set; }
```

#### Offender
```csharp
public virtual EFClient Offender { get; set; }
```

#### PunisherId
```csharp
public int PunisherId { get; set; }
```

#### Punisher
```csharp
public virtual EFClient Punisher { get; set; }
```

#### When
```csharp
public DateTime When { get; set; }
```

#### Expires
```csharp
public Nullable<DateTime> Expires { get; set; }
```

#### Offense
```csharp
public string Offense { get; set; }
```

#### AutomatedOffense
```csharp
public string AutomatedOffense { get; set; }
```

#### IsEvadedOffense
```csharp
public bool IsEvadedOffense { get; set; }
```

#### Type
```csharp
public PenaltyType Type { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
