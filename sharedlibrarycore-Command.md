# Command `Public class`

## Description
Abstract class for command

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore
  SharedLibraryCore.Command[[Command]]
  class SharedLibraryCore.Command abstractStyle;
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IManagerCommand[[IManagerCommand]]
  class SharedLibraryCore.Interfaces.IManagerCommand interfaceStyle;
  end
SharedLibraryCore.Interfaces.IManagerCommand --> SharedLibraryCore.Command
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Alias`](#alias)<br>Alternate name for this command to be executed by | `get, protected set` |
| `bool` | [`AllowImpersonation`](#allowimpersonation)<br>indicates if this command allows impersonation (run as) | `get, set` |
| [`CommandArgument`](./sharedlibrarycorecommands-CommandArgument)`[]` | [`Arguments`](#arguments)<br>Argument list for the command | `get, protected set` |
| `string` | [`Description`](#description)<br>Specifies the command description | `get, protected set` |
| `bool` | [`IsBroadcast`](#isbroadcast) | `get, set` |
| `string` | [`Name`](#name)<br>Specifies the name and string that triggers the command | `get, protected set` |
| `Permission` | [`Permission`](#permission)<br>Minimum permission level to execute command | `get, protected set` |
| `int` | [`RequiredArgumentCount`](#requiredargumentcount)<br>Helper property to determine the number of required args | `get` |
| `bool` | [`RequiresTarget`](#requirestarget)<br>Indicates if the command requires a target to execute on | `get, protected set` |
| `Game``[]` | [`SupportedGames`](#supportedgames) | `get, protected set` |
| `string` | [`Syntax`](#syntax)<br>Helper property to provide the syntax of the command | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`ExecuteAsync`](#executeasync)([`GameEvent`](./sharedlibrarycore-GameEvent) gameEvent)<br>Executes the command |

## Details
### Summary
Abstract class for command

### Inheritance
 - [
`IManagerCommand`
](./sharedlibrarycoreinterfaces-IManagerCommand)

### Constructors
#### Command
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Command.cs#L42)
```csharp
public Command(CommandConfiguration config, ITranslationLookup layout)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`CommandConfiguration`](./sharedlibrarycoreconfiguration-CommandConfiguration) | config |   |
| [`ITranslationLookup`](./sharedlibrarycoreinterfaces-ITranslationLookup) | layout |   |

### Methods
#### ExecuteAsync
```csharp
public abstract Task ExecuteAsync(GameEvent gameEvent)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](./sharedlibrarycore-GameEvent) | gameEvent |  |

##### Summary
Executes the command

##### Returns


### Properties
#### RequiredArgumentCount
```csharp
public int RequiredArgumentCount { get; }
```
##### Summary
Helper property to determine the number of required args

#### Arguments
```csharp
public CommandArgument Arguments { get; protected set; }
```
##### Summary
Argument list for the command

#### Name
```csharp
public string Name { get; protected set; }
```
##### Summary
Specifies the name and string that triggers the command

#### Description
```csharp
public string Description { get; protected set; }
```
##### Summary
Specifies the command description

#### Syntax
```csharp
public virtual string Syntax { get; }
```
##### Summary
Helper property to provide the syntax of the command

#### Alias
```csharp
public string Alias { get; protected set; }
```
##### Summary
Alternate name for this command to be executed by

#### RequiresTarget
```csharp
public bool RequiresTarget { get; protected set; }
```
##### Summary
Indicates if the command requires a target to execute on

#### Permission
```csharp
public Permission Permission { get; protected set; }
```
##### Summary
Minimum permission level to execute command

#### SupportedGames
```csharp
public Game SupportedGames { get; protected set; }
```

#### AllowImpersonation
```csharp
public bool AllowImpersonation { get; set; }
```
##### Summary
indicates if this command allows impersonation (run as)

#### IsBroadcast
```csharp
public virtual bool IsBroadcast { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
