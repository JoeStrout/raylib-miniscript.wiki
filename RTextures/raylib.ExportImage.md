Export image data to file NOTE: File format depends on fileName extension

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |
|fileName |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
img = raylib.GenImageColor(64, 64, raylib.RED)
raylib.ExportImage img, "red.png"
raylib.UnloadImage img
```
