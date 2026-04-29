Set pixel color formatted into destination pointer

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dstPtr |  | |
|color |  | |
|format |  | |

## Return value

None.

## Notes

## Example

```miniscript
// Set the color of a raw pixel buffer
pixels = " " * 4  // 1 RGBA pixel placeholder
raylib.SetPixelColor(pixels, raylib.RED, raylib.PIXELFORMAT_UNCOMPRESSED_R8G8B8A8)
```
