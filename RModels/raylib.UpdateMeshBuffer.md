Update one of a mesh's vertex buffers on the GPU. index is as for GetMeshBuffer (0 vertices, 1 texcoords, 2 normals, 3 colors, ... 6 indices ...); data is a RawData (raw bytes) or a list of numbers or of vectors/colors, packed to the buffer's element type; offset is in bytes. Only the GPU copy changes, not the data GetMeshBuffer returns

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|mesh |  | |
|index |  | |
|data |  | |
|offset | 0 | |

## Return value

None.

## Notes

## Example

```miniscript
mesh = raylib.GenMeshPlane(4, 4, 2, 2)
raylib.UploadMesh mesh, true
// Update vertex positions (buffer index 0) with new data
newPositions = [0,0,0, 1,0,0, 1,0,1, 0,0,1]
raylib.UpdateMeshBuffer mesh, 0, newPositions, 0
raylib.UnloadMesh mesh
```
