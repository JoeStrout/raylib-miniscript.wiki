Get pixel data size in bytes for the given width, height, and pixel format (works for image or texture data)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|width |  | |
|height |  | |
|format |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
// How many bytes does a 64x64 RGBA image require?
n = raylib.GetPixelDataSize(64, 64, raylib.PIXELFORMAT_UNCOMPRESSED_R8G8B8A8)
print n  // 16384 (64 * 64 * 4)
```
