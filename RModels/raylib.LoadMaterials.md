Load materials from model file

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
mats = raylib.LoadMaterials("model.mtl")
print "Loaded " + mats.len + " material(s)"
for mat in mats
    raylib.UnloadMaterial mat
end for
```
