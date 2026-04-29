Get texture source rectangle that is used for shapes drawing

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Get the source rectangle used for shapes drawing
rec = raylib.GetShapesTextureRectangle
print "Shapes source rect: " + rec.x + ", " + rec.y + ", " + rec.width + "x" + rec.height
```
