Does nothing (codepoint lists are freed automatically); kept for raylib compatibility

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|codepoints |  | |

## Return value

None.

## Notes

## Example

```miniscript
codepoints = raylib.LoadCodepoints("hello")
raylib.UnloadCodepoints codepoints
```
