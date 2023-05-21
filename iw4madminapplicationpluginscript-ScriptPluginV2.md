# ScriptPluginV2 `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Plugin.Script
  IW4MAdmin.Application.Plugin.Script.ScriptPluginV2[[ScriptPluginV2]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IPluginV2[[IPluginV2]]
  class SharedLibraryCore.Interfaces.IPluginV2 interfaceStyle;
  SharedLibraryCore.Interfaces.IModularAssembly[[IModularAssembly]]
  class SharedLibraryCore.Interfaces.IModularAssembly interfaceStyle;
  end
SharedLibraryCore.Interfaces.IPluginV2 --> IW4MAdmin.Application.Plugin.Script.ScriptPluginV2
SharedLibraryCore.Interfaces.IModularAssembly --> SharedLibraryCore.Interfaces.IPluginV2
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Author`](#author) | `get, private set` |
| `string` | [`Name`](#name) | `get, private set` |
| `string` | [`Version`](#version) | `get, private set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`ExecuteWithErrorHandling`](#executewitherrorhandling)(`Action`&lt;`Engine`&gt; work) |
| `object` | [`QueryWithErrorHandling`](#querywitherrorhandling)(`Delegate` action, `object``[]` args) |

## Details
### Inheritance
 - [
`IPluginV2`
](./sharedlibrarycoreinterfaces-IPluginV2)
 - [
`IModularAssembly`
](./sharedlibrarycoreinterfaces-IModularAssembly)

### Nested types
#### Classes
 - `EnumsToStringConverter`

### Constructors
#### ScriptPluginV2
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/RCon/CommandPrefix.cs#L8)
```csharp
public ScriptPluginV2(string fileName, ILogger<ScriptPluginV2> logger, IScriptPluginServiceResolver pluginServiceResolver, IScriptCommandFactory scriptCommandFactory, IConfigurationHandlerV2<ScriptPluginConfiguration> configHandler, IInteractionRegistration interactionRegistration)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | fileName |   |
| `ILogger`&lt;[`ScriptPluginV2`](iw4madminapplicationpluginscript-ScriptPluginV2)&gt; | logger |   |
| [`IScriptPluginServiceResolver`](./sharedlibrarycoreinterfaces-IScriptPluginServiceResolver) | pluginServiceResolver |   |
| [`IScriptCommandFactory`](./sharedlibrarycoreinterfaces-IScriptCommandFactory) | scriptCommandFactory |   |
| [`IConfigurationHandlerV2`](./sharedlibrarycoreinterfaces-IConfigurationHandlerV2T)&lt;[`ScriptPluginConfiguration`](./iw4madminapplicationconfiguration-ScriptPluginConfiguration)&gt; | configHandler |   |
| [`IInteractionRegistration`](./sharedlibrarycoreinterfaces-IInteractionRegistration) | interactionRegistration |   |

### Methods
#### ExecuteWithErrorHandling
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/RCon/CommandPrefix.cs#L8)
```csharp
public void ExecuteWithErrorHandling(Action<Engine> work)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Action`&lt;`Engine`&gt; | work |   |

#### QueryWithErrorHandling
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/RCon/CommandPrefix.cs#L9)
```csharp
public object QueryWithErrorHandling(Delegate action, object[] args)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Delegate` | action |   |
| `object``[]` | args |   |

### Properties
#### Name
```csharp
public virtual string Name { get; private set; }
```

#### Author
```csharp
public virtual string Author { get; private set; }
```

#### Version
```csharp
public virtual string Version { get; private set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
