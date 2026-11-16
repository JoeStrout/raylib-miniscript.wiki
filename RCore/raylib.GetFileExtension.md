Get the extension of a file name, including the dot (e.g. ".png"), or "" if it has none

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |string|

## Notes

## Example

```miniscript
ext = raylib.GetFileExtension("assets/hero.png")
print "Extension: " + ext   // prints ".png"
```
