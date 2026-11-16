Load texture from file into GPU memory (VRAM); returns null on failure

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
tex = raylib.LoadTexture("sprite.png")
if raylib.IsTextureValid(tex) then
    raylib.DrawTexture tex, 0, 0, raylib.WHITE
    raylib.UnloadTexture tex
end if
```
