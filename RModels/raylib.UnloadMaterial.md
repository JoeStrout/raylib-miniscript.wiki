Unload material from memory. Also unloads the shader and every texture map set on it, so don't unload those separately

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|material |  | |

## Return value

None.

## Notes

## Example

```miniscript
mat = raylib.LoadMaterialDefault
// use mat for rendering...
raylib.UnloadMaterial mat
```
