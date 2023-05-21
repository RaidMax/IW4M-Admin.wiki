# Utilities `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore
  SharedLibraryCore.Utilities[[Utilities]]
  end
```

## Members
### Properties
#### Public Static properties
| Type | Name | Methods |
| --- | --- | --- |
| `char` | [`CommandPrefix`](#commandprefix) | `get, set` |
| `TimeSpan` | [`DefaultCommandTimeout`](#defaultcommandtimeout) | `get, set` |
| `ILogger` | [`DefaultLogger`](#defaultlogger) | `get, set` |
| `bool` | [`IsDevelopment`](#isdevelopment)<br>indicates if running in development mode | `get` |
| `string` | [`OperatingDirectory`](#operatingdirectory) | `get` |
| `Dictionary`&lt;`Permission`, `string`&gt; | [`PermissionLevelOverrides`](#permissionleveloverrides) | `get` |

### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `IServiceCollection` | [`AddConfiguration`](#addconfiguration)(`IServiceCollection` serviceCollection, `string` fileName, `TConfigurationType` defaultConfig) |
| `double``[]` | [`AngleStuff`](#anglestuff)([`Vector3`](./datamodels-Vector3) a, [`Vector3`](./datamodels-Vector3) b) |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | [`AsConsoleClient`](#asconsoleclient)([`IGameServer`](./sharedlibrarycoreinterfaces-IGameServer) server) |
| `string` | [`CapClientName`](#capclientname)(`string` name, `int` maxLength)<br>caps client name to the specified character length - 3<br>                and adds ellipses to the end of the remaining client name |
| `long` | [`ConvertGuidToLong`](#convertguidtolong-12)(`...`) |
| `string` | [`ConvertIPtoString`](#convertiptostring)(`Nullable`&lt;`int`&gt; ip) |
| `string` | [`ConvertLevelToColor`](#convertleveltocolor)(`Permission` level, `string` localizedLevel) |
| `Nullable`&lt;`int`&gt; | [`ConvertToIP`](#converttoip)(`string` str) |
| `Dictionary`&lt;`string`, `string`&gt; | [`DictionaryFromKeyValue`](#dictionaryfromkeyvalue)(`string` eventLine) |
| `void` | [`ExecuteAfterDelay`](#executeafterdelay-13)(`...`) |
| `Task`&lt;`string``[]`&gt; | [`ExecuteCommandAsync`](#executecommandasync-12)(`...`) |
| `string` | [`FindRuleForReason`](#findruleforreason)(`string` reason, [`ApplicationConfiguration`](./sharedlibrarycoreconfiguration-ApplicationConfiguration) appConfig, [`Server`](./sharedlibrarycore-Server) server) |
| `string` | [`FixDirectoryCharacters`](#fixdirectorycharacters)(`string` path)<br>replaces any directory separator chars with the platform specific character |
| [`Vector3`](./datamodels-Vector3) | [`FixIW4Angles`](#fixiw4angles)([`Vector3`](./datamodels-Vector3) vector) |
| `string` | [`FixIW4ForwardSlash`](#fixiw4forwardslash)(`string` str)<br>returns a "fixed" string that prevents message truncation in IW4 (and probably other Q3 clients) |
| `string` | [`FormatExt`](#formatext)(`string` input, `object``[]` values) |
| `string` | [`FormatMessageForEngine`](#formatmessageforengine)(`string` str, [`IRConParserConfiguration`](./sharedlibrarycoreinterfaces-IRConParserConfiguration) config) |
| `string``[]` | [`FragmentMessageForDisplay`](#fragmentmessagefordisplay)(`string` message) |
| `long` | [`GenerateGuidFromString`](#generateguidfromstring)(`string` value)<br>generates a numerical hashcode from a string value |
| `string` | [`GetCommandLine`](#getcommandline)(`int` pId) |
| `Task`&lt;[`Dvar`](./sharedlibrarycore-DvarT)&lt;`T`&gt;&gt; | [`GetDvarAsync`](#getdvarasync-12)(`...`) |
| `Task`&lt;`string`&gt; | [`GetExternalIP`](#getexternalip)()<br>retrieves the external IP address of the current running machine |
| `Game` | [`GetGame`](#getgame)(`string` gameName) |
| `Task`&lt;`IDictionary`&lt;`string`, `string`&gt;&gt; | [`GetInfoAsync`](#getinfoasync)([`Server`](./sharedlibrarycore-Server) server, `Nullable`&lt;`TimeSpan`&gt; delay) |
| `string` | [`GetLocalizedGametype`](#getlocalizedgametype)(`string` input)<br>Get the full gametype name |
| `Task`&lt;[`Dvar`](./sharedlibrarycore-DvarT)&lt;`T`&gt;&gt; | [`GetMappedDvarValueOrDefaultAsync`](#getmappeddvarvalueordefaultasync)([`Server`](./sharedlibrarycore-Server) server, `string` dvarName, `string` infoResponseName, `IDictionary`&lt;`string`, `string`&gt; infoResponse, `T` overrideDefault, `CancellationToken` token) |
| `int` | [`GetStableHashCode`](#getstablehashcode)(`string` str) |
| `Task`&lt;[`IStatusResponse`](./sharedlibrarycoreinterfaces-IStatusResponse)&gt; | [`GetStatusAsync`](#getstatusasync)([`Server`](./sharedlibrarycore-Server) server, `CancellationToken` token) |
| `double` | [`GetVersionAsDouble`](#getversionasdouble)() |
| `string` | [`GetVersionAsString`](#getversionasstring)() |
| `bool` | [`HasPermission`](#haspermission-12)(`...`) |
| `string` | [`HumanizeForCurrentCulture`](#humanizeforcurrentculture-12)(`...`)<br>wrapper method for humanizee that uses current current culture |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | [`IW4MAdminClient`](#iw4madminclient)([`Server`](./sharedlibrarycore-Server) server) |
| `bool` | [`IsBotGuid`](#isbotguid)(`string` guid)<br>determines if the guid provided appears to be a bot guid<br>                "1277538174" - (Pluto?)WaW (T4) |
| `bool` | [`IsBroadcastCommand`](#isbroadcastcommand)(`string` str, `string` broadcastCommandPrefix) |
| `bool` | [`IsCodGame`](#iscodgame)([`Server`](./sharedlibrarycore-Server) server) |
| `bool` | [`IsInternal`](#isinternal)(`IPAddress` toTest)<br>https://stackoverflow.com/questions/8113546/how-to-determine-whether-an-ip-address-in-private/39120248<br>                An extension method to determine if an IP address is internal, as specified in RFC1918 |
| `bool` | [`IsPrivileged`](#isprivileged)([`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) p)<br>Helper extension that determines if a user is a privileged client |
| `bool` | [`IsQuickMessage`](#isquickmessage)(`string` message)<br>Determines if the given message is a quick message |
| `bool` | [`IsRemoteLog`](#isremotelog)(`string` log)<br>indicates if the given log path is a remote (http) uri |
| `bool` | [`IsZombieServer`](#iszombieserver)([`Server`](./sharedlibrarycore-Server) server)<br>indicates if the given server is running a zombie game mode |
| `PenaltyType``[]` | [`LinkedPenaltyTypes`](#linkedpenaltytypes)()<br>returns a list of penalty types that should be shown across all profiles |
| `string` | [`MakeAbbreviation`](#makeabbreviation)(`string` gameName) |
| `Permission` | [`MatchPermission`](#matchpermission)(`string` str) |
| `TimeSpan` | [`ParseTimespan`](#parsetimespan)(`string` input) |
| `Task`&lt;`string`&gt; | [`ProcessMessageToken`](#processmessagetoken)([`Server`](./sharedlibrarycore-Server) server, `IList`&lt;[`MessageToken`](./sharedlibrarycorehelpers-MessageToken)&gt; tokens, `string` str) |
| `bool` | [`PromptBool`](#promptbool)(`string` question, `string` description, `bool` defaultValue)<br>prompt user to answer a yes/no question |
| `int` | [`PromptInt`](#promptint)(`string` question, `string` description, `int` minValue, `int` maxValue, `Nullable`&lt;`int`&gt; defaultValue) |
| (`int` Item1, `T` Item2) | [`PromptSelection`](#promptselection)(`string` question, `T` defaultValue, `string` description, `T``[]` selections) |
| `string` | [`PromptString`](#promptstring)(`string` question, `string` description, `string` defaultValue)<br>prompt use to enter a string response |
| `string` | [`RemoveDiacritics`](#removediacritics)(`string` text) |
| `string` | [`RemoveWords`](#removewords)(`string` str, `int` num) |
| `Task` | [`SetDvarAsync`](#setdvarasync-12)(`...`) |
| `bool` | [`ShouldHideLevel`](#shouldhidelevel)(`Permission` perm) |
| [`WebfrontTranslationHelper`](./sharedlibrarycoredtosmeta-WebfrontTranslationHelper)`[]` | [`SplitTranslationTokens`](#splittranslationtokens)(`string` translationKey)<br>parses translation string into tokens that are able to be formatted by the webfront |
| `string` | [`StripColors`](#stripcolors)(`string` str)<br>Remove all IW Engine color codes |
| `string` | [`ToBase64UrlSafeString`](#tobase64urlsafestring)(`string` src) |
| `float` | [`ToDegrees`](#todegrees)(`float` value) |
| `string` | [`ToLocalizedLevelName`](#tolocalizedlevelname)(`Permission` permission) |
| `string` | [`ToNumericalString`](#tonumericalstring-14)(`...`) |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | [`ToPartialClient`](#topartialclient)([`EFClient`](./datamodelsclient-EFClient) client) |
| `float` | [`ToRadians`](#toradians)(`float` value) |
| `string` | [`ToStandardFormat`](#tostandardformat-12)(`...`) |
| `string` | [`ToTranslatedName`](#totranslatedname)([`MetaType`](./sharedlibrarycoreinterfaces-MetaType) metaType) |
| `string` | [`TrimNewLine`](#trimnewline)(`string` str)<br>trims new line and whitespace from string |
| `Task`&lt;`bool`&gt; | [`TryCreatePenalty`](#trycreatepenalty)([`EFPenalty`](./datamodels-EFPenalty) penalty, [`IEntityService`](./sharedlibrarycoreinterfaces-IEntityServiceT)&lt;[`EFPenalty`](./datamodels-EFPenalty)&gt; penaltyService, `ILogger` logger) |
| `Task`&lt;`T`&gt; | [`WithTimeout`](#withtimeout-12)(`...`) |
| `Task` | [`WithWaitCancellation`](#withwaitcancellation-12)(`...`)<br>https://www.planetgeek.ch/2016/12/08/async-method-without-cancellation-support-do-it-my-way/ |

#### Internal Static methods
| Returns | Name |
| --- | --- |
| `string` | [`<PromptInt>g__InputOrDefault|55_0`](#promptintginputordefault550)() |
| `string` | [`<PromptString>g__InputOrDefault|56_0`](#promptstringginputordefault560)() |

## Details
### Methods
#### ToStandardFormat [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L20)
```csharp
public static string ToStandardFormat(Nullable<DateTime> time)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Nullable`&lt;`DateTime`&gt; | time |   |

#### ToStandardFormat [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L21)
```csharp
public static string ToStandardFormat(DateTime time)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DateTime` | time |   |

#### IW4MAdminClient
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L21)
```csharp
public static EFClient IW4MAdminClient(Server server)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](./sharedlibrarycore-Server) | server |   |

#### AsConsoleClient
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L22)
```csharp
public static EFClient AsConsoleClient(IGameServer server)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IGameServer`](./sharedlibrarycoreinterfaces-IGameServer) | server |   |

#### RemoveWords
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L23)
```csharp
public static string RemoveWords(string str, int num)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | str |   |
| `int` | num |   |

#### CapClientName
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L23)
```csharp
public static string CapClientName(string name, int maxLength)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name | client name |
| `int` | maxLength | max number of characters for the name |

##### Summary
caps client name to the specified character length - 3
                and adds ellipses to the end of the remaining client name

##### Returns


#### MatchPermission
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L24)
```csharp
public static Permission MatchPermission(string str)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | str |   |

#### StripColors
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L24)
```csharp
public static string StripColors(string str)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | str | String containing color codes |

##### Summary
Remove all IW Engine color codes

##### Returns


#### FixIW4ForwardSlash
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L25)
```csharp
public static string FixIW4ForwardSlash(string str)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | str |  |

##### Summary
returns a "fixed" string that prevents message truncation in IW4 (and probably other Q3 clients)

##### Returns


#### RemoveDiacritics
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L25)
```csharp
public static string RemoveDiacritics(string text)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | text |   |

#### FormatMessageForEngine
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L26)
```csharp
public static string FormatMessageForEngine(string str, IRConParserConfiguration config)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | str |   |
| [`IRConParserConfiguration`](./sharedlibrarycoreinterfaces-IRConParserConfiguration) | config |   |

#### IsZombieServer
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L26)
```csharp
public static bool IsZombieServer(Server server)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](./sharedlibrarycore-Server) | server |  |

##### Summary
indicates if the given server is running a zombie game mode

##### Returns


#### IsCodGame
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L27)
```csharp
public static bool IsCodGame(Server server)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](./sharedlibrarycore-Server) | server |   |

#### ConvertLevelToColor
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L27)
```csharp
public static string ConvertLevelToColor(Permission level, string localizedLevel)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Permission` | level |   |
| `string` | localizedLevel |   |

#### ToLocalizedLevelName
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L28)
```csharp
public static string ToLocalizedLevelName(Permission permission)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Permission` | permission |   |

#### ProcessMessageToken
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L28)
```csharp
public static async Task<string> ProcessMessageToken(Server server, IList<MessageToken> tokens, string str)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](./sharedlibrarycore-Server) | server |   |
| `IList`&lt;[`MessageToken`](./sharedlibrarycorehelpers-MessageToken)&gt; | tokens |   |
| `string` | str |   |

#### IsBroadcastCommand
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L29)
```csharp
public static bool IsBroadcastCommand(string str, string broadcastCommandPrefix)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | str |   |
| `string` | broadcastCommandPrefix |   |

#### GetLocalizedGametype
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L29)
```csharp
public static string GetLocalizedGametype(string input)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | input | Shorthand gametype reported from server |

##### Summary
Get the full gametype name

##### Returns


#### ConvertGuidToLong [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L30)
```csharp
public static long ConvertGuidToLong(string str, NumberStyles numberStyle, Nullable<long> fallback)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | str |   |
| `NumberStyles` | numberStyle |   |
| `Nullable`&lt;`long`&gt; | fallback |   |

#### ConvertGuidToLong [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L30)
```csharp
public static long ConvertGuidToLong(string str, NumberStyles numberStyle, bool convertSigned, Nullable<long> fallback)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | str |   |
| `NumberStyles` | numberStyle |   |
| `bool` | convertSigned |   |
| `Nullable`&lt;`long`&gt; | fallback |   |

#### IsBotGuid
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L31)
```csharp
public static bool IsBotGuid(string guid)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | guid | value of the guid |

##### Summary
determines if the guid provided appears to be a bot guid
                "1277538174" - (Pluto?)WaW (T4)

##### Returns
true if is bot guid, otherwise false

#### GenerateGuidFromString
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L31)
```csharp
public static long GenerateGuidFromString(string value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | value | value string |

##### Summary
generates a numerical hashcode from a string value

##### Returns


#### GetStableHashCode
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L32)
```csharp
public static int GetStableHashCode(string str)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | str |   |

#### ConvertToIP
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L32)
```csharp
public static Nullable<int> ConvertToIP(string str)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | str |   |

#### ConvertIPtoString
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L33)
```csharp
public static string ConvertIPtoString(Nullable<int> ip)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Nullable`&lt;`int`&gt; | ip |   |

#### GetGame
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L33)
```csharp
public static Game GetGame(string gameName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | gameName |   |

#### ParseTimespan
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L34)
```csharp
public static TimeSpan ParseTimespan(string input)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | input |   |

#### HasPermission [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L34)
```csharp
public static bool HasPermission<TEntity, TPermission>(IEnumerable<string> permissionsSet, TEntity entity, TPermission permission)
where TEntity : Enum
where TPermission : Enum
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IEnumerable`&lt;`string`&gt; | permissionsSet |   |
| `TEntity` | entity |   |
| `TPermission` | permission |   |

#### HasPermission [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L35)
```csharp
public static bool HasPermission<TEntity, TPermission>(ApplicationConfiguration appConfig, Permission permissionLevel, TEntity entity, TPermission permission)
where TEntity : Enum
where TPermission : Enum
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ApplicationConfiguration`](./sharedlibrarycoreconfiguration-ApplicationConfiguration) | appConfig |   |
| `Permission` | permissionLevel |   |
| `TEntity` | entity |   |
| `TPermission` | permission |   |

#### LinkedPenaltyTypes
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L35)
```csharp
public static PenaltyType LinkedPenaltyTypes()
```
##### Summary
returns a list of penalty types that should be shown across all profiles

##### Returns


#### IsPrivileged
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L36)
```csharp
public static bool IsPrivileged(EFClient p)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | p |  |

##### Summary
Helper extension that determines if a user is a privileged client

##### Returns


#### PromptBool
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L36)
```csharp
public static bool PromptBool(string question, string description, bool defaultValue)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | question | question to prompt the user with |
| `string` | description | description of the question's value |
| `bool` | defaultValue | default value to set if no input is entered |

##### Summary
prompt user to answer a yes/no question

##### Returns


#### PromptSelection
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L38)
```csharp
public static Tuple<int,T> PromptSelection<T>(string question, T defaultValue, string description, T[] selections)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | question |   |
| `T` | defaultValue |   |
| `string` | description |   |
| `T``[]` | selections |   |

#### PromptInt
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L38)
```csharp
public static int PromptInt(string question, string description, int minValue, int maxValue, Nullable<int> defaultValue)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | question |   |
| `string` | description |   |
| `int` | minValue |   |
| `int` | maxValue |   |
| `Nullable`&lt;`int`&gt; | defaultValue |   |

#### PromptString
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/DynamicRConParserConfiguration.cs#L25)
```csharp
public static string PromptString(string question, string description, string defaultValue)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | question | question to prompt with |
| `string` | description | description of the question's value |
| `string` | defaultValue | default value to set the return value to |

##### Summary
prompt use to enter a string response

##### Returns


#### DictionaryFromKeyValue
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/StatusResponse.cs#L9)
```csharp
public static Dictionary<string, string> DictionaryFromKeyValue(string eventLine)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | eventLine |   |

#### GetCommandLine
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/StatusResponse.cs#L9)
```csharp
public static string GetCommandLine(int pId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | pId |   |

#### IsRemoteLog
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/StatusResponse.cs#L10)
```csharp
public static bool IsRemoteLog(string log)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | log |  |

##### Summary
indicates if the given log path is a remote (http) uri

##### Returns


#### ToBase64UrlSafeString
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/StatusResponse.cs#L10)
```csharp
public static string ToBase64UrlSafeString(string src)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | src |   |

#### GetDvarAsync [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/StatusResponse.cs#L11)
```csharp
public static async Task<Dvar<T>> GetDvarAsync<T>(Server server, string dvarName, T fallbackValue, CancellationToken token)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](./sharedlibrarycore-Server) | server |   |
| `string` | dvarName |   |
| `T` | fallbackValue |   |
| `CancellationToken` | token |   |

#### GetDvarAsync [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/StatusResponse.cs#L11)
```csharp
public static async Task<Dvar<T>> GetDvarAsync<T>(Server server, string dvarName, T fallbackValue)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](./sharedlibrarycore-Server) | server |   |
| `string` | dvarName |   |
| `T` | fallbackValue |   |

#### GetMappedDvarValueOrDefaultAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/StatusResponse.cs#L12)
```csharp
public static async Task<Dvar<T>> GetMappedDvarValueOrDefaultAsync<T>(Server server, string dvarName, string infoResponseName, IDictionary<string, string> infoResponse, T overrideDefault, CancellationToken token)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](./sharedlibrarycore-Server) | server |   |
| `string` | dvarName |   |
| `string` | infoResponseName |   |
| `IDictionary`&lt;`string`, `string`&gt; | infoResponse |   |
| `T` | overrideDefault |   |
| `CancellationToken` | token |   |

#### SetDvarAsync [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/StatusResponse.cs#L12)
```csharp
public static async Task SetDvarAsync(Server server, string dvarName, object dvarValue, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](./sharedlibrarycore-Server) | server |   |
| `string` | dvarName |   |
| `object` | dvarValue |   |
| `CancellationToken` | token |   |

#### SetDvarAsync [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/StatusResponse.cs#L13)
```csharp
public static async Task SetDvarAsync(Server server, string dvarName, object dvarValue)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](./sharedlibrarycore-Server) | server |   |
| `string` | dvarName |   |
| `object` | dvarValue |   |

#### ExecuteCommandAsync [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/StatusResponse.cs#L13)
```csharp
public static async Task<string> ExecuteCommandAsync(Server server, string commandName, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](./sharedlibrarycore-Server) | server |   |
| `string` | commandName |   |
| `CancellationToken` | token |   |

#### ExecuteCommandAsync [2/2]
```csharp
public static async Task<string> ExecuteCommandAsync(Server server, string commandName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](./sharedlibrarycore-Server) | server |   |
| `string` | commandName |   |

#### GetStatusAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/QueryHelpers/ClientResourceQueryHelper.cs#L30)
```csharp
public static async Task<IStatusResponse> GetStatusAsync(Server server, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](./sharedlibrarycore-Server) | server |   |
| `CancellationToken` | token |   |

#### GetInfoAsync
```csharp
public static async Task<IDictionary<string, string>> GetInfoAsync(Server server, Nullable<TimeSpan> delay)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](./sharedlibrarycore-Server) | server |   |
| `Nullable`&lt;`TimeSpan`&gt; | delay |   |

#### GetVersionAsDouble
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Utilities.cs#L901)
```csharp
public static double GetVersionAsDouble()
```

#### GetVersionAsString
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Utilities.cs#L908)
```csharp
public static string GetVersionAsString()
```

#### FormatExt
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/QueryHelpers/ClientResourceQueryHelper.cs#L16707566)
```csharp
public static string FormatExt(string input, object[] values)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | input |   |
| `object``[]` | values |   |

#### IsInternal
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/QueryHelpers/ClientResourceQueryHelper.cs#L16707566)
```csharp
public static bool IsInternal(IPAddress toTest)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IPAddress` | toTest | The IP address that will be tested |

##### Summary
https://stackoverflow.com/questions/8113546/how-to-determine-whether-an-ip-address-in-private/39120248
                An extension method to determine if an IP address is internal, as specified in RFC1918

##### Returns
Returns true if the IP is internal, false if it is external

#### GetExternalIP
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/QueryHelpers/ClientResourceQueryHelper.cs#L16707566)
```csharp
public static async Task<string> GetExternalIP()
```
##### Summary
retrieves the external IP address of the current running machine

##### Returns


#### IsQuickMessage
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/QueryHelpers/ClientResourceQueryHelper.cs#L180)
```csharp
public static bool IsQuickMessage(string message)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | message |  |

##### Summary
Determines if the given message is a quick message

##### Returns
true if the

#### TrimNewLine
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/QueryHelpers/ClientResourceQueryHelper.cs#L16707566)
```csharp
public static string TrimNewLine(string str)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | str | source string |

##### Summary
trims new line and whitespace from string

##### Returns


#### FixIW4Angles
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/QueryHelpers/ClientResourceQueryHelper.cs#L16707566)
```csharp
public static Vector3 FixIW4Angles(Vector3 vector)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Vector3`](./datamodels-Vector3) | vector |   |

#### ToRadians
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/QueryHelpers/ClientResourceQueryHelper.cs#L16707566)
```csharp
public static float ToRadians(float value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `float` | value |   |

#### ToDegrees
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/QueryHelpers/ClientResourceQueryHelper.cs#L16707566)
```csharp
public static float ToDegrees(float value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `float` | value |   |

#### AngleStuff
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/QueryHelpers/ClientResourceQueryHelper.cs#L16707566)
```csharp
public static double AngleStuff(Vector3 a, Vector3 b)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Vector3`](./datamodels-Vector3) | a |   |
| [`Vector3`](./datamodels-Vector3) | b |   |

#### TryCreatePenalty
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/QueryHelpers/ClientResourceQueryHelper.cs#L16707566)
```csharp
public static async Task<bool> TryCreatePenalty(EFPenalty penalty, IEntityService<EFPenalty> penaltyService, ILogger logger)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFPenalty`](./datamodels-EFPenalty) | penalty |   |
| [`IEntityService`](./sharedlibrarycoreinterfaces-IEntityServiceT)&lt;[`EFPenalty`](./datamodels-EFPenalty)&gt; | penaltyService |   |
| `ILogger` | logger |   |

#### WithWaitCancellation [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/QueryHelpers/ClientResourceQueryHelper.cs#L16707566)
```csharp
public static async Task WithWaitCancellation(Task task, CancellationToken cancellationToken)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Task` | task |   |
| `CancellationToken` | cancellationToken |   |

##### Summary
https://www.planetgeek.ch/2016/12/08/async-method-without-cancellation-support-do-it-my-way/

#### WithWaitCancellation [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/PluginImporter.cs#L30)
```csharp
public static async Task<T> WithWaitCancellation<T>(Task<T> task, CancellationToken cancellationToken)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Task`&lt;`T`&gt; | task |   |
| `CancellationToken` | cancellationToken |   |

#### WithTimeout [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/PluginImporter.cs#L44)
```csharp
public static async Task<T> WithTimeout<T>(Task<T> task, TimeSpan timeout)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Task`&lt;`T`&gt; | task |   |
| `TimeSpan` | timeout |   |

#### WithTimeout [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/PluginImporter.cs#L78)
```csharp
public static async Task WithTimeout(Task task, TimeSpan timeout)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Task` | task |   |
| `TimeSpan` | timeout |   |

#### ShouldHideLevel
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/PluginImporter.cs#L152)
```csharp
public static bool ShouldHideLevel(Permission perm)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Permission` | perm |   |

#### SplitTranslationTokens
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/PluginImporter.cs#L169)
```csharp
public static WebfrontTranslationHelper SplitTranslationTokens(string translationKey)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | translationKey | key for translation lookup |

##### Summary
parses translation string into tokens that are able to be formatted by the webfront

##### Returns


#### FixDirectoryCharacters
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/PluginImporter.cs#L56)
```csharp
public static string FixDirectoryCharacters(string path)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | path | original file path |

##### Summary
replaces any directory separator chars with the platform specific character

##### Returns


#### HumanizeForCurrentCulture [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptCommand.cs#L28)
```csharp
public static string HumanizeForCurrentCulture(TimeSpan timeSpan, int precision, TimeUnit maxUnit, TimeUnit minUnit, string collectionSeparator, bool toWords)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `TimeSpan` | timeSpan |   |
| `int` | precision |   |
| `TimeUnit` | maxUnit |   |
| `TimeUnit` | minUnit |   |
| `string` | collectionSeparator |   |
| `bool` | toWords |   |

##### Summary
wrapper method for humanizee that uses current current culture

#### HumanizeForCurrentCulture [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Utilities.cs#L1179)
```csharp
public static string HumanizeForCurrentCulture(DateTime input, bool utcDate, Nullable<DateTime> dateToCompareAgainst, CultureInfo culture)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DateTime` | input |   |
| `bool` | utcDate |   |
| `Nullable`&lt;`DateTime`&gt; | dateToCompareAgainst |   |
| `CultureInfo` | culture |   |

#### ToTranslatedName
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L35)
```csharp
public static string ToTranslatedName(MetaType metaType)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`MetaType`](./sharedlibrarycoreinterfaces-MetaType) | metaType |   |

#### ToPartialClient
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L35)
```csharp
public static EFClient ToPartialClient(EFClient client)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFClient`](./datamodelsclient-EFClient) | client |   |

#### ToNumericalString [1/4]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L37)
```csharp
public static string ToNumericalString(Nullable<int> value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Nullable`&lt;`int`&gt; | value |   |

#### ToNumericalString [2/4]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L37)
```csharp
public static string ToNumericalString(int value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | value |   |

#### ToNumericalString [3/4]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L39)
```csharp
public static string ToNumericalString(double value, int precision)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `double` | value |   |
| `int` | precision |   |

#### ToNumericalString [4/4]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L39)
```csharp
public static string ToNumericalString(Nullable<double> value, int precision)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Nullable`&lt;`double`&gt; | value |   |
| `int` | precision |   |

#### FragmentMessageForDisplay
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L44)
```csharp
public static string FragmentMessageForDisplay(string message)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | message |   |

#### FindRuleForReason
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L44)
```csharp
public static string FindRuleForReason(string reason, ApplicationConfiguration appConfig, Server server)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | reason |   |
| [`ApplicationConfiguration`](./sharedlibrarycoreconfiguration-ApplicationConfiguration) | appConfig |   |
| [`Server`](./sharedlibrarycore-Server) | server |   |

#### MakeAbbreviation
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L46)
```csharp
public static string MakeAbbreviation(string gameName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | gameName |   |

#### AddConfiguration
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L50)
```csharp
public static IServiceCollection AddConfiguration<TConfigurationType>(IServiceCollection serviceCollection, string fileName, TConfigurationType defaultConfig)
where TConfigurationType : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IServiceCollection` | serviceCollection |   |
| `string` | fileName |   |
| `TConfigurationType` | defaultConfig |   |

#### ExecuteAfterDelay [1/3]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L71)
```csharp
public static void ExecuteAfterDelay(TimeSpan duration, Func<CancellationToken, Task> action, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `TimeSpan` | duration |   |
| `Func`&lt;`CancellationToken`, `Task`&gt; | action |   |
| `CancellationToken` | token |   |

#### ExecuteAfterDelay [2/3]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Utilities.cs#L16707566)
```csharp
public static void ExecuteAfterDelay(int delayMs, Func<CancellationToken, Task> action, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | delayMs |   |
| `Func`&lt;`CancellationToken`, `Task`&gt; | action |   |
| `CancellationToken` | token |   |

#### ExecuteAfterDelay [3/3]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Utilities.cs#L1359)
```csharp
public static void ExecuteAfterDelay(Func<CancellationToken, Task> action, int delayMs, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Func`&lt;`CancellationToken`, `Task`&gt; | action |   |
| `int` | delayMs |   |
| `CancellationToken` | token |   |

#### <PromptInt>g__InputOrDefault|55_0
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L297)
```csharp
internal static string <PromptInt>g__InputOrDefault|55_0()
```

#### <PromptString>g__InputOrDefault|56_0
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Utilities.cs#L721)
```csharp
internal static string <PromptString>g__InputOrDefault|56_0()
```

### Properties
#### DefaultLogger
```csharp
public static ILogger DefaultLogger { get; set; }
```

#### OperatingDirectory
```csharp
public static string OperatingDirectory { get; }
```

#### DefaultCommandTimeout
```csharp
public static TimeSpan DefaultCommandTimeout { get; set; }
```

#### CommandPrefix
```csharp
public static char CommandPrefix { get; set; }
```

#### PermissionLevelOverrides
```csharp
public static Dictionary<Permission, string> PermissionLevelOverrides { get; }
```

#### IsDevelopment
```csharp
public static bool IsDevelopment { get; }
```
##### Summary
indicates if running in development mode

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
