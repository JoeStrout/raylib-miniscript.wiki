Get file modification time (last write time), in seconds since the Unix epoch. Not supported on web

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
t = raylib.GetFileModTime("config.txt")
print "Last modified (unix time): " + t
```
