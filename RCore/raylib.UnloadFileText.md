Does nothing; LoadFileText() returns an ordinary string, which needs no unloading

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|text |  | |

## Return value

None.

## Notes

## Example

```miniscript
text = raylib.LoadFileText("readme.txt")
print text
raylib.UnloadFileText text
```
