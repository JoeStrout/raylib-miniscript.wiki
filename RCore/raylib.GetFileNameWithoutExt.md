Get the file name at the end of a path, without its last extension

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|filePath |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |string|

## Notes

## Example

```miniscript
base = raylib.GetFileNameWithoutExt("assets/sprites/hero.png")
print "Base name: " + base   // prints "hero"
```
