Unload file data allocated by LoadFileData()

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
