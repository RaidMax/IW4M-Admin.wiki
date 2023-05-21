# ColorCode `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore
  SharedLibraryCore.ColorCode[[ColorCode]]
  end
  subgraph Microsoft.AspNetCore.Razor.TagHelpers
Microsoft.AspNetCore.Razor.TagHelpers.TagHelper[[TagHelper]]
  end
Microsoft.AspNetCore.Razor.TagHelpers.TagHelper --> SharedLibraryCore.ColorCode
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Value`](#value) | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`Process`](#process)(`TagHelperContext` context, `TagHelperOutput` output) |

## Details
### Inheritance
 - `TagHelper`

### Constructors
#### ColorCode
```csharp
public ColorCode(ApplicationConfiguration appConfig)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ApplicationConfiguration`](./sharedlibrarycoreconfiguration-ApplicationConfiguration) | appConfig |   |

### Methods
#### Process
```csharp
public override void Process(TagHelperContext context, TagHelperOutput output)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `TagHelperContext` | context |   |
| `TagHelperOutput` | output |   |

### Properties
#### Value
```csharp
public string Value { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
