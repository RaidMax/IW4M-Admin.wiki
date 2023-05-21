# PageList `Internal class`

## Description
implementatin of IPageList that supports basic
            pages title and page location for webfront

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application
  IW4MAdmin.Application.PageList[[PageList]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IPageList[[IPageList]]
  class SharedLibraryCore.Interfaces.IPageList interfaceStyle;
  end
SharedLibraryCore.Interfaces.IPageList --> IW4MAdmin.Application.PageList
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `IDictionary`&lt;`string`, `string`&gt; | [`Pages`](#pages)<br>Pages dictionary<br>            Key = page name<br>            Value = page location (url) | `get, set` |

## Details
### Summary
implementatin of IPageList that supports basic
            pages title and page location for webfront

### Inheritance
 - [
`IPageList`
](../../sharedlibrarycore/interfaces/IPageList.md)

### Constructors
#### PageList
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/PageList.cs#L21)
```csharp
public PageList()
```

### Properties
#### Pages
```csharp
public virtual IDictionary<string, string> Pages { get; set; }
```
##### Summary
Pages dictionary
            Key = page name
            Value = page location (url)

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
