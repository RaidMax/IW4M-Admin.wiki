# IRConParserConfiguration `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IRConParserConfiguration[[IRConParserConfiguration]]
  class SharedLibraryCore.Interfaces.IRConParserConfiguration interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`ColorCodeMapping`](./sharedlibrarycoreformatting-ColorCodeMapping) | [`ColorCodeMapping`](#colorcodemapping) | `get` |
| [`CommandPrefix`](./sharedlibrarycorercon-CommandPrefix) | [`CommandPrefixes`](#commandprefixes)<br>stores the command format for console commands | `get` |
| `IDictionary`&lt;`string`, `string`&gt; | [`DefaultDvarValues`](#defaultdvarvalues)<br>specifies the default dvar values for games that don't support certain dvars | `get` |
| `string` | [`DefaultInstallationDirectoryHint`](#defaultinstallationdirectoryhint)<br>Default Indicator of where the game is installed (ex file path or registry entry) | `get` |
| `Nullable`&lt;`int`&gt; | [`DefaultRConPort`](#defaultrconport)<br>Default port the game listens to RCon requests on | `get` |
| [`ParserRegex`](./sharedlibrarycoreinterfaces-ParserRegex) | [`Dvar`](#dvar)<br>stores the regex info for parsing get DVAR responses | `get` |
| `short` | [`FloodProtectInterval`](#floodprotectinterval) | `get` |
| [`ParserRegex`](./sharedlibrarycoreinterfaces-ParserRegex) | [`GametypeStatus`](#gametypestatus)<br>stores regex info for parsing the gametype line from rcon status response | `get` |
| `NumberStyles` | [`GuidNumberStyle`](#guidnumberstyle)<br>indicates the format expected for parsed guids | `get` |
| [`ParserRegex`](./sharedlibrarycoreinterfaces-ParserRegex) | [`HostnameStatus`](#hostnamestatus)<br>stores regex info for parsing hostname line from rcon status response | `get` |
| [`ParserRegex`](./sharedlibrarycoreinterfaces-ParserRegex) | [`MapStatus`](#mapstatus)<br>stores regex info for parsing the map line from rcon status response | `get` |
| [`ParserRegex`](./sharedlibrarycoreinterfaces-ParserRegex) | [`MaxPlayersStatus`](#maxplayersstatus)<br>stores regex info for parsing max players line from rcon status response | `get` |
| `string` | [`NoticeLineSeparator`](#noticelineseparator)<br>specifies the characters used to split a line | `get` |
| `int` | [`NoticeMaxCharactersPerLine`](#noticemaxcharactersperline)<br>specifies how many characters can be displayed per notice line | `get` |
| `int` | [`NoticeMaximumLines`](#noticemaximumlines)<br>specifies how many lines can be used for ingame notice | `get, set` |
| `IDictionary`&lt;`string`, `Nullable`&lt;`int`&gt;&gt; | [`OverrideCommandTimeouts`](#overridecommandtimeouts)<br>contains a setup of commands that have override timeouts | `get` |
| `IDictionary`&lt;`string`, `string`&gt; | [`OverrideDvarNameMapping`](#overridedvarnamemapping)<br>specifies simple mappings for dvar names in scenarios where the needed<br>                information is not stored in a traditional dvar name | `get` |
| `string` | [`ServerNotRunningResponse`](#servernotrunningresponse)<br>Specifies the expected response message from rcon when the server is not running | `get` |
| `bool` | [`ShouldRemoveDiacritics`](#shouldremovediacritics)<br>indicates if diacritics (accented characters) should be normalized | `get` |
| [`ParserRegex`](./sharedlibrarycoreinterfaces-ParserRegex) | [`Status`](#status)<br>stores the regex info for parsing get status response | `get` |
| [`ParserRegex`](./sharedlibrarycoreinterfaces-ParserRegex) | [`StatusHeader`](#statusheader)<br>stores the regex info for parsing the header of a status response | `get` |
| `bool` | [`WaitForResponse`](#waitforresponse)<br>indicates if the application should wait for response from server<br>                when executing a command | `get` |

## Details
### Properties
#### CommandPrefixes
```csharp
public CommandPrefix CommandPrefixes { get; }
```
##### Summary
stores the command format for console commands

#### Status
```csharp
public ParserRegex Status { get; }
```
##### Summary
stores the regex info for parsing get status response

#### MapStatus
```csharp
public ParserRegex MapStatus { get; }
```
##### Summary
stores regex info for parsing the map line from rcon status response

#### GametypeStatus
```csharp
public ParserRegex GametypeStatus { get; }
```
##### Summary
stores regex info for parsing the gametype line from rcon status response

#### HostnameStatus
```csharp
public ParserRegex HostnameStatus { get; }
```
##### Summary
stores regex info for parsing hostname line from rcon status response

#### MaxPlayersStatus
```csharp
public ParserRegex MaxPlayersStatus { get; }
```
##### Summary
stores regex info for parsing max players line from rcon status response

#### Dvar
```csharp
public ParserRegex Dvar { get; }
```
##### Summary
stores the regex info for parsing get DVAR responses

#### StatusHeader
```csharp
public ParserRegex StatusHeader { get; }
```
##### Summary
stores the regex info for parsing the header of a status response

#### ServerNotRunningResponse
```csharp
public string ServerNotRunningResponse { get; }
```
##### Summary
Specifies the expected response message from rcon when the server is not running

#### WaitForResponse
```csharp
public bool WaitForResponse { get; }
```
##### Summary
indicates if the application should wait for response from server
                when executing a command

#### GuidNumberStyle
```csharp
public NumberStyles GuidNumberStyle { get; }
```
##### Summary
indicates the format expected for parsed guids

#### OverrideDvarNameMapping
```csharp
public IDictionary<string, string> OverrideDvarNameMapping { get; }
```
##### Summary
specifies simple mappings for dvar names in scenarios where the needed
                information is not stored in a traditional dvar name

#### DefaultDvarValues
```csharp
public IDictionary<string, string> DefaultDvarValues { get; }
```
##### Summary
specifies the default dvar values for games that don't support certain dvars

#### OverrideCommandTimeouts
```csharp
public IDictionary<string, Nullable<int>> OverrideCommandTimeouts { get; }
```
##### Summary
contains a setup of commands that have override timeouts

#### NoticeMaximumLines
```csharp
public int NoticeMaximumLines { get; set; }
```
##### Summary
specifies how many lines can be used for ingame notice

#### NoticeMaxCharactersPerLine
```csharp
public int NoticeMaxCharactersPerLine { get; }
```
##### Summary
specifies how many characters can be displayed per notice line

#### NoticeLineSeparator
```csharp
public string NoticeLineSeparator { get; }
```
##### Summary
specifies the characters used to split a line

#### DefaultRConPort
```csharp
public Nullable<int> DefaultRConPort { get; }
```
##### Summary
Default port the game listens to RCon requests on

#### DefaultInstallationDirectoryHint
```csharp
public string DefaultInstallationDirectoryHint { get; }
```
##### Summary
Default Indicator of where the game is installed (ex file path or registry entry)

#### ColorCodeMapping
```csharp
public ColorCodeMapping ColorCodeMapping { get; }
```

#### FloodProtectInterval
```csharp
public short FloodProtectInterval { get; }
```

#### ShouldRemoveDiacritics
```csharp
public bool ShouldRemoveDiacritics { get; }
```
##### Summary
indicates if diacritics (accented characters) should be normalized

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
