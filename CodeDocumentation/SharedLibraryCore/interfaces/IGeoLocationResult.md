# IGeoLocationResult `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IGeoLocationResult[[IGeoLocationResult]]
  class SharedLibraryCore.Interfaces.IGeoLocationResult interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`ASN`](#asn) | `get, set` |
| `string` | [`Country`](#country) | `get, set` |
| `string` | [`CountryCode`](#countrycode) | `get, set` |
| `string` | [`Organization`](#organization) | `get, set` |
| `string` | [`Region`](#region) | `get, set` |
| `string` | [`Timezone`](#timezone) | `get, set` |

## Details
### Properties
#### Country
```csharp
public string Country { get; set; }
```

#### CountryCode
```csharp
public string CountryCode { get; set; }
```

#### Region
```csharp
public string Region { get; set; }
```

#### ASN
```csharp
public string ASN { get; set; }
```

#### Timezone
```csharp
public string Timezone { get; set; }
```

#### Organization
```csharp
public string Organization { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
