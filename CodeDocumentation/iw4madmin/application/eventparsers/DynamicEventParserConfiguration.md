# DynamicEventParserConfiguration `Internal class`

## Description
generic implementation of the IEventParserConfiguration
            allows script plugins to generate dynamic configurations

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.EventParsers
  IW4MAdmin.Application.EventParsers.DynamicEventParserConfiguration[[DynamicEventParserConfiguration]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IEventParserConfiguration[[IEventParserConfiguration]]
  class SharedLibraryCore.Interfaces.IEventParserConfiguration interfaceStyle;
  end
SharedLibraryCore.Interfaces.IEventParserConfiguration --> IW4MAdmin.Application.EventParsers.DynamicEventParserConfiguration
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`ParserRegex`](../../../sharedlibrarycore/interfaces/ParserRegex.md) | [`Action`](#action) | `get, set` |
| [`ParserRegex`](../../../sharedlibrarycore/interfaces/ParserRegex.md) | [`Damage`](#damage) | `get, set` |
| `string` | [`GameDirectory`](#gamedirectory) | `get, set` |
| `NumberStyles` | [`GuidNumberStyle`](#guidnumberstyle) | `get, set` |
| [`ParserRegex`](../../../sharedlibrarycore/interfaces/ParserRegex.md) | [`Join`](#join) | `get, set` |
| [`ParserRegex`](../../../sharedlibrarycore/interfaces/ParserRegex.md) | [`JoinTeam`](#jointeam) | `get, set` |
| [`ParserRegex`](../../../sharedlibrarycore/interfaces/ParserRegex.md) | [`Kill`](#kill) | `get, set` |
| `string` | [`LocalizeText`](#localizetext) | `get, set` |
| [`ParserRegex`](../../../sharedlibrarycore/interfaces/ParserRegex.md) | [`MapChange`](#mapchange) | `get, set` |
| [`ParserRegex`](../../../sharedlibrarycore/interfaces/ParserRegex.md) | [`MapEnd`](#mapend) | `get, set` |
| [`ParserRegex`](../../../sharedlibrarycore/interfaces/ParserRegex.md) | [`Quit`](#quit) | `get, set` |
| [`ParserRegex`](../../../sharedlibrarycore/interfaces/ParserRegex.md) | [`Say`](#say) | `get, set` |
| `Dictionary`&lt;`string`, `TeamType`&gt; | [`TeamMapping`](#teammapping) | `get, set` |
| [`ParserRegex`](../../../sharedlibrarycore/interfaces/ParserRegex.md) | [`Time`](#time) | `get, set` |

## Details
### Summary
generic implementation of the IEventParserConfiguration
            allows script plugins to generate dynamic configurations

### Inheritance
 - [
`IEventParserConfiguration`
](../../../sharedlibrarycore/interfaces/IEventParserConfiguration.md)

### Constructors
#### DynamicEventParserConfiguration
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L27)
```csharp
public DynamicEventParserConfiguration(IParserRegexFactory parserRegexFactory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IParserRegexFactory`](../../../sharedlibrarycore/interfaces/IParserRegexFactory.md) | parserRegexFactory |   |

### Properties
#### GameDirectory
```csharp
public virtual string GameDirectory { get; set; }
```

#### Say
```csharp
public virtual ParserRegex Say { get; set; }
```

#### LocalizeText
```csharp
public virtual string LocalizeText { get; set; }
```

#### Join
```csharp
public virtual ParserRegex Join { get; set; }
```

#### JoinTeam
```csharp
public virtual ParserRegex JoinTeam { get; set; }
```

#### Quit
```csharp
public virtual ParserRegex Quit { get; set; }
```

#### Kill
```csharp
public virtual ParserRegex Kill { get; set; }
```

#### Damage
```csharp
public virtual ParserRegex Damage { get; set; }
```

#### Action
```csharp
public virtual ParserRegex Action { get; set; }
```

#### Time
```csharp
public virtual ParserRegex Time { get; set; }
```

#### MapChange
```csharp
public ParserRegex MapChange { get; set; }
```

#### MapEnd
```csharp
public ParserRegex MapEnd { get; set; }
```

#### GuidNumberStyle
```csharp
public virtual NumberStyles GuidNumberStyle { get; set; }
```

#### TeamMapping
```csharp
public Dictionary<string, TeamType> TeamMapping { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
