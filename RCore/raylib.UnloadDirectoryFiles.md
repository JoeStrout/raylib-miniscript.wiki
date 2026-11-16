Does nothing; LoadDirectoryFiles/LoadDirectoryFilesEx return ordinary lists, which need no unloading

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
