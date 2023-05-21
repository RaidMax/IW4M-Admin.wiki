# ClientEntityConverter `Internal class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Misc
  IW4MAdmin.Application.Misc.ClientEntityConverter[[ClientEntityConverter]]
  end
  subgraph Newtonsoft.Json
Newtonsoft.Json.JsonConverter[[JsonConverter]]
  end
Newtonsoft.Json.JsonConverter --> IW4MAdmin.Application.Misc.ClientEntityConverter
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `bool` | [`CanConvert`](#canconvert)(`Type` objectType) |
| `object` | [`ReadJson`](#readjson)(`JsonReader` reader, `Type` objectType, `object` existingValue, `JsonSerializer` serializer) |
| `void` | [`WriteJson`](#writejson)(`JsonWriter` writer, `object` value, `JsonSerializer` serializer) |

## Details
### Inheritance
 - `JsonConverter`

### Constructors
#### ClientEntityConverter
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFMeta.cs#L33)
```csharp
public ClientEntityConverter()
```

### Methods
#### CanConvert
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/SerializationHelpers.cs#L58)
```csharp
public override bool CanConvert(Type objectType)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Type` | objectType |   |

#### ReadJson
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/SerializationHelpers.cs#L61)
```csharp
public override object ReadJson(JsonReader reader, Type objectType, object existingValue, JsonSerializer serializer)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `JsonReader` | reader |   |
| `Type` | objectType |   |
| `object` | existingValue |   |
| `JsonSerializer` | serializer |   |

#### WriteJson
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/SerializationHelpers.cs#L83)
```csharp
public override void WriteJson(JsonWriter writer, object value, JsonSerializer serializer)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `JsonWriter` | writer |   |
| `object` | value |   |
| `JsonSerializer` | serializer |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
