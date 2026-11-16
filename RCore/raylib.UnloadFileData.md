Release the buffer of a RawData from LoadFileData(), leaving it empty. Not needed: the RawData is freed automatically. Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|data |  | |

## Return value

None.

## Notes

## Example

```miniscript
data = raylib.LoadFileData("sprite.bin")
// ... use data ...
raylib.UnloadFileData data
```
