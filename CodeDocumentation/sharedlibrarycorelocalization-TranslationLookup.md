# TranslationLookup `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Localization
  SharedLibraryCore.Localization.TranslationLookup[[TranslationLookup]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.ITranslationLookup[[ITranslationLookup]]
  class SharedLibraryCore.Interfaces.ITranslationLookup interfaceStyle;
  end
SharedLibraryCore.Interfaces.ITranslationLookup --> SharedLibraryCore.Localization.TranslationLookup
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Item`](#item) | `get` |
| `Dictionary`&lt;`string`, `string`&gt; | [`Set`](#set) | `get, set` |

## Details
### Inheritance
 - [
`ITranslationLookup`
](./sharedlibrarycoreinterfaces-ITranslationLookup)

### Constructors
#### TranslationLookup
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/MasterCommunication.cs#L30)
```csharp
public TranslationLookup()
```

### Properties
#### Set
```csharp
public Dictionary<string, string> Set { get; set; }
```

#### Item
```csharp
public virtual string Item { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
