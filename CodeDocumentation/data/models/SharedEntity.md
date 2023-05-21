# SharedEntity `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models
  Data.Models.SharedEntity[[SharedEntity]]
  end
  subgraph Data.Abstractions
  Data.Abstractions.IPropertyExtender[[IPropertyExtender]]
  class Data.Abstractions.IPropertyExtender interfaceStyle;
  end
Data.Abstractions.IPropertyExtender --> Data.Models.SharedEntity
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`Active`](#active)<br>indicates if the entity is active | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`CopyAdditionalProperties`](#copyadditionalproperties)([`SharedEntity`](data/models/SharedEntity.md) source) |
| `T` | [`GetAdditionalProperty`](#getadditionalproperty)(`string` name) |
| `void` | [`SetAdditionalProperty`](#setadditionalproperty)(`string` name, `object` value) |

## Details
### Inheritance
 - [
`IPropertyExtender`
](../abstractions/IPropertyExtender.md)

### Constructors
#### SharedEntity
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/SharedEntity.cs#L13)
```csharp
public SharedEntity()
```

### Methods
#### GetAdditionalProperty
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/SharedEntity.cs#L21)
```csharp
public virtual T GetAdditionalProperty<T>(string name)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name |   |

#### SetAdditionalProperty
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/BaseConfigurationHandlerV2.cs#L21)
```csharp
public virtual void SetAdditionalProperty(string name, object value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name |   |
| `object` | value |   |

#### CopyAdditionalProperties
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/BaseConfigurationHandlerV2.cs#L45)
```csharp
public void CopyAdditionalProperties(SharedEntity source)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`SharedEntity`](data/models/SharedEntity.md) | source |   |

### Properties
#### Active
```csharp
public bool Active { get; set; }
```
##### Summary
indicates if the entity is active

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
