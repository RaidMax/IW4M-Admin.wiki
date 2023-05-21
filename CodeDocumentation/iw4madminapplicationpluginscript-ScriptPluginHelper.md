# ScriptPluginHelper `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Plugin.Script
  IW4MAdmin.Application.Plugin.Script.ScriptPluginHelper[[ScriptPluginHelper]]
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`GetUrl`](#geturl-12)(`...`) |
| `void` | [`PostUrl`](#posturl)(`string` url, `string` body, `string` bearerToken, `Delegate` callback) |
| `void` | [`RequestNotifyAfterDelay`](#requestnotifyafterdelay)(`int` delayMs, `Delegate` callback) |
| `void` | [`RequestUrl`](#requesturl)([`ScriptPluginWebRequest`](./iw4madminapplicationpluginscript-ScriptPluginWebRequest) request, `Delegate` callback) |

## Details
### Constructors
#### ScriptPluginHelper
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginHelper.cs#L17)
```csharp
public ScriptPluginHelper(IManager manager, ScriptPluginV2 scriptPlugin)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IManager`](./sharedlibrarycoreinterfaces-IManager) | manager |   |
| [`ScriptPluginV2`](./iw4madminapplicationpluginscript-ScriptPluginV2) | scriptPlugin |   |

### Methods
#### GetUrl [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginHelper.cs#L27)
```csharp
public void GetUrl(string url, Delegate callback)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | url |   |
| `Delegate` | callback |   |

#### GetUrl [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginHelper.cs#L32)
```csharp
public void GetUrl(string url, string bearerToken, Delegate callback)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | url |   |
| `string` | bearerToken |   |
| `Delegate` | callback |   |

#### PostUrl
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginHelper.cs#L38)
```csharp
public void PostUrl(string url, string body, string bearerToken, Delegate callback)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | url |   |
| `string` | body |   |
| `string` | bearerToken |   |
| `Delegate` | callback |   |

#### RequestUrl
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginHelper.cs#L16707566)
```csharp
public void RequestUrl(ScriptPluginWebRequest request, Delegate callback)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ScriptPluginWebRequest`](./iw4madminapplicationpluginscript-ScriptPluginWebRequest) | request |   |
| `Delegate` | callback |   |

#### RequestNotifyAfterDelay
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginHelper.cs#L16707566)
```csharp
public void RequestNotifyAfterDelay(int delayMs, Delegate callback)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | delayMs |   |
| `Delegate` | callback |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
