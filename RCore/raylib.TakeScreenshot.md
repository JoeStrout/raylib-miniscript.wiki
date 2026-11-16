Take a screenshot of current screen and save it as a PNG file. Refused (does nothing) once sandboxed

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
