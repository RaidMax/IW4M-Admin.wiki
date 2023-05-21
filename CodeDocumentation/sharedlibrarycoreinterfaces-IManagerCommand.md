# IManagerCommand `Public interface`

## Description
Defines the basic properties of a command

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IManagerCommand[[IManagerCommand]]
  class SharedLibraryCore.Interfaces.IManagerCommand interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Alias`](#alias)<br>Alternative name of the command | `get` |
| `bool` | [`AllowImpersonation`](#allowimpersonation)<br>Indicates if the commands can be run as another client | `get` |
| `string` | [`Description`](#description)<br>Description of the command | `get` |
| `bool` | [`IsBroadcast`](#isbroadcast)<br>Indicates if the command result should be broadcasted to all clients | `get, set` |
| `string` | [`Name`](#name)<br>Name of the command | `get` |
| `Permission` | [`Permission`](#permission)<br>Minimum permission required to execute the command | `get` |
| `bool` | [`RequiresTarget`](#requirestarget)<br>Indicates if target is required | `get` |
| `Game``[]` | [`SupportedGames`](#supportedgames)<br>Games the command is supported on | `get` |
| `string` | [`Syntax`](#syntax)<br>Syntax for using the command | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`ExecuteAsync`](#executeasync)([`GameEvent`](./sharedlibrarycore-GameEvent) gameEvent)<br>Executes the command |

## Details
### Summary
Defines the basic properties of a command

### Methods
#### ExecuteAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L16)
```csharp
public Task ExecuteAsync(GameEvent gameEvent)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](./sharedlibrarycore-GameEvent) | gameEvent | event corresponding to the command |

##### Summary
Executes the command

##### Returns


### Properties
#### Name
```csharp
public string Name { get; }
```
##### Summary
Name of the command

#### Description
```csharp
public string Description { get; }
```
##### Summary
Description of the command

#### Alias
```csharp
public string Alias { get; }
```
##### Summary
Alternative name of the command

#### Permission
```csharp
public Permission Permission { get; }
```
##### Summary
Minimum permission required to execute the command

#### SupportedGames
```csharp
public Game SupportedGames { get; }
```
##### Summary
Games the command is supported on

#### Syntax
```csharp
public string Syntax { get; }
```
##### Summary
Syntax for using the command

#### RequiresTarget
```csharp
public bool RequiresTarget { get; }
```
##### Summary
Indicates if target is required

#### AllowImpersonation
```csharp
public bool AllowImpersonation { get; }
```
##### Summary
Indicates if the commands can be run as another client

#### IsBroadcast
```csharp
public bool IsBroadcast { get; set; }
```
##### Summary
Indicates if the command result should be broadcasted to all clients

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
