Compute model bounding box limits (considers all meshes)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|model |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
mesh = raylib.GenMeshCube(2, 1, 1)
model = raylib.LoadModelFromMesh(mesh)
bb = raylib.GetModelBoundingBox(model)
print "Min: " + bb.min
print "Max: " + bb.max
raylib.UnloadModel model
```
