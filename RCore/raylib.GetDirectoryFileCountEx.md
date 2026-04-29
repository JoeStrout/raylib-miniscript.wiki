GetDirectoryFileCountEx

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|basePath |  | |
|filter |  | |
|scanSubdirs | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
n = raylib.GetDirectoryFileCountEx("assets", "*.png", false)
print "PNG files in assets: " + n
```
