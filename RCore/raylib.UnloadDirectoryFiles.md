Unload directory filepaths WARNING: files.count is not reseted to 0 after unloading

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|files |  | |

## Return value

None.

## Notes

## Example

```miniscript
files = raylib.LoadDirectoryFiles(".")
for path in files.paths
    print path
end for
raylib.UnloadDirectoryFiles files
```
