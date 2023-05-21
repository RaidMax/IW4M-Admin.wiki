# LogPathGeneratorInfo `Public class`

## Description
dto class for handling log path generation

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Misc
  IW4MAdmin.Application.Misc.LogPathGeneratorInfo[[LogPathGeneratorInfo]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`BaseGameDirectory`](#basegamedirectory)<br>directory under the paths where data comes from by default fs_basegame | `get, set` |
| `string` | [`BasePathDirectory`](#basepathdirectory)<br>base game root path fs_basepath | `get, set` |
| `string` | [`GameDirectory`](#gamedirectory)<br>overide game directory plugin driven | `get, set` |
| `string` | [`HomePathDirectory`](#homepathdirectory)<br>directory for local storage fs_homepath | `get, set` |
| `bool` | [`IsOneLog`](#isonelog)<br>indicates that the game does not log to the mods folder (when mod is loaded),<br>            but rather always to the fs_basegame directory | `get, set` |
| `bool` | [`IsWindows`](#iswindows)<br>indicates if running on windows | `get, set` |
| `string` | [`LogFile`](#logfile)<br>log file name g_log | `get, set` |
| `string` | [`ModDirectory`](#moddirectory)<br>game director fs_game | `get, set` |

## Details
### Summary
dto class for handling log path generation

### Constructors
#### LogPathGeneratorInfo
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Localization/Layout.cs#L30)
```csharp
public LogPathGeneratorInfo()
```

### Properties
#### BaseGameDirectory
```csharp
public string BaseGameDirectory { get; set; }
```
##### Summary
directory under the paths where data comes from by default fs_basegame

#### BasePathDirectory
```csharp
public string BasePathDirectory { get; set; }
```
##### Summary
base game root path fs_basepath

#### HomePathDirectory
```csharp
public string HomePathDirectory { get; set; }
```
##### Summary
directory for local storage fs_homepath

#### GameDirectory
```csharp
public string GameDirectory { get; set; }
```
##### Summary
overide game directory plugin driven

#### ModDirectory
```csharp
public string ModDirectory { get; set; }
```
##### Summary
game director fs_game

#### LogFile
```csharp
public string LogFile { get; set; }
```
##### Summary
log file name g_log

#### IsWindows
```csharp
public bool IsWindows { get; set; }
```
##### Summary
indicates if running on windows

#### IsOneLog
```csharp
public bool IsOneLog { get; set; }
```
##### Summary
indicates that the game does not log to the mods folder (when mod is loaded),
            but rather always to the fs_basegame directory

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
