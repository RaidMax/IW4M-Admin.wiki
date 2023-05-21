# BaseController `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore
  SharedLibraryCore.BaseController[[BaseController]]
  end
  subgraph Microsoft.AspNetCore.Mvc
Microsoft.AspNetCore.Mvc.Controller[[Controller]]
  end
Microsoft.AspNetCore.Mvc.Controller --> SharedLibraryCore.BaseController
```

## Members
### Properties
#### Protected  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`ApplicationConfiguration`](./sharedlibrarycoreconfiguration-ApplicationConfiguration) | [`AppConfig`](#appconfig) | `get` |
| `bool` | [`Authorized`](#authorized) | `get, set` |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | [`Client`](#client) | `get` |
| [`TranslationLookup`](./sharedlibrarycorelocalization-TranslationLookup) | [`Localization`](#localization) | `get` |

#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`IManager`](./sharedlibrarycoreinterfaces-IManager) | [`Manager`](#manager) | `get` |

### Methods
#### Protected  methods
| Returns | Name |
| --- | --- |
| `Task` | [`SignInAsync`](#signinasync)(`ClaimsPrincipal` claimsPrinciple) |

#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`OnActionExecuting`](#onactionexecuting)(`ActionExecutingContext` context) |

## Details
### Inheritance
 - `Controller`

### Constructors
#### BaseController
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/BaseController.cs#L43)
```csharp
public BaseController(IManager manager)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IManager`](./sharedlibrarycoreinterfaces-IManager) | manager |   |

### Methods
#### SignInAsync
```csharp
protected async Task SignInAsync(ClaimsPrincipal claimsPrinciple)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ClaimsPrincipal` | claimsPrinciple |   |

#### OnActionExecuting
```csharp
public override async void OnActionExecuting(ActionExecutingContext context)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ActionExecutingContext` | context |   |

### Properties
#### Authorized
```csharp
protected bool Authorized { get; set; }
```

#### Localization
```csharp
protected TranslationLookup Localization { get; }
```

#### Client
```csharp
protected EFClient Client { get; }
```

#### AppConfig
```csharp
protected ApplicationConfiguration AppConfig { get; }
```

#### Manager
```csharp
public IManager Manager { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
