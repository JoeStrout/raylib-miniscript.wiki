Check if a model is valid (loaded in GPU, VAO/VBOs)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|model |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
mesh = raylib.GenMeshCube(1, 1, 1)
model = raylib.LoadModelFromMesh(mesh)
if raylib.IsModelValid(model) then
    print "Model loaded successfully"
end if
raylib.UnloadModel model
```
