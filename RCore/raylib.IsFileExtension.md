Check file extension, including the dot (e.g. ".png"); ext may list several, like ".png;.jpg"

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName |  | |
|ext |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
fileName = "image.png"
if raylib.IsFileExtension(fileName, ".png") then
    print "It's a PNG file."
else
    print "Not a PNG file."
end if
```
