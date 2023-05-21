# IPropertyExtender `Internal interface`

## Description
describes the capability of extending properties by name

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Abstractions
  Data.Abstractions.IPropertyExtender[[IPropertyExtender]]
  class Data.Abstractions.IPropertyExtender interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `T` | [`GetAdditionalProperty`](#getadditionalproperty)(`string` name) |
| `void` | [`SetAdditionalProperty`](#setadditionalproperty)(`string` name, `object` value)<br>adds or updates property by name |

## Details
### Summary
describes the capability of extending properties by name

### Methods
#### SetAdditionalProperty
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Services/PenaltyService.cs#L16707566)
```csharp
public void SetAdditionalProperty(string name, object value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name | unique name of the property |
| `object` | value | value of the property |

##### Summary
adds or updates property by name

#### GetAdditionalProperty
```csharp
public T GetAdditionalProperty<T>(string name)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
