# DynamicRConParserConfiguration `Public class`

## Description
generic implementation of the IRConParserConfiguration
            allows script plugins to generate dynamic RCon configurations

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.RConParsers
  IW4MAdmin.Application.RConParsers.DynamicRConParserConfiguration[[DynamicRConParserConfiguration]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IRConParserConfiguration[[IRConParserConfiguration]]
  class SharedLibraryCore.Interfaces.IRConParserConfiguration interfaceStyle;
  end
SharedLibraryCore.Interfaces.IRConParserConfiguration --> IW4MAdmin.Application.RConParsers.DynamicRConParserConfiguration
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`ColorCodeMapping`](../../../sharedlibrarycore/formatting/ColorCodeMapping.md) | [`ColorCodeMapping`](#colorcodemapping) | `get, set` |
| [`CommandPrefix`](../../../sharedlibrarycore/rcon/CommandPrefix.md) | [`CommandPrefixes`](#commandprefixes) | `get, set` |
| `IDictionary`&lt;`string`, `string`&gt; | [`DefaultDvarValues`](#defaultdvarvalues) | `get, set` |
| `string` | [`DefaultInstallationDirectoryHint`](#defaultinstallationdirectoryhint) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`DefaultRConPort`](#defaultrconport) | `get, set` |
| [`ParserRegex`](../../../sharedlibrarycore/interfaces/ParserRegex.md) | [`Dvar`](#dvar) | `get, set` |
| `short` | [`FloodProtectInterval`](#floodprotectinterval) | `get, set` |
| [`ParserRegex`](../../../sharedlibrarycore/interfaces/ParserRegex.md) | [`GametypeStatus`](#gametypestatus) | `get, set` |
| `NumberStyles` | [`GuidNumberStyle`](#guidnumberstyle) | `get, set` |
| [`ParserRegex`](../../../sharedlibrarycore/interfaces/ParserRegex.md) | [`HostnameStatus`](#hostnamestatus) | `get, set` |
| [`ParserRegex`](../../../sharedlibrarycore/interfaces/ParserRegex.md) | [`MapStatus`](#mapstatus) | `get, set` |
| [`ParserRegex`](../../../sharedlibrarycore/interfaces/ParserRegex.md) | [`MaxPlayersStatus`](#maxplayersstatus) | `get, set` |
| `string` | [`NoticeLineSeparator`](#noticelineseparator) | `get, set` |
| `int` | [`NoticeMaxCharactersPerLine`](#noticemaxcharactersperline) | `get, set` |
| `int` | [`NoticeMaximumLines`](#noticemaximumlines) | `get, set` |
| `IDictionary`&lt;`string`, `Nullable`&lt;`int`&gt;&gt; | [`OverrideCommandTimeouts`](#overridecommandtimeouts) | `get, set` |
| `IDictionary`&lt;`string`, `string`&gt; | [`OverrideDvarNameMapping`](#overridedvarnamemapping) | `get, set` |
| `string` | [`ServerNotRunningResponse`](#servernotrunningresponse) | `get, set` |
| `bool` | [`ShouldRemoveDiacritics`](#shouldremovediacritics) | `get, set` |
| [`ParserRegex`](../../../sharedlibrarycore/interfaces/ParserRegex.md) | [`Status`](#status) | `get, set` |
| [`ParserRegex`](../../../sharedlibrarycore/interfaces/ParserRegex.md) | [`StatusHeader`](#statusheader) | `get, set` |
| `bool` | [`WaitForResponse`](#waitforresponse) | `get, set` |

## Details
### Summary
generic implementation of the IRConParserConfiguration
            allows script plugins to generate dynamic RCon configurations

### Inheritance
 - [
`IRConParserConfiguration`
](../../../sharedlibrarycore/interfaces/IRConParserConfiguration.md)

### Constructors
#### DynamicRConParserConfiguration
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L25)
```csharp
public DynamicRConParserConfiguration(IParserRegexFactory parserRegexFactory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IParserRegexFactory`](../../../sharedlibrarycore/interfaces/IParserRegexFactory.md) | parserRegexFactory |   |

### Properties
#### CommandPrefixes
```csharp
public CommandPrefix CommandPrefixes { get; set; }
```

#### Status
```csharp
public ParserRegex Status { get; set; }
```

#### MapStatus
```csharp
public ParserRegex MapStatus { get; set; }
```

#### GametypeStatus
```csharp
public ParserRegex GametypeStatus { get; set; }
```

#### HostnameStatus
```csharp
public ParserRegex HostnameStatus { get; set; }
```

#### MaxPlayersStatus
```csharp
public ParserRegex MaxPlayersStatus { get; set; }
```

#### Dvar
```csharp
public ParserRegex Dvar { get; set; }
```

#### StatusHeader
```csharp
public ParserRegex StatusHeader { get; set; }
```

#### ServerNotRunningResponse
```csharp
public string ServerNotRunningResponse { get; set; }
```

#### WaitForResponse
```csharp
public bool WaitForResponse { get; set; }
```

#### GuidNumberStyle
```csharp
public NumberStyles GuidNumberStyle { get; set; }
```

#### OverrideDvarNameMapping
```csharp
public IDictionary<string, string> OverrideDvarNameMapping { get; set; }
```

#### DefaultDvarValues
```csharp
public IDictionary<string, string> DefaultDvarValues { get; set; }
```

#### OverrideCommandTimeouts
```csharp
public IDictionary<string, Nullable<int>> OverrideCommandTimeouts { get; set; }
```

#### NoticeMaximumLines
```csharp
public virtual int NoticeMaximumLines { get; set; }
```

#### NoticeMaxCharactersPerLine
```csharp
public int NoticeMaxCharactersPerLine { get; set; }
```

#### NoticeLineSeparator
```csharp
public string NoticeLineSeparator { get; set; }
```

#### DefaultRConPort
```csharp
public Nullable<int> DefaultRConPort { get; set; }
```

#### DefaultInstallationDirectoryHint
```csharp
public string DefaultInstallationDirectoryHint { get; set; }
```

#### FloodProtectInterval
```csharp
public short FloodProtectInterval { get; set; }
```

#### ShouldRemoveDiacritics
```csharp
public bool ShouldRemoveDiacritics { get; set; }
```

#### ColorCodeMapping
```csharp
public ColorCodeMapping ColorCodeMapping { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
