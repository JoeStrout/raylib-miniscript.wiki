Update GPU texture rectangle with new pixel data from a RawData. NOTE: pixels must match the texture's format and contain as many pixels as rec; rec must fit completely within the texture

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|texture |  | |
|rec |  | |
|pixels |  | |

## Return value

None.

## Notes

## Example

```miniscript
tex = raylib.LoadTexture("sprite.png")
rec = {x:0, y:0, width:32, height:32}
// RGBA data for the 32x32 region (all red)
pixels = char(255) + char(0) + char(0) + char(255)
pixels = pixels * (32 * 32)
raylib.UpdateTextureRec tex, rec, pixels
raylib.UnloadTexture tex
```
