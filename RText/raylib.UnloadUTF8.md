Does nothing (strings are freed automatically); kept for raylib compatibility

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|text |  | |

## Return value

None.

## Notes

## Example

```miniscript
codepoints = raylib.LoadCodepoints("hello")
text = raylib.LoadUTF8(codepoints)
print text   // "hello"
raylib.UnloadUTF8 text
```
