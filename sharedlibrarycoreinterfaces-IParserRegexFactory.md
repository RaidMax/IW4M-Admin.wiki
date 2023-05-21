# IParserRegexFactory `Public interface`

## Description
defines the capabilities of the parser regex factory

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IParserRegexFactory[[IParserRegexFactory]]
  class SharedLibraryCore.Interfaces.IParserRegexFactory interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`ParserRegex`](./sharedlibrarycoreinterfaces-ParserRegex) | [`CreateParserRegex`](#createparserregex)()<br>creates a new ParserRegex instance |

## Details
### Summary
defines the capabilities of the parser regex factory

### Methods
#### CreateParserRegex
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Server/EFServer.cs#L20)
```csharp
public ParserRegex CreateParserRegex()
```
##### Summary
creates a new ParserRegex instance

##### Returns
ParserRegex instance

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
