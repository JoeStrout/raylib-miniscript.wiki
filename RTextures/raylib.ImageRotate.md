Rotate image (in place) by the given degrees

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |
|degrees |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.GenImageColor(64, 32, raylib.RED)
raylib.ImageRotate img, 45
raylib.UnloadImage img
```
