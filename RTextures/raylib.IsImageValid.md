Check if an image is valid (has data and a valid size and format)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
img = raylib.LoadImage("sprite.png")
if raylib.IsImageValid(img) then
    print "Image loaded successfully"
    raylib.UnloadImage img
end if
```
