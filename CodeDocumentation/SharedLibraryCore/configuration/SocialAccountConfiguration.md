# SocialAccountConfiguration `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Configuration
  SharedLibraryCore.Configuration.SocialAccountConfiguration[[SocialAccountConfiguration]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`IconId`](#iconid) | `get, set` |
| `string` | [`IconUrl`](#iconurl) | `get, set` |
| `string` | [`Title`](#title) | `get, set` |
| `string` | [`Url`](#url) | `get, set` |

## Details
### Constructors
#### SocialAccountConfiguration
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Alerts/AlertManager.cs#L50)
```csharp
public SocialAccountConfiguration()
```

### Properties
#### Title
```csharp
public string Title { get; set; }
```

#### Url
```csharp
public string Url { get; set; }
```

#### IconUrl
```csharp
public string IconUrl { get; set; }
```

#### IconId
```csharp
public string IconId { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
