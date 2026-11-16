Set texture for a material map type (MATERIAL_MAP_DIFFUSE, MATERIAL_MAP_SPECULAR...). The material owns the new texture: UnloadMaterial unloads it. Any texture previously set on that map is not unloaded

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|material |  | |
|mapType |  | |
|texture |  | |

## Return value

None.

## Notes

## Example

```miniscript
mat = raylib.LoadMaterialDefault
tex = raylib.LoadTexture("diffuse.png")
raylib.SetMaterialTexture mat, raylib.MATERIAL_MAP_DIFFUSE, tex
// mat now uses tex as its diffuse texture
raylib.UnloadMaterial mat
raylib.UnloadTexture tex
```
