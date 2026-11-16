Convert image (in place) to power-of-two size, padding with fill color. Can be useful on OpenGL ES 2.0 (web)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |
|fill |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.GenImageColor(60, 40, raylib.RED)
raylib.ImageToPOT img, raylib.BLACK   // pads to 64x64
raylib.UnloadImage img
```
