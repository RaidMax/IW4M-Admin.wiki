# CommandConfiguration `Public class`

## Description
Basic command configuration

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Configuration
  SharedLibraryCore.Configuration.CommandConfiguration[[CommandConfiguration]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IBaseConfiguration[[IBaseConfiguration]]
  class SharedLibraryCore.Interfaces.IBaseConfiguration interfaceStyle;
  end
SharedLibraryCore.Interfaces.IBaseConfiguration --> SharedLibraryCore.Configuration.CommandConfiguration
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`BroadcastCommandPrefix`](#broadcastcommandprefix)<br>prefix indicating that the chat message is a broadcast command | `get, set` |
| `string` | [`CommandPrefix`](#commandprefix)<br>prefix indicated the chat message is a command | `get, set` |
| `Dictionary`&lt;`string`, [`CommandProperties`](./sharedlibrarycoreconfiguration-CommandProperties)&gt; | [`Commands`](#commands)<br>Dict of command class names mapped to configurable properties | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`IBaseConfiguration`](./sharedlibrarycoreinterfaces-IBaseConfiguration) | [`Generate`](#generate)() |
| `string` | [`Name`](#name)() |

## Details
### Summary
Basic command configuration

### Inheritance
 - [
`IBaseConfiguration`
](./sharedlibrarycoreinterfaces-IBaseConfiguration)

### Constructors
#### CommandConfiguration
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/CommandConfiguration.cs#L17)
```csharp
public CommandConfiguration()
```

### Methods
#### Generate
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/CommandConfiguration.cs#L32)
```csharp
public virtual IBaseConfiguration Generate()
```

#### Name
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/CommandConfiguration.cs#L37)
```csharp
public virtual string Name()
```

### Properties
#### Commands
```csharp
public Dictionary<string, CommandProperties> Commands { get; set; }
```
##### Summary
Dict of command class names mapped to configurable properties

#### CommandPrefix
```csharp
public string CommandPrefix { get; set; }
```
##### Summary
prefix indicated the chat message is a command

#### BroadcastCommandPrefix
```csharp
public string BroadcastCommandPrefix { get; set; }
```
##### Summary
prefix indicating that the chat message is a broadcast command

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
