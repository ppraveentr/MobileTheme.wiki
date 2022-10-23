# ThemesManager

``` swift
public class ThemesManager: ObservableObject 
```

## Inheritance

`ObservableObject`

## Properties

### `shared`

``` swift
public static let shared 
```

### `themeModel`

``` swift
@Published public private(set) var themeModel: ThemeModel?
```

## Methods

### `loadThemeModel(_:)`

Call this function to generate `ColorSchemeValue:​ ThemeModel`,
For `light` and `dark` style from Data dictionary ofType`ThemeDic`

``` swift
public static func loadThemeModel(_ jsonData: Data) throws 
```

#### Parameters

  - jsonData: `ColorSchemeValue<Data>` of json  for `light` and `dark` style
