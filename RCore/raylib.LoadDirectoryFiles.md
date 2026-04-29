Load directory filepaths NOTE: Base path is prepended to the scanned filepaths WARNING: Directory is scanned twice, first time to get files count No recursive scanning is done!

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dirPath |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
files = raylib.LoadDirectoryFiles(".")
for i in range(0, files.count - 1)
    print files.paths[i]
end for
raylib.UnloadDirectoryFiles files
```
