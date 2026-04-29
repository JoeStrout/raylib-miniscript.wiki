Upload vertex data into a VAO (if supported) and VBO

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|mesh |  | |
|dynamic | 0 | |

## Return value

None.

## Notes

## Example

```miniscript
mesh = raylib.GenMeshPlane(4, 4, 4, 4)
// Upload as dynamic (true) so vertex data can be updated later
raylib.UploadMesh mesh, true
mat = raylib.LoadMaterialDefault
raylib.DrawMesh mesh, mat, raylib.MatrixIdentity
raylib.UnloadMesh mesh
```
