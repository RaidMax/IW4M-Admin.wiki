# IBasePathProvider `Public interface`

## Description
defines the capabilities for providing a base path
                unused as of now, will be used later during refactorying

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IBasePathProvider[[IBasePathProvider]]
  class SharedLibraryCore.Interfaces.IBasePathProvider interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`BasePath`](#basepath)<br>working directory of IW4MAdmin | `get` |

## Details
### Summary
defines the capabilities for providing a base path
                unused as of now, will be used later during refactorying

### Properties
#### BasePath
```csharp
public string BasePath { get; }
```
##### Summary
working directory of IW4MAdmin

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
