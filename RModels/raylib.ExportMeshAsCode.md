Export mesh as code file (.h) defining multiple arrays of vertex attributes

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
mesh = raylib.GenMeshSphere(1, 16, 16)
result = raylib.ExportMeshAsCode(mesh, "sphere_mesh.h")
if result then
    print "Mesh code exported successfully"
end if
raylib.UnloadMesh mesh
```
