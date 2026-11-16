Get the color of the pixel at the start of a RawData, interpreted in the given pixel format (a PIXELFORMAT_* value)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|srcPtr |  | |
|format |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Get the color of a single pixel from raw pixel data bytes
// (pixelData is a binary string containing raw RGBA bytes)
c = raylib.GetPixelColor(pixelData, raylib.PIXELFORMAT_UNCOMPRESSED_R8G8B8A8)
print c
```
