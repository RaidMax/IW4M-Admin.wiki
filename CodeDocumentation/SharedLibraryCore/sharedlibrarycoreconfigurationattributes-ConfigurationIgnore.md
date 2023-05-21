# ConfigurationIgnore `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Configuration.Attributes
  SharedLibraryCore.Configuration.Attributes.ConfigurationIgnore[[ConfigurationIgnore]]
  end
  subgraph System
System.Attribute[[Attribute]]
  end
System.Attribute --> SharedLibraryCore.Configuration.Attributes.ConfigurationIgnore
```

## Details
### Inheritance
 - `Attribute`

### Constructors
#### ConfigurationIgnore
```csharp
public ConfigurationIgnore()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
