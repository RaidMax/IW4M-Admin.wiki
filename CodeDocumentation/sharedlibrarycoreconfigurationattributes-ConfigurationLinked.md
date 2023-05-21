# ConfigurationLinked `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Configuration.Attributes
  SharedLibraryCore.Configuration.Attributes.ConfigurationLinked[[ConfigurationLinked]]
  end
  subgraph System
System.Attribute[[Attribute]]
  end
System.Attribute --> SharedLibraryCore.Configuration.Attributes.ConfigurationLinked
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string``[]` | [`LinkedPropertyNames`](#linkedpropertynames) | `get, set` |

## Details
### Inheritance
 - `Attribute`

### Constructors
#### ConfigurationLinked
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/Attributes/ConfigurationLinked.cs#L8)
```csharp
public ConfigurationLinked(string[] linkedPropertyNames)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string``[]` | linkedPropertyNames |   |

### Properties
#### LinkedPropertyNames
```csharp
public string LinkedPropertyNames { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
