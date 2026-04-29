Check if a directory path exists

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dirPath |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
if raylib.DirectoryExists("output") then
    print "Output directory found."
else
    print "Output directory missing."
end if
```
