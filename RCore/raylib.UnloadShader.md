Unload shader from GPU memory (VRAM)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|shader |  | |

## Return value

None.

## Notes

## Example

```miniscript
shader = raylib.LoadShader("", "resources/bloom.fs")
raylib.UnloadShader shader
```
