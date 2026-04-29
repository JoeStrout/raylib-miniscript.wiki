Load text data from file, returns a '\0' terminated string NOTE: text chars array should be freed manually

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
text = raylib.LoadFileText("config.txt")
print text
raylib.UnloadFileText text
```
