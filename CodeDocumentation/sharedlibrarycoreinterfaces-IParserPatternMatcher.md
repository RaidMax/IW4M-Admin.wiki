# IParserPatternMatcher `Public interface`

## Description
defines the capabilities of a parser pattern

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IParserPatternMatcher[[IParserPatternMatcher]]
  class SharedLibraryCore.Interfaces.IParserPatternMatcher interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`Compile`](#compile)(`string` pattern)<br>compiles the pattern to be used for matching |
| [`IMatchResult`](./sharedlibrarycoreinterfaces-IMatchResult) | [`Match`](#match)(`string` input)<br>converts input string into pattern groups |

## Details
### Summary
defines the capabilities of a parser pattern

### Methods
#### Match
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/ListReportsCommand.cs#L36)
```csharp
public IMatchResult Match(string input)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | input | input string |

##### Summary
converts input string into pattern groups

##### Returns
group matches

#### Compile
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/MapAndGameTypeCommand.cs#L22)
```csharp
public void Compile(string pattern)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | pattern |  |

##### Summary
compiles the pattern to be used for matching

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
