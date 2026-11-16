Export mesh data to a file (e.g. .obj). Returns true on success

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|mesh |  | |
|fileName |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
mesh = raylib.GenMeshCube(1, 1, 1)
result = raylib.ExportMesh(mesh, "cube.obj")
if result then
    print "Mesh exported successfully"
else
    print "Export failed"
end if
raylib.UnloadMesh mesh
```
