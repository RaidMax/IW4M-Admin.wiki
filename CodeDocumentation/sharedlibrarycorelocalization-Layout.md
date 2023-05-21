# Layout `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Localization
  SharedLibraryCore.Localization.Layout[[Layout]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `CultureInfo` | [`Culture`](#culture) | `get, private set` |
| [`TranslationLookup`](./sharedlibrarycorelocalization-TranslationLookup) | [`LocalizationIndex`](#localizationindex) | `get, set` |
| `string` | [`LocalizationName`](#localizationname) | `get, set` |

## Details
### Constructors
#### Layout
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Localization/Layout.cs#L11)
```csharp
public Layout(Dictionary<string, string> set)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Dictionary`&lt;`string`, `string`&gt; | set |   |

### Properties
#### LocalizationName
```csharp
public string LocalizationName { get; set; }
```

#### LocalizationIndex
```csharp
public TranslationLookup LocalizationIndex { get; set; }
```

#### Culture
```csharp
public CultureInfo Culture { get; private set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
