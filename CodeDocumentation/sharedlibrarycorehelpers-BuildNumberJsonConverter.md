# BuildNumberJsonConverter `Public class`

## Description
JSON converter for the build number

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Helpers
  SharedLibraryCore.Helpers.BuildNumberJsonConverter[[BuildNumberJsonConverter]]
  end
  subgraph Newtonsoft.Json
Newtonsoft.Json.JsonConverter[[JsonConverter]]
  end
Newtonsoft.Json.JsonConverter --> SharedLibraryCore.Helpers.BuildNumberJsonConverter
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
### Summary
JSON converter for the build number

### Inheritance
 - `JsonConverter`

### Constructors
#### BuildNumberJsonConverter
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IW4MServer.cs#L16707566)
```csharp
public BuildNumberJsonConverter()
```

### Methods
#### CanConvert
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/BuildNumberJsonConverter.cs#L12)
```csharp
public override bool CanConvert(Type objectType)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Type` | objectType |   |

#### ReadJson
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/BuildNumberJsonConverter.cs#L18)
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
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/BuildNumberJsonConverter.cs#L23)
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
