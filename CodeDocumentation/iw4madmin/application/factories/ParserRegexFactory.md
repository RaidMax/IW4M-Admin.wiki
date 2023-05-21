# ParserRegexFactory `Public class`

## Description
Implementation of the IParserRegexFactory

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Factories
  IW4MAdmin.Application.Factories.ParserRegexFactory[[ParserRegexFactory]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IParserRegexFactory[[IParserRegexFactory]]
  class SharedLibraryCore.Interfaces.IParserRegexFactory interfaceStyle;
  end
SharedLibraryCore.Interfaces.IParserRegexFactory --> IW4MAdmin.Application.Factories.ParserRegexFactory
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`ParserRegex`](../../../sharedlibrarycore/interfaces/ParserRegex.md) | [`CreateParserRegex`](#createparserregex)()<br>creates a new ParserRegex instance |

## Details
### Summary
Implementation of the IParserRegexFactory

### Inheritance
 - [
`IParserRegexFactory`
](../../../sharedlibrarycore/interfaces/IParserRegexFactory.md)

### Constructors
#### ParserRegexFactory
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Factories/ParserRegexFactory.cs#L15)
```csharp
public ParserRegexFactory(IServiceProvider serviceProvider)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IServiceProvider` | serviceProvider |   |

### Methods
#### CreateParserRegex
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Factories/ParserRegexFactory.cs#L22)
```csharp
public virtual ParserRegex CreateParserRegex()
```
##### Summary
creates a new ParserRegex instance

##### Returns
ParserRegex instance

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
