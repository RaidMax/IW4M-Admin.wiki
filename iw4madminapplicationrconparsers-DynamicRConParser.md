# DynamicRConParser `Internal class`

## Description
empty implementation of the IW4RConParser
            allows script plugins to generate dynamic RCon parsers

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.RConParsers
  IW4MAdmin.Application.RConParsers.DynamicRConParser[[DynamicRConParser]]
  IW4MAdmin.Application.RConParsers.BaseRConParser[[BaseRConParser]]
  end
IW4MAdmin.Application.RConParsers.BaseRConParser --> IW4MAdmin.Application.RConParsers.DynamicRConParser
```

## Details
### Summary
empty implementation of the IW4RConParser
            allows script plugins to generate dynamic RCon parsers

### Inheritance
 - [
`BaseRConParser`
](./iw4madminapplicationrconparsers-BaseRConParser)

### Constructors
#### DynamicRConParser
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParser.cs#L12)
```csharp
public DynamicRConParser(ILogger<BaseRConParser> logger, IParserRegexFactory parserRegexFactory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`BaseRConParser`](./iw4madminapplicationrconparsers-BaseRConParser)&gt; | logger |   |
| [`IParserRegexFactory`](./sharedlibrarycoreinterfaces-IParserRegexFactory) | parserRegexFactory |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
