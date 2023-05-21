# ConfigurationWatcher `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.IO
  IW4MAdmin.Application.IO.ConfigurationWatcher[[ConfigurationWatcher]]
  end
  subgraph System
System.IDisposable[[IDisposable]]
  end
System.IDisposable --> IW4MAdmin.Application.IO.ConfigurationWatcher
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`Dispose`](#dispose)() |
| `void` | [`Register`](#register)(`string` fileName, `Action`&lt;`string`&gt; fileUpdated) |
| `void` | [`Unregister`](#unregister)(`string` fileName) |

## Details
### Inheritance
 - `IDisposable`

### Constructors
#### ConfigurationWatcher
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/ConfigurationWatcher.cs#L11)
```csharp
public ConfigurationWatcher()
```

### Methods
#### Dispose
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/ConfigurationWatcher.cs#L27)
```csharp
public virtual void Dispose()
```

#### Register
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/ConfigurationWatcher.cs#L33)
```csharp
public void Register(string fileName, Action<string> fileUpdated)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | fileName |   |
| `Action`&lt;`string`&gt; | fileUpdated |   |

#### Unregister
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/ConfigurationWatcher.cs#L43)
```csharp
public void Unregister(string fileName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | fileName |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
