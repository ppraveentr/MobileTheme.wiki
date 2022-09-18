# Extensions on View

## Methods

### `setThemeColor(_:)`

Call this function to set the Color's based on `ColorModifierStyle` enum

``` swift
func setThemeColor(_ color: ColorModifierStyle) -> some View 
```

#### Parameters

  - name: Configured `ColorModifierStyle` with `ColorSchemaValue` color

#### Returns

Modified `View` that incorporates modifier.

### `setThemeFont(_:)`

Call this function to set the Color's based on `ColorSchemaValue`

``` swift
func setThemeFont(_ font: ColorSchemaValue<Font>?) -> some View 
```

#### Parameters

  - name: Configured `ligh` and `dark` mode value for `Font`

#### Returns

Modified `View` that incorporates the view modifier.

### `setThemeStyle(_:)`

Call this function to set the style for the elements by using the current body
of the caller that will have the modifier applied to it.

``` swift
func setThemeStyle(_ name: String) -> some View 
```

#### Parameters

  - name: StyleName for the element

#### Returns

Modified `View` that incorporates the view modifier.
