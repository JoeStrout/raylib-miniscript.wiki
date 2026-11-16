Load text data from file as a string, or null if it can't be read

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
