# ConfigurationException `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Exceptions
  SharedLibraryCore.Exceptions.ConfigurationException[[ConfigurationException]]
  end
  subgraph System
System.Exception[[Exception]]
  end
System.Exception --> SharedLibraryCore.Exceptions.ConfigurationException
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`ConfigurationFileName`](#configurationfilename) | `get, set` |
| `string``[]` | [`Errors`](#errors) | `get, set` |

## Details
### Inheritance
 - `Exception`

### Constructors
#### ConfigurationException
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Exceptions/ConfigurationException.cs#L7)
```csharp
public ConfigurationException(string message)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | message |   |

### Properties
#### Errors
```csharp
public string Errors { get; set; }
```

#### ConfigurationFileName
```csharp
public string ConfigurationFileName { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
