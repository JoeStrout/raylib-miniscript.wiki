Get clipboard image (desktop only)

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
img = raylib.GetClipboardImage
if img != null then
    print "Clipboard image size: " + img.width + "x" + img.height
end if
```
