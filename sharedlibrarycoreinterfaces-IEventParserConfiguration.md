# IEventParserConfiguration `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IEventParserConfiguration[[IEventParserConfiguration]]
  class SharedLibraryCore.Interfaces.IEventParserConfiguration interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`ParserRegex`](./sharedlibrarycoreinterfaces-ParserRegex) | [`Action`](#action)<br>stores the regex information for an action event printed in the game log | `get, set` |
| [`ParserRegex`](./sharedlibrarycoreinterfaces-ParserRegex) | [`Damage`](#damage)<br>stores the regex information for a damage event printed in the game log | `get, set` |
| `string` | [`GameDirectory`](#gamedirectory)<br>stores the fs_game directory (this folder may vary between different clients) | `get, set` |
| `NumberStyles` | [`GuidNumberStyle`](#guidnumberstyle)<br>indicates the format expected for parsed guids | `get, set` |
| [`ParserRegex`](./sharedlibrarycoreinterfaces-ParserRegex) | [`Join`](#join)<br>stores the regex information for a join event printed in the game log | `get, set` |
| [`ParserRegex`](./sharedlibrarycoreinterfaces-ParserRegex) | [`JoinTeam`](#jointeam)<br>stores the regex information for a join team event printed in the game log | `get, set` |
| [`ParserRegex`](./sharedlibrarycoreinterfaces-ParserRegex) | [`Kill`](#kill)<br>stores the regex information for a kill event printed in the game log | `get, set` |
| `string` | [`LocalizeText`](#localizetext)<br>stores the special ASCII value used by CoD games that prevents the text in the chat from being localized | `get, set` |
| [`ParserRegex`](./sharedlibrarycoreinterfaces-ParserRegex) | [`MapChange`](#mapchange)<br>stores the regex information for the map change game log | `get` |
| [`ParserRegex`](./sharedlibrarycoreinterfaces-ParserRegex) | [`MapEnd`](#mapend)<br>stores the regex information for the map end game log | `get` |
| [`ParserRegex`](./sharedlibrarycoreinterfaces-ParserRegex) | [`Quit`](#quit)<br>stores the regex information for a quit event printed in the game log | `get, set` |
| [`ParserRegex`](./sharedlibrarycoreinterfaces-ParserRegex) | [`Say`](#say)<br>stores the regex information for a say event printed in the game log | `get, set` |
| `Dictionary`&lt;`string`, `TeamType`&gt; | [`TeamMapping`](#teammapping)<br>maps the team code name to a type type eg "CT" -&gt; Allies | `get` |
| [`ParserRegex`](./sharedlibrarycoreinterfaces-ParserRegex) | [`Time`](#time)<br>stores the regex information for the time prefix in game log | `get, set` |

## Details
### Properties
#### GameDirectory
```csharp
public string GameDirectory { get; set; }
```
##### Summary
stores the fs_game directory (this folder may vary between different clients)

#### Say
```csharp
public ParserRegex Say { get; set; }
```
##### Summary
stores the regex information for a say event printed in the game log

#### LocalizeText
```csharp
public string LocalizeText { get; set; }
```
##### Summary
stores the special ASCII value used by CoD games that prevents the text in the chat from being localized

#### Join
```csharp
public ParserRegex Join { get; set; }
```
##### Summary
stores the regex information for a join event printed in the game log

#### JoinTeam
```csharp
public ParserRegex JoinTeam { get; set; }
```
##### Summary
stores the regex information for a join team event printed in the game log

#### Quit
```csharp
public ParserRegex Quit { get; set; }
```
##### Summary
stores the regex information for a quit event printed in the game log

#### Kill
```csharp
public ParserRegex Kill { get; set; }
```
##### Summary
stores the regex information for a kill event printed in the game log

#### Damage
```csharp
public ParserRegex Damage { get; set; }
```
##### Summary
stores the regex information for a damage event printed in the game log

#### Action
```csharp
public ParserRegex Action { get; set; }
```
##### Summary
stores the regex information for an action event printed in the game log

#### Time
```csharp
public ParserRegex Time { get; set; }
```
##### Summary
stores the regex information for the time prefix in game log

#### MapChange
```csharp
public ParserRegex MapChange { get; }
```
##### Summary
stores the regex information for the map change game log

#### MapEnd
```csharp
public ParserRegex MapEnd { get; }
```
##### Summary
stores the regex information for the map end game log

#### GuidNumberStyle
```csharp
public NumberStyles GuidNumberStyle { get; set; }
```
##### Summary
indicates the format expected for parsed guids

#### TeamMapping
```csharp
public Dictionary<string, TeamType> TeamMapping { get; }
```
##### Summary
maps the team code name to a type type eg "CT" -&gt; Allies

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
