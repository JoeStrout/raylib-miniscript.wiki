Unload model (meshes/materials) from memory (RAM and/or VRAM) NOTE: This function takes care of all model elements, for a detailed control over them, use UnloadMesh() and UnloadMaterial()

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|model |  | |

## Return value

None.

## Notes

## Example

```miniscript
mesh = raylib.GenMeshCube(1, 1, 1)
model = raylib.LoadModelFromMesh(mesh)
// use model for rendering...
raylib.UnloadModel model
```
