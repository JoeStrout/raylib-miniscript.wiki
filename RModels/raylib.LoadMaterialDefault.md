Load default material (Supports: DIFFUSE, SPECULAR, NORMAL maps)

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
mat = raylib.LoadMaterialDefault
if raylib.IsMaterialValid(mat) then
    print "Default material loaded"
end if
raylib.UnloadMaterial mat
```
