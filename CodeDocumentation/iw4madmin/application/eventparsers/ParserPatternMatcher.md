# ParserPatternMatcher `Public class`

## Description
implementation of the IParserPatternMatcher for windows (really it's the only implementation)

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.EventParsers
  IW4MAdmin.Application.EventParsers.ParserPatternMatcher[[ParserPatternMatcher]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IParserPatternMatcher[[IParserPatternMatcher]]
  class SharedLibraryCore.Interfaces.IParserPatternMatcher interfaceStyle;
  end
SharedLibraryCore.Interfaces.IParserPatternMatcher --> IW4MAdmin.Application.EventParsers.ParserPatternMatcher
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`Compile`](#compile)(`string` pattern)<br>compiles the pattern to be used for matching |
| [`IMatchResult`](../../../sharedlibrarycore/interfaces/IMatchResult.md) | [`Match`](#match)(`string` input)<br>converts input string into pattern groups |

## Details
### Summary
implementation of the IParserPatternMatcher for windows (really it's the only implementation)

### Inheritance
 - [
`IParserPatternMatcher`
](../../../sharedlibrarycore/interfaces/IParserPatternMatcher.md)

### Constructors
#### ParserPatternMatcher
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Zombie/ZombieRoundClientStat.cs#L10)
```csharp
public ParserPatternMatcher()
```

### Methods
#### Compile
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/ParserPatternMatcher.cs#L18)
```csharp
public virtual void Compile(string pattern)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | pattern |  |

##### Summary
compiles the pattern to be used for matching

#### Match
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/ParserPatternMatcher.cs#L24)
```csharp
public virtual IMatchResult Match(string input)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | input | input string |

##### Summary
converts input string into pattern groups

##### Returns
group matches

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
