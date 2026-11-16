Measure text width in pixels, for the default font

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|text |  | |
|fontSize | 20 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
// Centre text horizontally on a 800-pixel-wide window
screenW = 800
msg = "Game Over"
w = raylib.MeasureText(msg, 40)
raylib.DrawText(msg,  screenW - w) / 2, 300, 40, raylib.RED
```
