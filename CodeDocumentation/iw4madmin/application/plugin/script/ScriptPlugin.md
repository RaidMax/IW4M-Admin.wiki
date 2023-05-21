# ScriptPlugin `Public class`

## Description
implementation of IPlugin
            used to proxy script plugin requests

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Plugin.Script
  IW4MAdmin.Application.Plugin.Script.ScriptPlugin[[ScriptPlugin]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IPlugin[[IPlugin]]
  class SharedLibraryCore.Interfaces.IPlugin interfaceStyle;
  end
SharedLibraryCore.Interfaces.IPlugin --> IW4MAdmin.Application.Plugin.Script.ScriptPlugin
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Author`](#author) | `get, set` |
| `bool` | [`IsParser`](#isparser)<br>indicates if the plugin is a parser | `get, private set` |
| `string` | [`Name`](#name) | `get, set` |
| `float` | [`Version`](#version) | `get, set` |
| `FileSystemWatcher` | [`Watcher`](#watcher) | `get` |

### Methods
#### Protected  methods
| Returns | Name |
| --- | --- |
| `void` | [`Finalize`](#finalize)() |

#### Public  methods
| Returns | Name |
| --- | --- |
| `T` | [`ExecuteAction`](#executeaction)(`Delegate` action, `CancellationToken` token, `object``[]` param) |
| `Task` | [`Initialize`](#initialize)([`IManager`](../../../../sharedlibrarycore/interfaces/IManager.md) manager, [`IScriptCommandFactory`](../../../../sharedlibrarycore/interfaces/IScriptCommandFactory.md) scriptCommandFactory, [`IScriptPluginServiceResolver`](../../../../sharedlibrarycore/interfaces/IScriptPluginServiceResolver.md) serviceResolver, [`IConfigurationHandlerV2`](../../../../sharedlibrarycore/interfaces/IConfigurationHandlerV2T.md)&lt;[`ScriptPluginConfiguration`](../../configuration/ScriptPluginConfiguration.md)&gt; configHandler) |
| `Task` | [`OnEventAsync`](#oneventasync)([`GameEvent`](../../../../sharedlibrarycore/GameEvent.md) gameEvent, [`Server`](../../../../sharedlibrarycore/Server.md) server) |
| `Task` | [`OnLoadAsync`](#onloadasync)([`IManager`](../../../../sharedlibrarycore/interfaces/IManager.md) manager) |
| `Task` | [`OnTickAsync`](#ontickasync)([`Server`](../../../../sharedlibrarycore/Server.md) server) |
| `Task` | [`OnUnloadAsync`](#onunloadasync)() |
| `T` | [`WrapDelegate`](#wrapdelegate)(`Delegate` act, `CancellationToken` token, `object``[]` args) |

## Details
### Summary
implementation of IPlugin
            used to proxy script plugin requests

### Inheritance
 - [
`IPlugin`
](../../../../sharedlibrarycore/interfaces/IPlugin.md)

### Constructors
#### ScriptPlugin
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L50)
```csharp
public ScriptPlugin(ILogger logger, string filename, string workingDirectory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger` | logger |   |
| `string` | filename |   |
| `string` | workingDirectory |   |

### Methods
#### Finalize
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L71)
```csharp
protected override void Finalize()
```

#### Initialize
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Utilities.cs#L16707566)
```csharp
public async Task Initialize(IManager manager, IScriptCommandFactory scriptCommandFactory, IScriptPluginServiceResolver serviceResolver, IConfigurationHandlerV2<ScriptPluginConfiguration> configHandler)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IManager`](../../../../sharedlibrarycore/interfaces/IManager.md) | manager |   |
| [`IScriptCommandFactory`](../../../../sharedlibrarycore/interfaces/IScriptCommandFactory.md) | scriptCommandFactory |   |
| [`IScriptPluginServiceResolver`](../../../../sharedlibrarycore/interfaces/IScriptPluginServiceResolver.md) | serviceResolver |   |
| [`IConfigurationHandlerV2`](../../../../sharedlibrarycore/interfaces/IConfigurationHandlerV2T.md)&lt;[`ScriptPluginConfiguration`](../../configuration/ScriptPluginConfiguration.md)&gt; | configHandler |   |

#### OnEventAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Utilities.cs#L1359)
```csharp
public virtual async Task OnEventAsync(GameEvent gameEvent, Server server)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](../../../../sharedlibrarycore/GameEvent.md) | gameEvent |   |
| [`Server`](../../../../sharedlibrarycore/Server.md) | server |   |

#### OnLoadAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L16707566)
```csharp
public virtual Task OnLoadAsync(IManager manager)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IManager`](../../../../sharedlibrarycore/interfaces/IManager.md) | manager |   |

#### OnTickAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L297)
```csharp
public virtual Task OnTickAsync(Server server)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](../../../../sharedlibrarycore/Server.md) | server |   |

#### OnUnloadAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Utilities.cs#L721)
```csharp
public virtual async Task OnUnloadAsync()
```

#### ExecuteAction
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L16707566)
```csharp
public T ExecuteAction<T>(Delegate action, CancellationToken token, object[] param)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Delegate` | action |   |
| `CancellationToken` | token |   |
| `object``[]` | param |   |

#### WrapDelegate
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPlugin.cs#L16707566)
```csharp
public T WrapDelegate<T>(Delegate act, CancellationToken token, object[] args)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Delegate` | act |   |
| `CancellationToken` | token |   |
| `object``[]` | args |   |

### Properties
#### Name
```csharp
public string Name { get; set; }
```

#### Version
```csharp
public float Version { get; set; }
```

#### Author
```csharp
public string Author { get; set; }
```

#### IsParser
```csharp
public virtual bool IsParser { get; private set; }
```
##### Summary
indicates if the plugin is a parser

#### Watcher
```csharp
public FileSystemWatcher Watcher { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
