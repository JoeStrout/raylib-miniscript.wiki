Premultiply alpha channel

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.LoadImage("sprite.png")
raylib.ImageAlphaPremultiply img
raylib.ExportImage img, "sprite_premult.png"
raylib.UnloadImage img
```
