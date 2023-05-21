# DynamicEventParser `Internal class`

## Description
empty generic implementation of the IEventParserConfiguration
            allows script plugins to generate dynamic event parsers

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.EventParsers
  IW4MAdmin.Application.EventParsers.DynamicEventParser[[DynamicEventParser]]
  IW4MAdmin.Application.EventParsers.BaseEventParser[[BaseEventParser]]
  end
IW4MAdmin.Application.EventParsers.BaseEventParser --> IW4MAdmin.Application.EventParsers.DynamicEventParser
```

## Details
### Summary
empty generic implementation of the IEventParserConfiguration
            allows script plugins to generate dynamic event parsers

### Inheritance
 - [
`BaseEventParser`
](./iw4madminapplicationeventparsers-BaseEventParser)

### Constructors
#### DynamicEventParser
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParser.cs#L13)
```csharp
public DynamicEventParser(IParserRegexFactory parserRegexFactory, ILogger logger, ApplicationConfiguration appConfig)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IParserRegexFactory`](./sharedlibrarycoreinterfaces-IParserRegexFactory) | parserRegexFactory |   |
| `ILogger` | logger |   |
| [`ApplicationConfiguration`](./sharedlibrarycoreconfiguration-ApplicationConfiguration) | appConfig |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
