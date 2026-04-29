Unload UTF-8 text encoded from codepoints array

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
