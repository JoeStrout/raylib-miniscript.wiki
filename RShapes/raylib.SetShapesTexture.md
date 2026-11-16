Set texture and source rectangle to be used for shapes drawing. Useful for batching: e.g. pointing at a white area of a font texture lets shapes and text draw in a single draw call

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|texture |  | |
|rec |  | |

## Return value

None.

## Notes

## Example

```miniscript
// Set a custom texture for shapes rendering
tex = raylib.LoadTexture("atlas.png")
source = {x:0, y:0, width:1, height:1}
raylib.SetShapesTexture tex, source
```
