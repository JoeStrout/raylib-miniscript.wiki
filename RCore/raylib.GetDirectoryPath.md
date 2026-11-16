Get the directory part of a file path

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
dir = raylib.GetDirectoryPath("assets/sprites/hero.png")
print "Directory: " + dir   // prints "assets/sprites"
```
