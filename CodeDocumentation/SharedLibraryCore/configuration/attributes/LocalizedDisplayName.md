# LocalizedDisplayName `Internal class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Configuration.Attributes
  SharedLibraryCore.Configuration.Attributes.LocalizedDisplayName[[LocalizedDisplayName]]
  end
  subgraph System.ComponentModel
System.ComponentModel.DisplayNameAttribute[[DisplayNameAttribute]]
  end
System.ComponentModel.DisplayNameAttribute --> SharedLibraryCore.Configuration.Attributes.LocalizedDisplayName
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`DisplayName`](#displayname) | `get` |

## Details
### Inheritance
 - `DisplayNameAttribute`

### Constructors
#### LocalizedDisplayName
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/Attributes/LocalizedDisplayName.cs#L9)
```csharp
public LocalizedDisplayName(string localizationKey)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | localizationKey |   |

### Properties
#### DisplayName
```csharp
public override string DisplayName { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
