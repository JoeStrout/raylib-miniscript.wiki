Load cubemap from image, multiple image cubemap layouts supported

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |
|layout |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
img = raylib.LoadImage("skybox_panorama.png")
cubemap = raylib.LoadTextureCubemap(img, raylib.CUBEMAP_LAYOUT_AUTO_DETECT)
if raylib.IsTextureValid(cubemap) then
    print "Cubemap loaded"
    raylib.UnloadTexture(cubemap)
end if
raylib.UnloadImage(img)
```
