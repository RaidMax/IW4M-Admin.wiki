# CommunityInformationConfiguration `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Configuration
  SharedLibraryCore.Configuration.CommunityInformationConfiguration[[CommunityInformationConfiguration]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Description`](#description) | `get, set` |
| `bool` | [`EnableBanner`](#enablebanner) | `get, set` |
| `bool` | [`IsEnabled`](#isenabled) | `get, set` |
| `string` | [`Name`](#name) | `get, set` |
| [`SocialAccountConfiguration`](./sharedlibrarycoreconfiguration-SocialAccountConfiguration)`[]` | [`SocialAccounts`](#socialaccounts) | `get, set` |

## Details
### Constructors
#### CommunityInformationConfiguration
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/CommunityInformationConfiguration.cs#L5)
```csharp
public CommunityInformationConfiguration()
```

### Properties
#### Name
```csharp
public string Name { get; set; }
```

#### Description
```csharp
public string Description { get; set; }
```

#### EnableBanner
```csharp
public bool EnableBanner { get; set; }
```

#### SocialAccounts
```csharp
public SocialAccountConfiguration SocialAccounts { get; set; }
```

#### IsEnabled
```csharp
public bool IsEnabled { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
