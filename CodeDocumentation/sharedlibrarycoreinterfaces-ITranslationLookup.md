# ITranslationLookup `Public interface`

## Description
Defines the translation lookup capabilities for DI

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.ITranslationLookup[[ITranslationLookup]]
  class SharedLibraryCore.Interfaces.ITranslationLookup interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Item`](#item) | `get` |

## Details
### Summary
Defines the translation lookup capabilities for DI

### Properties
#### Item
```csharp
public string Item { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
