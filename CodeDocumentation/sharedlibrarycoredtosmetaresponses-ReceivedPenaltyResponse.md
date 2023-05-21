# ReceivedPenaltyResponse `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos.Meta.Responses
  SharedLibraryCore.Dtos.Meta.Responses.ReceivedPenaltyResponse[[ReceivedPenaltyResponse]]
  SharedLibraryCore.Dtos.Meta.Responses.BaseMetaResponse[[BaseMetaResponse]]
  end
SharedLibraryCore.Dtos.Meta.Responses.BaseMetaResponse --> SharedLibraryCore.Dtos.Meta.Responses.ReceivedPenaltyResponse
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`AutomatedOffense`](#automatedoffense) | `get, set` |
| `Nullable`&lt;`DateTime`&gt; | [`ExpirationDate`](#expirationdate) | `get, set` |
| `string` | [`ExpiresInText`](#expiresintext) | `get` |
| `bool` | [`IsLinked`](#islinked) | `get, set` |
| `string` | [`LengthText`](#lengthtext) | `get` |
| `int` | [`LinkedClientId`](#linkedclientid) | `get, set` |
| `int` | [`OffenderClientId`](#offenderclientid) | `get, set` |
| `string` | [`OffenderName`](#offendername) | `get, set` |
| `string` | [`Offense`](#offense) | `get, set` |
| `int` | [`PenaltyId`](#penaltyid) | `get, set` |
| `PenaltyType` | [`PenaltyType`](#penaltytype) | `get, set` |
| `int` | [`PunisherClientId`](#punisherclientid) | `get, set` |
| `string` | [`PunisherName`](#punishername) | `get, set` |

## Details
### Inheritance
 - [
`BaseMetaResponse`
](./sharedlibrarycoredtosmetaresponses-BaseMetaResponse)

### Constructors
#### ReceivedPenaltyResponse
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/BaseConfigurationHandlerV2.cs#L207)
```csharp
public ReceivedPenaltyResponse()
```

### Properties
#### PenaltyId
```csharp
public int PenaltyId { get; set; }
```

#### OffenderClientId
```csharp
public int OffenderClientId { get; set; }
```

#### OffenderName
```csharp
public string OffenderName { get; set; }
```

#### PunisherName
```csharp
public string PunisherName { get; set; }
```

#### PunisherClientId
```csharp
public int PunisherClientId { get; set; }
```

#### PenaltyType
```csharp
public PenaltyType PenaltyType { get; set; }
```

#### Offense
```csharp
public string Offense { get; set; }
```

#### AutomatedOffense
```csharp
public string AutomatedOffense { get; set; }
```

#### ExpirationDate
```csharp
public Nullable<DateTime> ExpirationDate { get; set; }
```

#### ExpiresInText
```csharp
public string ExpiresInText { get; }
```

#### LengthText
```csharp
public string LengthText { get; }
```

#### IsLinked
```csharp
public bool IsLinked { get; set; }
```

#### LinkedClientId
```csharp
public int LinkedClientId { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
