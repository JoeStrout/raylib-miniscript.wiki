Export image as a C code file (.h) defining an array of bytes. Returns true on success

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
img = raylib.GenImageChecked(64, 64, 8, 8, raylib.WHITE, raylib.BLACK)
raylib.ExportImageAsCode img, "checkerboard.h"
raylib.UnloadImage img
```
