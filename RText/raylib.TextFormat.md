TextFormat

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|text |  | |
|args | ValueList( | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
// Format a string with a numeric value
score = 42
msg = raylib.TextFormat("Score: %d", score)
print msg  // "Score: 42"
```
