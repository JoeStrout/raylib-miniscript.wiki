Get a list of the paths of files dropped into the window. Returns an empty list once sandboxed, and on web

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
if raylib.IsFileDropped then
    dropped = raylib.LoadDroppedFiles
    for i in range(0, dropped.count - 1)
        print "Dropped: " + dropped.paths[i]
    end for
    raylib.UnloadDroppedFiles dropped
end if
```
