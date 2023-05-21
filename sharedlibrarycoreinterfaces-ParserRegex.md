# ParserRegex `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.ParserRegex[[ParserRegex]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Dictionary`&lt;`GroupType`, `int`&gt; | [`GroupMapping`](#groupmapping)<br>stores the mapping from group type to group index in the regular expression | `get` |
| `string` | [`Pattern`](#pattern)<br>stores the regular expression groups that will be mapped to group types | `get, set` |
| [`IParserPatternMatcher`](./sharedlibrarycoreinterfaces-IParserPatternMatcher) | [`PatternMatcher`](#patternmatcher) | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`AddMapping`](#addmapping)(`object` mapKey, `object` mapValue)<br>helper method to enable script parsers to app regex mapping<br>                the first parameter specifies the group type contained in the regex pattern<br>                the second parameter specifies the group index to retrieve in the matched regex pattern |

## Details
### Nested types
#### Enums
 - `GroupType`

### Constructors
#### ParserRegex
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/ParserRegex.cs#L48)
```csharp
public ParserRegex(IParserPatternMatcher pattern)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IParserPatternMatcher`](./sharedlibrarycoreinterfaces-IParserPatternMatcher) | pattern |   |

### Methods
#### AddMapping
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/ParserRegex.cs#L82)
```csharp
public void AddMapping(object mapKey, object mapValue)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | mapKey | group type |
| `object` | mapValue | group index |

##### Summary
helper method to enable script parsers to app regex mapping
                the first parameter specifies the group type contained in the regex pattern
                the second parameter specifies the group index to retrieve in the matched regex pattern

### Properties
#### PatternMatcher
```csharp
public IParserPatternMatcher PatternMatcher { get; }
```

#### Pattern
```csharp
public string Pattern { get; set; }
```
##### Summary
stores the regular expression groups that will be mapped to group types

#### GroupMapping
```csharp
public Dictionary<GroupType, int> GroupMapping { get; }
```
##### Summary
stores the mapping from group type to group index in the regular expression

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
