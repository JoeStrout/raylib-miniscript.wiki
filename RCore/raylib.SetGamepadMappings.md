Set internal gamepad mappings from a string in SDL_GameControllerDB format

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|mappings |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
// Load an SDL-format gamepad mapping string and apply it
mapping = raylib.LoadFileText("gamecontrollerdb.txt")
result = raylib.SetGamepadMappings(mapping)
print result + " mappings applied"
raylib.UnloadFileText mapping
```
