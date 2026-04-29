Get shader uniform location

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|shader |  | |
|uniformName |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
shader = raylib.LoadShader("", "glsl/wave.fs")
loc = raylib.GetShaderLocation(shader, "time")
print "Uniform 'time' at location: " + loc
```
