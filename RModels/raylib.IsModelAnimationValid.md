Check whether an animation's skeleton matches a model's (only the number of bones and parent connections are checked)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|model |  | |
|animation |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
model = raylib.LoadModel("character.glb")
anims = raylib.LoadModelAnimations("character.glb")
if raylib.IsModelAnimationValid(model, anims[0]) then
    print "Animation matches model skeleton"
end if
raylib.UnloadModelAnimations anims
raylib.UnloadModel model
```
