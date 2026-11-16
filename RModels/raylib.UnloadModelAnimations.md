Unload the list of animations LoadModelAnimations returned (passing any one of them unloads them all)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|animations |  | |

## Return value

None.

## Notes

## Example

```miniscript
anims = raylib.LoadModelAnimations("character.glb")
// use animations...
raylib.UnloadModelAnimations anims
```
