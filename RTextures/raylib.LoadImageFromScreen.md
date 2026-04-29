Load image from screen buffer and (screenshot)

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Call after BeginDrawing/EndDrawing to capture the frame
screenshot = raylib.LoadImageFromScreen
if raylib.IsImageValid(screenshot) then
    print "Screenshot captured: " + screenshot.width + "x" + screenshot.height
    raylib.UnloadImage(screenshot)
end if
```
