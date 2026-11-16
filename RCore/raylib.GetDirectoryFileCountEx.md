Count the files in a directory with the given extensions (e.g. ".png;.jpg"; include "DIR" to count directories too), optionally searching subdirectories. Returns 0 once sandboxed, and on web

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
