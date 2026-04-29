Check if a material is valid (map textures loaded in GPU)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|material |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
mat = raylib.LoadMaterialDefault
if raylib.IsMaterialValid(mat) then
    print "Material is valid"
else
    print "Material failed to load"
end if
raylib.UnloadMaterial mat
```
