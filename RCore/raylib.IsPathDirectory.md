Check if provided path points to an existing directory. Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|path |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

Returns false for paths that do not exist. (raylib's own `IsPathDirectory` returns true for anything that isn't a regular file; this wrapper also requires the directory to exist.)

## Example

```miniscript
if raylib.IsPathDirectory("assets") then print "assets is a directory"
```
