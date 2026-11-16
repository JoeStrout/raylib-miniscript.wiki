Unload mesh from memory (RAM and VRAM).  Does nothing for a mesh a model owns (from GetModelMesh, or given to LoadModelFromMesh): UnloadModel unloads that

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|mesh |  | |

## Return value

None.

## Notes

## Example

```miniscript
mesh = raylib.GenMeshCube(1, 1, 1)
// use mesh...
raylib.UnloadMesh mesh
```
