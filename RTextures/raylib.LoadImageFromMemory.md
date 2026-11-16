Load image from file data in a RawData; fileType is the extension, e.g. ".png" (must be lower-case). Returns null on failure

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileType |  | |
|fileData |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
data = file.open("sprite.png").read
img = raylib.LoadImageFromMemory(".png", data)
if raylib.IsImageValid(img) then
    tex = raylib.LoadTextureFromImage(img)
end if
raylib.UnloadImage img
```
