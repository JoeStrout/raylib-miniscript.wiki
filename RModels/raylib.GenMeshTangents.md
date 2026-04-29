Compute mesh tangents

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|mesh |  | |

## Return value

None.

## Notes

## Example

```miniscript
mesh = raylib.GenMeshSphere(1, 16, 16)
raylib.GenMeshTangents mesh
model = raylib.LoadModelFromMesh(mesh)
// model now has tangent data for normal-map shading
raylib.UnloadModel model
```
