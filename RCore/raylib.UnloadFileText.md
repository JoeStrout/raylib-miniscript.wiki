Unload file text data allocated by LoadFileText()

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
