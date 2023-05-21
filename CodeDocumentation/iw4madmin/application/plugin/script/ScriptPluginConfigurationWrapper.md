# ScriptPluginConfigurationWrapper `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Plugin.Script
  IW4MAdmin.Application.Plugin.Script.ScriptPluginConfigurationWrapper[[ScriptPluginConfigurationWrapper]]
  end
```

## Members
### Methods
#### Protected  methods
| Returns | Name |
| --- | --- |
| `void` | [`Finalize`](#finalize)() |

#### Public  methods
| Returns | Name |
| --- | --- |
| `JsValue` | [`GetValue`](#getvalue-12)(`...`) |
| `void` | [`SetName`](#setname)(`string` name) |
| `Task` | [`SetValue`](#setvalue)(`string` key, `object` value) |

## Details
### Constructors
#### ScriptPluginConfigurationWrapper
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginConfigurationWrapper.cs#L23)
```csharp
public ScriptPluginConfigurationWrapper(string pluginName, Engine scriptEngine, IConfigurationHandlerV2<ScriptPluginConfiguration> configHandler)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | pluginName |   |
| `Engine` | scriptEngine |   |
| [`IConfigurationHandlerV2`](../../../../sharedlibrarycore/interfaces/IConfigurationHandlerV2T.md)&lt;[`ScriptPluginConfiguration`](../../configuration/ScriptPluginConfiguration.md)&gt; | configHandler |   |

### Methods
#### Finalize
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginConfigurationWrapper.cs#L37)
```csharp
protected override void Finalize()
```

#### SetName
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginConfigurationWrapper.cs#L42)
```csharp
public void SetName(string name)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name |   |

#### SetValue
```csharp
public async Task SetValue(string key, object value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | key |   |
| `object` | value |   |

#### GetValue [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginConfigurationWrapper.cs#L80)
```csharp
public JsValue GetValue(string key)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | key |   |

#### GetValue [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginConfigurationWrapper.cs#L83)
```csharp
public JsValue GetValue(string key, Delegate updateCallback)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | key |   |
| `Delegate` | updateCallback |   |

### Events
#### ConfigurationUpdated
```csharp
public event Action<JsValue, Delegate> ConfigurationUpdated
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
