# EFWeaponAttachmentCombo `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Client.Stats.Reference
  Data.Models.Client.Stats.Reference.EFWeaponAttachmentCombo[[EFWeaponAttachmentCombo]]
  end
  subgraph Data.Abstractions
  Data.Abstractions.IUniqueId[[IUniqueId]]
  class Data.Abstractions.IUniqueId interfaceStyle;
  end
  subgraph Stats.Models
  Stats.Models.AuditFields[[AuditFields]]
  end
Data.Abstractions.IUniqueId --> Data.Models.Client.Stats.Reference.EFWeaponAttachmentCombo
Stats.Models.AuditFields --> Data.Models.Client.Stats.Reference.EFWeaponAttachmentCombo
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFWeaponAttachment`](./datamodelsclientstatsreference-EFWeaponAttachment) | [`Attachment1`](#attachment1) | `get, set` |
| `int` | [`Attachment1Id`](#attachment1id) | `get, set` |
| [`EFWeaponAttachment`](./datamodelsclientstatsreference-EFWeaponAttachment) | [`Attachment2`](#attachment2) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`Attachment2Id`](#attachment2id) | `get, set` |
| [`EFWeaponAttachment`](./datamodelsclientstatsreference-EFWeaponAttachment) | [`Attachment3`](#attachment3) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`Attachment3Id`](#attachment3id) | `get, set` |
| `Game` | [`Game`](#game) | `get, set` |
| `long` | [`Id`](#id) | `get` |
| `string` | [`Value`](#value) | `get` |
| `int` | [`WeaponAttachmentComboId`](#weaponattachmentcomboid) | `get, set` |

## Details
### Inheritance
 - [
`IUniqueId`
](./dataabstractions-IUniqueId)
 - [
`AuditFields`
](./statsmodels-AuditFields)

### Constructors
#### EFWeaponAttachmentCombo
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dtos/CommandResponseInfo.cs#L6)
```csharp
public EFWeaponAttachmentCombo()
```

### Properties
#### WeaponAttachmentComboId
```csharp
public int WeaponAttachmentComboId { get; set; }
```

#### Game
```csharp
public Game Game { get; set; }
```

#### Attachment1Id
```csharp
public int Attachment1Id { get; set; }
```

#### Attachment1
```csharp
public virtual EFWeaponAttachment Attachment1 { get; set; }
```

#### Attachment2Id
```csharp
public Nullable<int> Attachment2Id { get; set; }
```

#### Attachment2
```csharp
public virtual EFWeaponAttachment Attachment2 { get; set; }
```

#### Attachment3Id
```csharp
public Nullable<int> Attachment3Id { get; set; }
```

#### Attachment3
```csharp
public virtual EFWeaponAttachment Attachment3 { get; set; }
```

#### Id
```csharp
public virtual long Id { get; }
```

#### Value
```csharp
public virtual string Value { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
