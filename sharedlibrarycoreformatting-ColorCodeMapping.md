# ColorCodeMapping `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Formatting
  SharedLibraryCore.Formatting.ColorCodeMapping[[ColorCodeMapping]]
  end
  subgraph System.Collections.Generic
System.Collections.Generic.Dictionary_2[[Dictionary]]
  end
System.Collections.Generic.Dictionary_2 --> SharedLibraryCore.Formatting.ColorCodeMapping
```

## Details
### Inheritance
 - `Dictionary`&lt;`string`, `string`&gt;

### Constructors
#### ColorCodeMapping
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L16707566)
```csharp
public ColorCodeMapping()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
