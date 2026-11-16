Upload a mesh's vertex data to the GPU, into a VAO (if supported) and VBOs; set dynamic true for buffers you will update often. Meshes from MakeMesh and the GenMesh functions are already uploaded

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
