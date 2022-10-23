# Extensions on Font

## Methods

### `fromStyleName(styleName:)`

Generate `Font` based on `styleName`

``` swift
static func fromStyleName(styleName: String) -> Font? 
```

### `fromSize(size:weight:)`

Generate `Font` based on `size:​ CGFloat` and `Font/Weight`

``` swift
static func fromSize(size: CGFloat, weight: String) -> Font? 
```

### `weightValue(_:)`

Generate `Font/Weight` based on `weight`

``` swift
static func weightValue(_ weight: String) -> Font.Weight 
```
