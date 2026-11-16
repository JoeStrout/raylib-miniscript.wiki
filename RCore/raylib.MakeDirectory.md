Create directories (including full path requested); returns 0 on success. Not supported on web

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
result = raylib.MakeDirectory("saves/slot1")
if result == 0 then print "Directory created"
```
