Load image from memory buffer, fileType refers to extension: i.e. ".png" WARNING: File extension must be provided in lower-case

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
raylib.UnloadImage(img)
```
