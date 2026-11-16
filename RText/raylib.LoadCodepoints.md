Get all codepoints in a text string, as a list of ints

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|text |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
// Load all codepoints from a string then unload them
codepoints = raylib.LoadCodepoints("Hello!")
print codepoints  // [72, 101, 108, 108, 111, 33]
raylib.UnloadCodepoints codepoints
```
