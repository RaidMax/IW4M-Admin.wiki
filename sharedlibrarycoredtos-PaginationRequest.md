# PaginationRequest `Public class`

## Description
pagination information holder class

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos
  SharedLibraryCore.Dtos.PaginationRequest[[PaginationRequest]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Nullable`&lt;`DateTime`&gt; | [`After`](#after) | `get, set` |
| `Nullable`&lt;`DateTime`&gt; | [`Before`](#before) | `get, set` |
| `int` | [`Count`](#count)<br>how many items to take | `get, set` |
| [`SortDirection`](./sharedlibrarycoredtos-SortDirection) | [`Direction`](#direction)<br>direction of ordering | `get, set` |
| `string` | [`Filter`](#filter)<br>filter query | `get, set` |
| `int` | [`Offset`](#offset)<br>how many items to skip | `get, set` |

## Details
### Summary
pagination information holder class

### Constructors
#### PaginationRequest
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dtos/PaginationRequest.cs#L18)
```csharp
public PaginationRequest()
```

### Properties
#### Offset
```csharp
public int Offset { get; set; }
```
##### Summary
how many items to skip

#### Count
```csharp
public int Count { get; set; }
```
##### Summary
how many items to take

#### Filter
```csharp
public string Filter { get; set; }
```
##### Summary
filter query

#### Direction
```csharp
public SortDirection Direction { get; set; }
```
##### Summary
direction of ordering

#### Before
```csharp
public Nullable<DateTime> Before { get; set; }
```

#### After
```csharp
public Nullable<DateTime> After { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
