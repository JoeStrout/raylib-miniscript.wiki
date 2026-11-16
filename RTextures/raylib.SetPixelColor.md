Write a color, in the given pixel format (a PIXELFORMAT_* value), to the start of a RawData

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
raylib.SetPixelColor pixels, raylib.RED, raylib.PIXELFORMAT_UNCOMPRESSED_R8G8B8A8
```
