Unload dropped filepaths

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|files |  | |

## Return value

None.

## Notes

## Example

```miniscript
if raylib.IsFileDropped then
    dropped = raylib.LoadDroppedFiles
    for path in dropped.paths
        print path
    end for
    raylib.UnloadDroppedFiles dropped
end if
```
