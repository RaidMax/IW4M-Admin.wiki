# ScriptPluginTimerHelper `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Plugin.Script
  IW4MAdmin.Application.Plugin.Script.ScriptPluginTimerHelper[[ScriptPluginTimerHelper]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IScriptPluginTimerHelper[[IScriptPluginTimerHelper]]
  class SharedLibraryCore.Interfaces.IScriptPluginTimerHelper interfaceStyle;
  end
SharedLibraryCore.Interfaces.IScriptPluginTimerHelper --> IW4MAdmin.Application.Plugin.Script.ScriptPluginTimerHelper
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`IsRunning`](#isrunning) | `get, private set` |

### Methods
#### Protected  methods
| Returns | Name |
| --- | --- |
| `void` | [`Finalize`](#finalize)() |

#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`OnTick`](#ontick)(`Delegate` action, `string` actionName) |
| `void` | [`SetDependency`](#setdependency)(`SemaphoreSlim` dependentSemaphore) |
| `void` | [`Start`](#start-13)(`...`) |
| `void` | [`Stop`](#stop)() |

## Details
### Inheritance
 - [
`IScriptPluginTimerHelper`
](../../../../sharedlibrarycore/interfaces/IScriptPluginTimerHelper.md)

### Constructors
#### ScriptPluginTimerHelper
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginTimerHelper.cs#L18)
```csharp
public ScriptPluginTimerHelper(ILogger<ScriptPluginTimerHelper> logger)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`ScriptPluginTimerHelper`](iw4madmin/application/plugin/script/ScriptPluginTimerHelper.md)&gt; | logger |   |

### Methods
#### Finalize
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginTimerHelper.cs#L33)
```csharp
protected override void Finalize()
```

#### Start [1/3]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginTimerHelper.cs#L43)
```csharp
public virtual void Start(int delay, int interval)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | delay |   |
| `int` | interval |   |

#### Start [2/3]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginTimerHelper.cs#L69)
```csharp
public virtual void Start(int interval)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | interval |   |

#### Start [3/3]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginTimerHelper.cs#L74)
```csharp
public virtual void Start()
```

#### Stop
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginTimerHelper.cs#L79)
```csharp
public virtual void Stop()
```

#### OnTick
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginTimerHelper.cs#L93)
```csharp
public virtual void OnTick(Delegate action, string actionName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Delegate` | action |   |
| `string` | actionName |   |

#### SetDependency
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginTimerHelper.cs#L196)
```csharp
public virtual void SetDependency(SemaphoreSlim dependentSemaphore)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `SemaphoreSlim` | dependentSemaphore |   |

### Properties
#### IsRunning
```csharp
public virtual bool IsRunning { get; private set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
