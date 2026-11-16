End VR drawing process (and desktop mirror). Not supported on web

## Parameters

None.

## Return value

None.

## Notes

## Example

```miniscript
raylib.BeginDrawing
raylib.ClearBackground raylib.BLACK
raylib.BeginVrStereoMode vrConfig
// ... draw VR stereo content ...
raylib.EndVrStereoMode
raylib.EndDrawing
```
