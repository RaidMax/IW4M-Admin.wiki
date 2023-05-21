# TokenState `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Helpers
  SharedLibraryCore.Helpers.TokenState[[TokenState]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`RemainingTime`](#remainingtime) | `get` |
| `DateTime` | [`RequestTime`](#requesttime) | `get, set` |
| `string` | [`Token`](#token) | `get, set` |
| `TimeSpan` | [`TokenDuration`](#tokenduration) | `get, set` |

## Details
### Constructors
#### TokenState
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/TokenState.cs#L7)
```csharp
public TokenState()
```

### Properties
#### RequestTime
```csharp
public DateTime RequestTime { get; set; }
```

#### TokenDuration
```csharp
public TimeSpan TokenDuration { get; set; }
```

#### Token
```csharp
public string Token { get; set; }
```

#### RemainingTime
```csharp
public string RemainingTime { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
