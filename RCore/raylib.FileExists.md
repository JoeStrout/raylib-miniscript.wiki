Check if the file exists

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
if raylib.FileExists("save.dat") then
    print "Save file found."
else
    print "No save file."
end if
```
