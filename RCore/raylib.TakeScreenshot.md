Take a screenshot of current screen and save it to a file; the file format depends on the fileName extension (e.g. .png)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName |  | |

## Return value

None.

## Notes

## Example

```miniscript
if raylib.IsKeyPressed(raylib.KEY_F12) then
    raylib.TakeScreenshot "screenshot.png"
end if
```
