# StaticHelpers `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.RCon
  SharedLibraryCore.RCon.StaticHelpers[[StaticHelpers]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `TimeSpan` | [`SocketTimeout`](#sockettimeout)(`int` retryAttempt)<br>timeout in seconds to wait for a socket send or receive before giving up |

## Details
### Nested types
#### Enums
 - `QueryType`

### Methods
#### SocketTimeout
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginWebRequest.cs#L5)
```csharp
public static TimeSpan SocketTimeout(int retryAttempt)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | retryAttempt |   |

##### Summary
timeout in seconds to wait for a socket send or receive before giving up

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
